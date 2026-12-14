# Changelog

All notable changes to this project are documented in this file.

This changelog starts at 0.20.0. For earlier releases, see the
[compatibility matrix](https://github.com/netbox-community/netbox-bgp/blob/main/COMPATIBILITY.md)
and the git history.

## Unreleased

### Fixed

- **Virtual Machine no longer shows two BGP Sessions tabs** (follow-up to
  [#291](https://github.com/netbox-community/netbox-bgp/issues/291), which fixed the same
  on Device). A legacy `VMBGPSessionView` in `views.py` (path `bgpsessions/`) was registered
  in addition to the tab in `template_content.py` (path `bgp-sessions/`). The legacy view is
  removed, so the undocumented `bgpsessions/` URL no longer exists. The remaining tab is
  shown on every Virtual Machine, also without sessions, like on all other object types.

## 0.20.2

### Changed

- **Community values accept bracket expressions and quantifiers**
  ([#326](https://github.com/netbox-community/netbox-bgp/issues/326)). The validator on
  `Community.value` previously allowed only digits, `.` and `*` on each side of the colon,
  so patterns such as `64522:[0-9][0-9][0-9][0-9]` were rejected. Each side may now also
  contain `\d`, bracket expressions (`[0-9]`, `[^0-9]`), and the quantifiers `+`, `?`,
  `{n}` and `{n,m}`. The validator is still unanchored, so existing values stay valid.
  Includes migration `0044_alter_community_value`. See
  [Communities](https://github.com/netbox-community/netbox-bgp/blob/main/docs/models/community.md).

### Fixed

- **BGP Session names longer than 64 characters can be entered in the UI**
  ([#324](https://github.com/netbox-community/netbox-bgp/issues/324)). The model, the REST
  API and bulk import already allowed 256 characters, but the add and edit forms limited
  the Name field to 64. The forms now allow the full 256 characters. No migration is
  needed.

- **`sqlmigrate` works with the plugin installed**
  ([#323](https://github.com/netbox-community/netbox-bgp/pull/323)). Migrations `0001`,
  `0003`, `0004` and `0020` to `0023` depended on NetBox migrations that NetBox has since
  squashed. `sqlmigrate` does not resolve squashed replacements, so it failed with
  `NodeNotFoundError`. The dependencies now point at the squashed migrations. `migrate`
  and `makemigrations` are not affected. Thanks to @svalouch.

### Documentation

- Contributing guidance now names `feature` as the branch for pull requests. `feature` is
  merged into `main` before a release, and release branches are cut from `main`.
- The manifest workflow now runs on pushes to `main`.

## 0.20.1

### Fixed

- **BGP Session tabs on core objects now honor object permissions.** The `get_children()`
  query behind every BGP Sessions tab (Device, IP Address, Prefix, Site, Tenant, Virtual
  Machine, ASN, Interface) returned every matching session regardless of the viewing
  user's `netbox_bgp.view_bgpsession` permission or any object-level restriction. A
  `ViewTab`'s `permission` only hides the tab link; the tab's URL was still directly
  reachable and returned unrestricted data. Each `get_children()` now calls
  `.restrict(request.user, 'view')`. `VMBGPSessionView`, a second, undocumented BGP
  Sessions tab on Virtual Machine, also gained a `netbox_bgp.view_bgpsession` tab
  permission it previously lacked entirely.

- **Related-object tables on BGP detail pages now honor object permissions.** The tables
  built in `get_extra_context()` for BGP Session (import/export policies), Routing
  Policy (related sessions, rules), BGP Peer Group (import/export policies, related
  sessions), Prefix List (rules, related sessions), Community List (rules), and AS Path
  List (rules) were built directly from the database without restricting to objects the
  viewing user can see. Each queryset is now scoped with `.restrict(request.user, 'view')`.

## 0.20.0

**Targets NetBox 4.7.** See [Upgrading](#upgrading-to-0200) below.

### Added

- **Prefixes as remote peers** ([#282](https://github.com/netbox-community/netbox-bgp/issues/282)).
  A BGP Session can now nominate an `ipam.Prefix` as its remote peer via the new
  **Remote Prefix** field, documenting dynamic peering — where a device accepts sessions
  from any address within a subnet (`bgp listen range` on Cisco/Arista, `allow` on
  Juniper). Previously this had to be faked by creating a placeholder IP address.

  Set **exactly one** of Remote Address or Remote Prefix; setting both, or neither, is
  rejected in the UI, the REST API, and bulk import. The field is available in the edit,
  add, and import forms, as a table column, in the REST API and GraphQL, and as the
  filters `remote_prefix`, `remote_prefix_id`, and `by_remote_prefix`.

  Unlike Remote Address, a Remote Prefix is never auto-created — the Prefix must already
  exist, regardless of the `remote_address_strict` setting.

- **BGP Sessions tab on Prefix**, listing sessions whose Remote Prefix is that prefix.
  This is the eighth core-object integration; the full set is documented in the README.

- **`make update-query-counts`** — records the SQL query-count baselines that NetBox
  4.7's test framework asserts against, into `netbox_bgp/tests/query_counts.json`. Must
  be run serially. Regenerate and commit this file whenever a change affects
  prefetching. See `CONTRIBUTING.md`.

- **`CONTRIBUTING.md`** — development workflow, `make` targets, test conventions, the
  query-count baseline workflow, and the add-a-model checklist.

- Substantially expanded **README**: the seven (now eight) core-object integrations, the
  REST endpoint table including the backwards-compatible aliases, the GraphQL query
  fields, and the previously undocumented `extra_attributes`, `remote_as_macro`, and
  peer-group defaults behaviour.

- **`community_custom` field on `CommunityListRule`**, for community-list matching that
  isn't a literal `ASN:VALUE` community — most commonly a regular expression (e.g.
  `^65001:.*$`), for vendors whose syntax supports regex/expanded matching (such as Cisco
  IOS `ip community-list expanded`). Mirrors the existing `PrefixList.prefix`/
  `prefix_custom` dual-field pattern: `community` is now optional, and exactly one of
  `community`/`community_custom` must be set. The read-only `value` property returns
  whichever is populated; the table column and detail view now render `value` instead of
  `community` directly. Available in the form, REST API, and as an explicit filter and
  `q` search field.

### Changed

- **NetBox 4.7 support.** `max_version` is now `4.7.99`. The development stack targets
  NetBox's `feature` branch (`NETBOX_VER?=feature`).

- **List view actions migrated to NetBox 4.7's object-actions API.** The dict form
  (`actions = {'add': {'add'}, ...}`) is replaced by action classes
  (`actions = (AddObject, BulkImport, BulkExport, BulkDelete)`) on the
  CommunityListRule, RoutingPolicyRule, PrefixListRule, and ASPathListRule list views.

- **GraphQL filter aliases.** Each filter class is now also exported under the
  conventional `<Model>Filter` name (`BGPSessionFilter`, `CommunityFilter`, …) alongside
  the existing `NetBoxBGP*` names, which NetBox 4.7 requires in order to discover a
  model's filter class. The GraphQL schema itself is unchanged — type names are taken
  from the decorated class — so no client changes are needed.

- `MANIFEST.in` now ships `netbox_bgp/tests/*.json`, so the query-count baselines are
  included in the built distribution.

### Fixed

- **`RoutingPolicyRule.match_statements` no longer discards modelled matches.** Values
  supplied under `match_custom`'s `community`, `ip address`, `ipv6 address`, or `as-path`
  keys were merged with the rule's own Match Community / Match IP Address / Match IPv6
  Address / Match AS Path List entries, and then immediately overwritten by a final
  `dict.update()` — so the modelled matches were dropped from the derived statement
  whenever the corresponding custom key was present. They are now genuinely merged, and
  custom keys the model has no field for are still passed through untouched.

  This affects the Routing Policy Rule detail view and anything consuming
  `match_statements` for configuration generation. If you duplicated modelled matches into
  `match_custom` to work around the old behaviour, those entries will now appear twice.

- **Auto-created remote addresses no longer leak on rejected forms.** With
  `remote_address_strict` disabled (the default), `BGPSessionAddForm` created the
  `ipam.IPAddress` during field validation. Django validates outside the view's
  transaction, so any later failure — most easily `Model.clean()` rejecting a session
  that set both Remote Address and Remote Prefix — left an orphan IPAddress committed
  even though no session was created. The address is now created in `save()`, once the
  whole form is known to be valid.

- **GraphQL: `PrefixListRuleType.ge`/`le` no longer error on unset values.** Both are
  `PositiveSmallIntegerField(null=True)` at the model level, but the GraphQL type
  declared them non-nullable, so any rule without `ge`/`le` set raised a null-violation
  that failed the whole query ([#313](https://github.com/netbox-community/netbox-bgp/pull/313)).

### Breaking changes

- **GraphQL: `BGPSessionType.remote_address` is now nullable.** It changes from
  `IPAddressType` to `IPAddressType | None`, because a session may now carry a Remote
  Prefix instead. Clients that rely on the field being non-null must handle `null`.
  The new `remote_prefix` field is likewise nullable.

- **REST: `remote_address` is no longer a required field** on `BGPSessionSerializer`
  (`required=False, allow_null=True`). This only relaxes writes — existing clients that
  always send `remote_address` are unaffected — but responses may now contain
  `"remote_address": null` for prefix-based sessions.

- **NetBox 4.7 is now required.** `min_version` is `4.7.0`, up from `4.6.0`. This release
  uses 4.7-only APIs (the object-actions classes and the GraphQL filter discovery
  described above) and is not compatible with 4.6.

### Upgrading to 0.20.0

1. Upgrade NetBox to 4.7 first, following the
   [NetBox upgrade instructions](https://netboxlabs.com/docs/netbox/installation/upgrading/).
   NetBox 4.7 has its own PostgreSQL, Redis, and Python floors — check its release notes.
2. Upgrade the plugin: `pip install --upgrade netbox-bgp`
3. Run migrations: `python manage.py migrate`

Migration `0042` adds the `remote_prefix` column, makes `remote_address` nullable, and
adds two conditional unique constraints covering prefix-based sessions. No data is
modified: existing sessions keep their Remote Address and are unaffected.

Review any GraphQL clients for the `remote_address` nullability change before upgrading.
