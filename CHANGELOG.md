# Changelog

All notable changes are listed here. The project follows [Semantic Versioning](https://semver.org):
before 1.0, a minor version may break the API, and its entry says how to migrate.

## Unreleased

## 0.2.1 - 2026-12-22

- **Security:** a JSON request body of a few megabytes could overflow the stack and end the
  process ([RUSTSEC-2026-0650](https://rustsec.org/advisories/RUSTSEC-2026-0650) in `serde_json`).
  odatabase now requires `serde_json` 1.0.157, which refuses such a body, so it answers 400.
  Every earlier version is affected.
- **Security:** odatabase now requires `sqlx` 0.9.1, which allows the SQLite library that fixes
  [RUSTSEC-2026-0459](https://rustsec.org/advisories/RUSTSEC-2026-0459). New projects get it. In
  an existing one, run `cargo update -p libsqlite3-sys`.
- **Fix:** odatabase compiles with `serde_json` 1.0.157. Earlier versions don't, so adding them
  to a new project fails.
- **Fix:** a `$skiptoken` too large for a row offset answers 400 instead of panicking.
- **Fix:** on Postgres, a string with the character U+0000 answers 400 instead of 500.
- **Fix:** on Postgres, a deadlock, a serialization failure or an unavailable lock answers 503
  instead of 500, so clients know the request can be sent again.

## 0.2.0 - 2026-11-23

- **Open types.** `#[odata(open_type(column = "..."))]` keeps an entity type's dynamic
  properties as the members of a JSON object in one column (`jsonb`, `json` or text on Postgres,
  text on SQLite). They are read, selected, filtered, sorted and written like declared
  properties, including members of nested objects in `$filter`. See "Open types" in the README.
- **Breaking:** `EntityType` has a new `open` field, `EntityPayload` a new `dynamic` field and
  `sql::ColumnWrite` a new `json` field, with `ColumnWrite::json` and `sql::JsonWrite` to fill
  it. Code that builds these with struct literals needs the new field.

- **Change tracking with query extensions.** A type with a query extension can be tracked once
  the extension returns true from the new `QueryExtension::tracks_changes`. Its
  `hidden_changes` chooses, per caller, whether changes to rows it hides are left out of delta
  responses (`HiddenChanges::Silent`, the default, which reveals no keys) or reported as removed
  (`HiddenChanges::Removed`). Both new methods have defaults, so existing extensions compile and
  stay untracked.

- **Constraint errors.** `ServiceBuilder::constraint_error(name, error)` answers a violation of
  the named database constraint with `error` instead of the generic message, in requests and in
  `$batch` change sets. Postgres names the constraint; SQLite doesn't, so there the generic
  error stays. Change handlers can read the name in `ODataError::constraint`.
- **Error codes.** `ODataError::with_code` sets the `code` of the error body, which otherwise
  stays the status.
- **Fix:** a check violation now answers 400 and an exclusion violation 409, instead of 500.
- **Breaking:** `ODataError` has new `code` and `constraint` fields. Code that builds it with a
  struct literal needs them; `ODataError::new` is unchanged.

- **JSON properties.** A `serde_json::Value` field is an `Edm.Untyped` property: any JSON
  value, stored whole in a `jsonb`, `json` or text column on Postgres and text on SQLite. It can
  be selected and checked against null, not compared or sorted. See "JSON properties" in the
  README. Postgres reads `json` and `jsonb` columns as text wherever they appear.
- **Breaking:** `PrimitiveKind` has a new `Untyped` variant and `Value` a new `Json` variant.
  Exhaustive matches on them need an arm.

- **`rename_all`.** `#[odata(rename_all = "snake_case")]`, `"camelCase"` or `"PascalCase"` on an
  entity or complex type names the properties and navigation properties of its fields without a
  `name`. The default stays `PascalCase`.
- **Fix:** a field with a raw identifier such as `r#type` now maps to the column `type` and the
  property `Type`, rather than `r#type` and `R#type`.

## 0.1.0 - 2026-11-16

First release.

- **Model.** `#[derive(ODataEntity)]`, `ODataComplex` and `ODataEnum` over PostgreSQL and SQLite,
  with complex types, enums and flags, collection properties, singletons, single-table and joined
  inheritance, media streams, geospatial properties, language-dependent descriptions, transient
  properties, annotations, and `$metadata` as CSDL XML and JSON.
- **Reads.** Key and navigation paths, `$filter` with lambdas and built-in functions, `$select`,
  `$orderby`, `$top`, `$skip`, `$count`, `$search`, `$compute`, `$expand` with nested options and
  `$levels`, `$ref`, `$value`, `$entity`, `$all`, `$crossjoin`, `$schemaversion`, and `$apply`.
- **Writes.** POST, PATCH, PUT and DELETE, upsert, deep insert and update, `@odata.bind`, `$ref`
  links, ETag preconditions and `Prefer: return`.
- **Delta.** `Prefer: odata.track-changes` with a change log table, delta links, and `Nav@delta`
  payloads.
- **`$batch`** in multipart and JSON formats, with atomic change sets.
- **Operations.** Bound and unbound functions and actions, application handlers and database
  functions.
- **Security.** Row protection from claims, group visibility, query extensions, and
  multi-tenancy with `#[odata(tenant)]` and settings for PostgreSQL row-level security.
- **Integration.** `mount` for axum, and `Service::handle` for other frameworks.
- **Limits.** `Config::public_root` for links behind a proxy, `max_body_size` and
  `max_batch_requests`, and `UriLimits` bounds on `in` lists, `$orderby`, `$select` and
  `matchesPattern`.
