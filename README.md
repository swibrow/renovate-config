# renovate-config

Central [Renovate](https://docs.renovatebot.com) configuration inherited by **all**
`swibrow/*` repositories, applied automatically by the self-hosted renovate-operator
running in the `pitower` cluster (`home-ops`).

- Loaded via Renovate's [`inheritConfig`](https://docs.renovatebot.com/self-hosted-configuration/#inheritconfig)
  feature (`RENOVATE_INHERIT_CONFIG=true`).
- File name must stay `org-inherited-config.json` (the `inheritConfigFileName` default).
- Each repo's own `renovate.json*` (e.g. `swibrow/home-ops`) layers **on top** of this base.

Edit this file to change defaults for every repo at once.
