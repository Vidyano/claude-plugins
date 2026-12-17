---
name: row_security
description: "Decide which rows a User may read and write in Vidyano. On v7, declare a Row Policy in an IRowSecurityProvider (Scope, Policy<TShape,TScope> over a Security Shape, Anchor/AnchorAny, Projection of a view, ByRight, Unrestricted, SystemOnly, InsertWhen/WriteWhen/DeleteWhen, ForRows, row sets over an access table, Narrow, Named Filters, RowSecurity.Elevate), enable it with services.AddVidyanoRowSecurity<TProvider>(), and prove it with the committed security.md, RolesSummary.Verify and RowSecurityCanary. On v6, hand-write Where(Source<T>, Query?) + GetEntity + ApplyDataSecurity. In CronosCore repos, the dcg plugin's `data_security` skill adds company-hierarchy scoping on top. PROACTIVE: invoke when the user restricts which rows/records a user can see or change, scopes data by owner/company/tenant, overrides Where/GetEntity/ApplyDataSecurity for filtering, adds an entity, view, query model or index that needs a row-security declaration, grants row access through an access/membership table, hits a row-security startup failure, or mentions IRowSecurityProvider, Row Policy, Projection, sets.Of, Elevate, IDOR or the canary."
user-invocable: true
---

# Row security

Vidyano's group/right model decides *which persistent objects and actions* a User may touch. Row security decides *which rows* of them: every Query, every load by ObjectId, every write. On **Vidyano v7** that is one declaration per type, enforced by the framework on every path and failing closed. On **v6** it is three hand-written overrides per entity.

Not for: which persistent objects and actions a User may touch at all (the group/right model), the order the hooks fire in (`/vidyano:lifecycle_hooks`), or a per-action record guard (`/vidyano:custom_actions`).

Docs: <https://docs.vidyano.com/v7/security/row-security> (concepts, recipes, migration, verification, analyzer warnings, startup errors).

## Which path

| App on | Do | Do not |
|---|---|---|
| v7 | declare a **Row Policy** (below) | write a security `Where`/`GetEntity`/`ApplyDataSecurity` override: the framework already filters every source after the app's `Where`, guards every load and checks every write |
| v7, with hand-written filters | migrate: `Audit` mode plus `.ObserveOnly()` beside the old overrides, then `Enforce` and delete them ([migration](https://docs.vidyano.com/v7/security/row-security/migration)) | keep both for good |
| v6 | the hand-written path in `${CLAUDE_PLUGIN_ROOT}/skills/row_security/references/v6_hand_written.md` | |

A `Where` override still belongs on v7 for what is *not* security (hide archived rows); it is ANDed with the policy and can only narrow.

## v7: declare a Row Policy

A [Row Policy](https://docs.vidyano.com/v7/security/row-security/concepts#row-policy) is a **Security Shape** (an interface with only the fields the test reads), a **Scope** (what the current User may reach, resolved once per request, or per `Manager.CreateForUser` session outside one) and a trivial predicate of one against the other. The complexity lives in the scope resolver, so the predicate stays translatable to the database.

```csharp
// Security Shapes: implemented by the entity AND by every view/index row type that lists it.
public interface ICompanyScoped { string Company { get; } }
public interface IOwned { string Owner { get; } }

// Scopes: plain records.
public sealed record CompanyScope(bool Unbounded, IReadOnlySet<string> Companies);
public sealed record OwnerScope(string UserName, bool Manager);

public sealed class AppRowSecurity : IRowSecurityProvider
{
    public void Configure(RowSecurityBuilder b)
    {
        // Runs elevated, once per request and User: it may load policied rows. Returning null denies.
        b.Scope(ctx => ctx.User.IsMemberOf(AppRoles.Administrators)
            ? new CompanyScope(true, new HashSet<string>())
            : new CompanyScope(false, CompanyMemberships.For(ctx.User.Name)));
        b.Scope(ctx => new OwnerScope(ctx.User.Name, ctx.User.IsMemberOf(AppRoles.Managers)));
        // Services: ctx.Services.GetRequiredService<ITenantDirectory>() (request, User session, or a scope disposed after).

        b.Policy<ICompanyScoped, CompanyScope>("CompanyScoped",
                (x, s) => s.Unbounded || s.Companies.Contains(x.Company))
            .DeleteWhen((x, s) => s.Unbounded);                      // read/write by company, delete by admins only

        b.Policy<IOwned, OwnerScope>("OwnRows", (x, s) => s.Manager || x.Owner == s.UserName);

        b.Anchor<OrderLine, Order>(l => l.OrderId);                  // a child row follows its parent's visibility
        b.Narrow<Comment, OwnerScope>("PublicComments", (c, s) => s.Manager || !c.Private); // value object of Order

        b.Unrestricted<Country>("reference data");                   // or [Unrestricted("reference data")]
        b.ByRight<AuditEntry>("rights-only: visible with Read on AuditEntry");
        b.SystemOnly<SyncState>("written by the sync job only");
    }
}
```

```csharp
services.AddVidyanoRowSecurity<AppRowSecurity>();                                    // Enforce by default
services.AddVidyanoRowSecurity<AppRowSecurity>(o => o.Mode = RowSecurityMode.Audit); // adopting type by type
builder.WithRowSecurity<AppRowSecurity>();                                           // AddVidyanoMinimal
```

`Order : ICompanyScoped`, `VOrder : ICompanyScoped` (a `V*` / `[FromIndex]` row must expose the shape field, on RavenDB as a stored index field; or declare it a `Projection<VOrder, Order>()`, below, and skip the shape), `Ticket : IOwned`. Every policy whose shape a type implements applies (AND). `Contains` on a scope collection becomes an `IN` (RavenDB `In`, SQL `IN`).

### Every type gets exactly one declaration

Enforce mode fails startup, naming every offender, when a row type (context element, EF entity, index result, `Custom.*` result) has none or two. Pick:

| Declaration | When | Concept |
|---|---|---|
| `Policy<TShape, TScope>` (shape on the type) | rows differ per User | [Row Policy](https://docs.vidyano.com/v7/security/row-security/concepts#row-policy) |
| `Anchor<TRow, TSource>(r => r.SourceId)` / `AnchorAny<TRow>(reason, a => a.On<A>(..).On<B>(..))` | a child, view or combined-key row is visible when the row it points at is (anchors AND; `AnchorAny` ORs). The source is checked with its own policies: to show rows of sources the User may not see (an admin sees feedback on hidden topics of their companies), collect the source ids in the scope resolver and use a `Policy` with `s.Ids.Contains(r.SourceId)` instead | [Anchor and AnchorAny](https://docs.vidyano.com/v7/security/row-security/concepts#anchor-and-anchorany) |
| `Projection<TView, TSource>()` | from 7.0.20261208.7034: a read-only view of one source (a `[FromIndex]` view, query model, EF view entity, DTO) whose rows *are* source rows: the source's policies, anchors, ByRight/SystemOnly/Unrestricted carry over, members matched by name; map renamed ones with `b.Projection<VCar, Car>(m => m.Field<ICompanyScoped>(s => s.Company, v => v.CompanyCode))`. The view needs no shape and no declaration of its own (startup: `projection-cannot-carry-the-policy` when a member does not resolve or a predicate uses the whole row, `projection-of-a-source-it-does-not-map` when the index/view does not map it, `type-declared-twice`); storing or deleting one is refused (`projection-is-read-only`): edit the source via `Reroute`. `security.md` shows `projection of Car` | [Views and Denormalises](https://docs.vidyano.com/v7/security/row-security/concepts#views-and-denormalises) |
| `ByRight<T>(reason)` | no row test; the rights on the persistent object of that name decide: `Query` or `Read` lists its rows in a Query (grid, lookup; before 7.0.20261208.7034 only `Read`), `Read` is needed to open one by ObjectId and to write (`ByRight<VOrderLine>(reason, "Shop.Order")` after 7.0.20261203.6954 names another one, for a `V*` with no persistent object of its own; before, such a type is denied for everyone, even in Audit) | [ByRight](https://docs.vidyano.com/v7/security/row-security/concepts#byright) |
| `Unrestricted<T>(reason)` | the same rows for everyone (reference data). An interface `T` declares every implementer: one `b.Unrestricted<IUnrestrictedLookupValue>("lookup values")` over an opt-in marker instead of a line per lookup type (not a shared base class: a class matches that type only) | [Unrestricted](https://docs.vidyano.com/v7/security/row-security/concepts#unrestricted) |
| `SystemOnly<T>(reason)` | never a User; jobs and resolvers inside `Elevate` | [SystemOnly](https://docs.vidyano.com/v7/security/row-security/concepts#systemonly) |
| `InsertOnly<T>(reason)` | SystemOnly, but any request may insert: a queue a User's save fills (a document to convert, a mail to send) and a job works off inside `Elevate`. A SystemOnly type refuses that insert at run time | [InsertOnly](https://docs.vidyano.com/v7/security/row-security/concepts#insertonly) |

Value objects inherit their owner's declaration; `Narrow<TValueObject, TScope>` adds a predicate wherever the framework hands the value object out ([Narrow](https://docs.vidyano.com/v7/security/row-security/concepts#narrow)). Reasons and names are constant strings (VIDYANO5190 / CA1857 otherwise).

### The rest of the builder

- **Write Predicates**: `.InsertWhen` (new row), `.WriteWhen` (update: row as loaded *and* as saved, so a row cannot be moved out of scope), `.DeleteWhen`. Each defaults to the read predicate; evaluated in memory ([Write Predicates](https://docs.vidyano.com/v7/security/row-security/concepts#write-predicates)).
- **Row sets** (EF Core only, from 7.0.20261208.7034): when access is granted by rows of an access table (memberships, assignments with a date range), test the row against them instead of loading ids into the Scope: `b.Policy<IProjectScoped, UserScope>("ProjectAccess", (x, s, sets) => sets.Of<ProjectAccess>().Any(a => a.ProjectId == x.ProjectId && a.UserName == s.UserName))`. The filter becomes one `EXISTS` with `ProjectAccess`'s own policy inside; `InsertWhen`/`WriteWhen`/`DeleteWhen` take the same `sets`, and a save sees access rows it adds or changes itself. Access rows a database trigger writes in the same save: `.CheckWritesAfterSave()` checks inserts after the save's statements, inside its transaction (refusal rolls it back; `includeUpdates: true` for updates; SQL Server: `ToTable(t => t.HasTrigger("..."))`). Only `sets.Of<T>()[.Where(..)].Any|All|Count|LongCount(..)` is allowed; startup refuses other shapes (`invalid-row-set`), RavenDB, a set of an anchored type or of a type with a Residual, and sets testing each other in a cycle. `security.md` lists them under "Row sets" ([Row sets](https://docs.vidyano.com/v7/security/row-security/concepts#row-sets)).
- **Elevation**: `using (RowSecurity.Elevate("monthly settlement across all companies")) { ... }`. Code without a User (jobs, subscriptions, migrations, test seeds) has no Scope: it reads no policied rows (silently: a Raven.Migrations `Up()` "succeeds" doing nothing, see `/vidyano:data_migrations`) and every write is refused, even `InsertWhen(true)`, unless it elevates. `security.md` lists the call sites `Vidyano.SourceGenerators` finds at compile time and those declared with `b.Elevation<TCaller>("reason")` (declare a worker or job's elevation: startup never reaches it), never those that merely ran ([Elevation](https://docs.vidyano.com/v7/security/row-security/concepts#elevation)). The reason is the comment: never repeat it in a comment above the call; comment only what it cannot say (why a narrowed elevation lists those types). Pick the narrowest:
  - `RowSecurity.WithScope(new CompanyScope(false, ["B"]), "webhook acts for the paying company")`: a webhook or per-tenant job sees exactly that Scope (reads and writes); ByRight/SystemOnly stay closed ([Scoped run](https://docs.vidyano.com/v7/security/row-security/concepts#scoped-run)). To read the scope itself (start page, legacy check), `RowSecurity.Current<CompanyScope>()` after 7.0.20261203.6954, not a second derivation.
  - `RowSecurity.Elevate("backfills Status on every invoice", [typeof(Invoice)])`: lifts only those types (an interface covers its implementers); everything else stays guarded. On RavenDB it also covers their counters, field-assigning and JSON patches (counters and JSON patches from 7.0.20261208.7034), deletes by id and `PatchByQuery`/`DeleteByQuery` over their collection; time series, `DeletePrefixed`, patch scripts that call functions or name `@metadata` still need the full `Elevate` ([Narrowed elevation](https://docs.vidyano.com/v7/security/row-security/concepts#narrowed-elevation)).
  - A dedicated service User (`svc-payments`, its own group and rights, `Manager.CreateForUser`) when the work must respect User Rights ([Dedicated service users](https://docs.vidyano.com/v7/security/row-security/concepts#dedicated-service-users)).
  - Full `Elevate("reason")` only for migrations and maintenance that truly cross every type.
  - A narrowed elevation that forgets a type reads no rows of it, silently. From 7.0.20261208.7034, turn on `AddVidyanoRowSecurity<T>(o => o.StrictNarrowedElevations = true)` (minimal: `WithRowSecurity<T>(o => ...)`) in development and tests, not production: such a read without a User throws `RowSecurityNarrowedElevationException` naming the type, reason and lifted types.
  - Deferred session commands (`Defer`, patches) are checked at `SaveChanges`: elevating their registration does nothing; send such a patch from its own session inside the elevation. Counters are checked as an update of their document.
  - A detached `Task.Run` from a request inherits its User, Scope and elevation: start it under `ExecutionContext.SuppressFlow()`.
  - A residual that loads documents uses `Load`, not `Include` (it may run in a no-tracking session).
- **Views**: a view of one source whose rows are that source's: `Projection<TView, TSource>()` (table above). A view/index row reading a source with another policy needs `Anchor` or `Denormalises<TView, TSource>(reason)`; what a view reads is derived from the index definition or the SQL catalog at startup ([Views and Denormalises](https://docs.vidyano.com/v7/security/row-security/concepts#views-and-denormalises)). A RavenDB collection with no type in the context (replicated, a map-reduce output): `b.Collection<OrderTotal>("OrderTotals")` once after 7.0.20261203.6954, instead of a `Denormalises` per view; an index over the output's reference documents (`PatternForOutputReduceToCollectionReferences`, `"<Output>/References"`) follows the output's declaration with nothing more (from 7.0.20261208.7034). A view deliberately mapping a `SystemOnly` source (an index or map-reduce over a job's documents showing totals): `b.ProjectsSystemOnly<VSyncTotals, SyncState>("totals only, no personal data")` (from 7.0.20261208.7034), plus the view's own declaration. Every view, every source it reads (also a `Denormalises` source) and the row type of each `Custom.` query method needs its own declaration; `Denormalises(typeof(V), typeof(S), reason)` for runtime types. A RavenDB index must map every shape field the view's policy reads (startup warns; the query throws "not indexed"). Staff-only aggregates: a member-less shape plus `(_, scope) => scope.Unbounded`, never a placeholder value.
- **Relations**: `References<TRow, TTarget>(r => r.TargetIds)`: an id written on insert/update must be a row the User can see ([Relations](https://docs.vidyano.com/v7/security/row-security/concepts#relations)).
- **Policy branches**: `.Branch("Supplier", (x, s) => ...).ForQueries("Orders_Supplier")` (`.ForLoads()` for loads by ObjectId) when one type has several audiences ([Policy branches](https://docs.vidyano.com/v7/security/row-security/concepts#policy-branches)).
- **Row predicates**: `.ForRows<VOrder>((x, s) => s.Unbounded || s.Regions.Contains(x.Region))` (from 7.0.20261206.6973) replaces the policy's read predicate on rows of that type (every read, not per Query), for a field only that row carries stating the same rule; a branch wins over it, default write predicates follow it ([Row predicates](https://docs.vidyano.com/v7/security/row-security/concepts#row-predicates)).
- **Residual predicates**: `.Residual((x, s) => ...)` for a test the database cannot run, plus `b.AcceptsResidual("QueryName", reason)` for each Query whose rows need it (also a RavenDB Query over an anchored type). Prefer moving the logic into the scope resolver ([Residual predicates](https://docs.vidyano.com/v7/security/row-security/concepts#residual-predicates)).
- **Named Filters**: a `UserRight.Filter` in `security.json` is enforced on Query and Read. Register it in an `INamedFilterProvider`; `registry.Register<TShape, TScope>("MyCompanies", (x, s) => s.Companies.Contains(x.Company))` reads the same Scope ([Named Filters](https://docs.vidyano.com/v7/security/row-security/concepts#named-filters)).
- **Observe-only**: `.ObserveOnly()` adds no filter and records what the policy would hide, to run beside an existing hand-written check ([Observe-only](https://docs.vidyano.com/v7/security/row-security/concepts#observe-only)).

Recipes (owner only, company hierarchy, website-dependent scope, User Rights only, child rows, views): <https://docs.vidyano.com/v7/security/row-security/recipes>.

### What the framework does for you

- A load by ObjectId of a hidden row answers exactly like a missing one; a reference to a hidden row shows its key only.
- RavenDB: every load, include, query and stream is guarded; `PatchByQueryOperation`/`DeleteByQueryOperation` are decided by the collection after `from` (Unrestricted runs, ByRight needs the Read right; policied, SystemOnly, index, `@all_docs` refused outside `Elevate`), bulk insert and `Store(new ...)` check each document as an insert, or as an update of the stored row when its id already exists; raw puts, patches of policied rows, patch scripts that do more than assign fields (any call, `if (`, `function (`, comment or regex; RQL `load`/`declare`/`include`, also in `DeleteByQueryOperation`), `DeletePrefixed` and bulk-insert counters/time series/attachments are refused outside `Elevate` (a `Patch` by id of an `Unrestricted`/`ByRight` row without relations is checked as an update); an untyped stored document (`JObject`, `JsonNode`, dictionary) or one with spoofed `@collection`/`Raven-Clr-Type` metadata fails closed. `Query<T>()` on the context, so every context property (`Topics => Query<Topic>()`), returns only visible rows; `Session.Query<T>()` and `Session.Load<T>(ids)` do not: one hidden row or id throws for the whole call and a scalar `Select(t => t.Id)` skips the guard (a silent leak), so read raw sessions inside `Elevate` or through `RowSecurity.Filter(query)` (typed `Filter<T>(IQueryable<T>)` after 7.0.20261203.6954; cast the result before). A pilot habit to catch: `Context.Session.Query<T>().Where(x => x.Id.In(ids))` where `Context.Query<T>()` was meant. Policies test row members, not the row (`(x, s) => IsMine(x, s)` turns off the visible-columns query optimisation).
- An overridden `GetEntity` that loads a hidden row answers like a missing one, and `Delete` skips it. After Vidyano 7.0.20261203.6954 this also holds when app code loads around the guard (an `OnPreviewLoad`, an `OnDelete` override): the denial, `RowSecurityDeniedException`, derives from `UnableToLoadEntityException` and carries the missing row's message with the PersistentObject's label, and a Delete it interrupts rolls back and skips the row. So never catch it to answer differently ("access denied", the type name): that tells a hidden row from a missing one. A `catch (UnableToLoadEntityException)` catches denials too. EF Core: a `RowPolicy` query filter, a materialisation guard, and `ExecuteUpdate`/`ExecuteDelete`/`ExecuteSql*` refused outside `Elevate`.
- A failed check reaches `Advanced.OnSecurityViolation` for logging or alerting.

So a raw `Session.Load` in a custom action is guarded, and a hand-written `GetEntity` check is redundant. The analyzers VIDYANO5191 (raw load of a client-supplied id), VIDYANO5192 (raw SQL or stream outside `Elevate`) and VIDYANO5193 (`GetEntity` override without an anchor) point at code worth a second look ([analyzer warnings](https://docs.vidyano.com/v7/security/row-security/analyzer-warnings)).

## v7: prove it holds

1. **Commit `security.md`.** With row security on, development writes it under `App_Data` as a `security/` folder (`index.md`, one file per policy, `unrestricted.md`); `Vidyano:RolesSummaryFileName` defaults to `security.md` then (Vidyano 7.0.20261201.6908 and older: set it). Every declaration, write predicate, anchor, branch and elevation shows up as a diff, and so do rights granted to a single User such as a website's DefaultUser (the public surface) ([security.md](https://docs.vidyano.com/v7/security/row-security/verification#securitymd)).
2. **Verify it in a test** on the started application: `RolesSummary.Verify(Path.Combine(projectAppData, "security.md"))` fails when the committed files are stale; `RolesSummary.Regenerate(path)` rewrites them (a "fix it" switch on the same test). Pass the project's `App_Data`, not the test output copy; both read the `security.json` next to that path, so test-only groups don't show as changes. Its "Sign-in without credentials" section (the default, per-website default and register Users, who sign in without a password, with their Groups) is read from the repository, so the test's database needs the same such Users and memberships as the one that generated the file.
3. **Seed test data inside `Elevate`**: a fixture writing through `DocumentStore.OpenSession()` / a DbContext has no User and is refused otherwise ([seeding test data](https://docs.vidyano.com/v7/security/row-security/verification#seeding-test-data)).
4. **Unit-test a policy** without a host: `new RowPolicyEvaluator(new AppRowSecurity()).CanRead(row, scope)` (and `CanInsert`/`CanUpdate`/`CanDelete`) evaluates the policies in memory as the guard does, with no host, store or User (7.0.20261203.6954 and older needed a host); a policy testing row sets needs `evaluator.Sets` (an `IRowSets` whose `Of<T>()` returns in-memory rows); anchors need the canary ([unit-testing a policy](https://docs.vidyano.com/v7/security/row-security/verification#unit-testing-a-policy)).
5. **Ratchet while in Audit mode**: `Assert.True(RowSecurity.UndeclaredTypes.Count <= 42)`, lowered by hand as types get declared; switch to `Enforce` at zero ([the ratchet](https://docs.vidyano.com/v7/security/row-security/verification#the-ratchet)).
6. **Run the canary**: `RowSecurityCanary` sends a hidden row's id through load, Query, `SelectedItems`, lookups, detail queries, instant search and Custom Action parents, and checks each answers like a missing id while an in-scope row stays visible ([the canary test](https://docs.vidyano.com/v7/security/row-security/verification#the-canary-test)):

```csharp
// scoped: a seeded test User whose Scope excludes at least one row; privileged: one that sees it.
// Each is a RowSecurityCanaryHttpClient over the app's endpoints, signed in as that seeded User.
var report = await new RowSecurityCanary(scoped, privileged).RunAsync();
report.ThrowIfFailed();
```

`WithRows<T>(hiddenId, visibleId)` pins the rows; `OutOfScope<T>(reason)` declares a type the scoped User sees no row of (staff-only next to a parent's own); `SkipAction(name, reason)` opts an action out. `NotProbed` means the canary could not prove anything, never a leak: a scoped User without Read or Query on the type, a type with no seeded row (seed one or `WithRows<T>`), rows without an ObjectId it can open (map-reduce or summary rows: test that Query by hand), a row the privileged User cannot open either. A hidden row that loads, or answers unlike a missing one, still fails. Older releases (7.0.20261203.6954 and before) fail some of these; upgrade rather than `SkipAction`/`OutOfScope` them away. A `Narrow`'s value object is probed under its owner: seed an owner the scoped User sees with one value object the Narrow hides and one it shows, or the case is `NotProbed`.

**Seed test data inside `RowSecurity.Elevate("test fixture seeds …")`**: a fixture writing straight to the store has no User, so every policy refuses it. A seed's elevation does not change `security.md`, and the canary ignores elevations in test assemblies. Or once, from an assembly fixture: `RowSecurity.ElevateTestsWithoutUser("tests seed without a User")` lifts every flow without a User for the run (test processes only); requests and `RowSecurity.WithScope` runs stay checked, and inside a narrowed `Elevate(reason, types)` only the listed types are lifted, as in production (from 7.0.20261208.7034; before, every type), so a test catches a narrowed elevation that forgets a type (pair it with `StrictNarrowedElevations` in the test host to make that throw) ([seeding test data](https://docs.vidyano.com/v7/security/row-security/verification#seeding-test-data)).

From 7.0.20261208.7034, Management shows the running app's row security read-only (Security: mode and declared-type count, a "Row security" detail per type with declaration, reason, read predicate and views; in Audit a findings detail per type, policy and Query): handy for a quick look, but the declarations stay in code and `security.md` remains what is reviewed.

A startup failure names the types and what is missing: [startup errors](https://docs.vidyano.com/v7/security/row-security/startup-errors).

## Checklist (v7)

- [ ] One `IRowSecurityProvider`, registered with `AddVidyanoRowSecurity<T>()`.
- [ ] Each scope resolver returns `null` (deny) when the User has no scope; privileged roles widen the Scope, never a bypass in code.
- [ ] Shape implemented by the entity and its `V*`/index rows (or the view declared a `Projection<TView, TSource>()`); child and view rows anchored, or `Denormalises` declared.
- [ ] Every other type declared `Unrestricted`/`ByRight`/`SystemOnly` with a real reason; no undeclared types (or a ratchet in Audit mode). That includes the result types of custom queries built in memory (an overview or summary DTO): undeclared, Enforce returns them empty. After 7.0.20261203.6954 startup names them; on older releases an empty grid is the only sign.
- [ ] Write predicates where write differs from read; `References` for ids the client can write.
- [ ] Jobs, workers, migrations and test seeds wrapped in the narrowest of `RowSecurity.WithScope(scope, "reason")`, `RowSecurity.Elevate("reason", [typeof(T)])` or `RowSecurity.Elevate("reason")`; without `Vidyano.SourceGenerators` listing them, each declared with `b.Elevation<TCaller>("reason")`; `StrictNarrowedElevations` on in the test host.
- [ ] Bookkeeping a User's save queues (temporary documents, outbox rows) declared `InsertOnly`, not `SystemOnly`.
- [ ] No security `Where`/`GetEntity`/`ApplyDataSecurity` overrides left after migrating.
- [ ] `security/` committed; `RolesSummary.Verify` and the canary in the test suite.

## Verify (manual)

1. Start in `Enforce`: the app starts (no undeclared type).
2. As a scoped User: the grid lists only in-scope rows; pasting the URL of an out-of-scope row answers like a missing record.
3. As a privileged User: every row lists and opens.
4. Saving a row with its scoping field changed to an out-of-scope value is refused.

## Related skills

- `/vidyano:lifecycle_hooks`: the order of `Where`/`GetEntity`/`OnLoad`/`MarkForDeletion`, and per-row read-only UI hints.
- `/vidyano:custom_actions`: action rights; on v7 a raw load in `Execute` is guarded by the policy.
- `/vidyano:query_models`: `V*` rows carry the Security Shape fields, or are declared a `Projection` of their source.
- `/vidyano:map_reduce_indexes`: aggregate rows need their own declaration (`Collection<TRow>` for an output collection, `ProjectsSystemOnly` over a SystemOnly source).
- In CronosCore repos, the dcg plugin's `data_security` skill adds company-hierarchy scoping (a Scope over the company tree on v7, `IWithDataSecurity` on v6).
