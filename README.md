# fail8ban-hub

The default catalog of the fail8ban hub: versioned `Jail` and `Scenario` items that a `HubSubscription` imports. An imported item always starts in dry-run. It runs live only after the subscription promotes it at its version.

The catalog format (`index.yaml`, `items/<kind>/<name>.yaml`) is in the fail8ban documentation, `docs/hub.md`.

## Versions

Each version is a signed tag `vX.Y.Z`. A subscription pins a tag or a commit. A tag never moves: a change is a new tag.

Version 1.0.0 is the first version. It holds the five built-in scenarios of fail8ban and four jails.

## Items of v1.0.0

All items are at version 1.0.0. The input column is the type of log input that the item needs. None of the items is derived from a fail2ban filter.

| Kind | Name | Input | Description |
|---|---|---|---|
| Jail | `envoy-login` | `envoy-gateway` | Five failed logins (401) on `/login`, `/signin` or `/sign_in` within 10 minutes. |
| Jail | `stalwart` | `regex` | Three Stalwart invalid EHLO events within 6 hours. |
| Jail | `stalwart-scan` | `regex` | One Stalwart scan-ban event. |
| Jail | `warpgate-ssh` | `json` | Five failed Warpgate SSH logins within 10 minutes. |
| Scenario | `http-4xx-burst` | `envoy-gateway` | A burst of 31 client errors (4xx). |
| Scenario | `http-bad-user-agents` | `envoy-gateway` | Two requests within one hour with the user agent of a known scanner. |
| Scenario | `http-login-bruteforce` | `envoy-gateway` | Repeated 401 or 403 answers on a login path. |
| Scenario | `http-request-rate` | `envoy-gateway` | More than 300 requests in a burst, or a steady rate above 1 per second. |
| Scenario | `http-scanner-paths` | `envoy-gateway` | Three probes of known scanner paths within one minute. |

The scenarios name the built-in scenario of the same name (`builtin:`), so each one follows the lists and the bucket of the fail8ban release that runs it. The stalwart jails need a `regex` parser with an `event` group, and `warpgate-ssh` needs a `json` parser, as in `charts/fail8ban/examples` of fail8ban.

## Signing key

Every tag is signed with this SSH key. The fail8ban chart lists it as the default `verify.publicKeys`.

```
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIGr+QimgOq3iL/Wfeh13pkQSaW4J9ATiKRUTjIBs4D/m fail8ban-hub
```

Fingerprint: `SHA256:iV0Qsatpqc6s9KTlj9y++6AIZxZ/9JukVVkh+238RMc`

Verify a tag with git:

```sh
echo 'fail8ban-hub namespaces="git" ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIGr+QimgOq3iL/Wfeh13pkQSaW4J9ATiKRUTjIBs4D/m' > allowed_signers
git -c gpg.ssh.allowedSignersFile=allowed_signers verify-tag v1.0.0
```

## License

This catalog is free software: you can redistribute it and modify it under the terms of the GNU General Public License as published by the Free Software Foundation, version 2 of the License or (at your option) any later version (`GPL-2.0-or-later`), see [LICENSE](LICENSE).

fail2ban uses the same license, so an item derived from an upstream fail2ban filter fits in the catalog. Such an item keeps the copyright notice of its upstream filter.
