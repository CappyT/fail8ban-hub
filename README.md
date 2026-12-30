# fail8ban-hub

The default catalog of the fail8ban hub: versioned `Jail` and `Scenario` items that a `HubSubscription` imports. An imported item always starts in dry-run. It runs live only after the subscription promotes it at its version.

The catalog format (`index.yaml`, `items/<kind>/<name>.yaml`) is in the fail8ban documentation, `docs/hub.md`.

## Versions

Each version of the catalog is a signed tag `vX.Y.Z`. A subscription pins a tag or a commit. A tag never moves: a change is a new tag.

Each item has its own version in `index.yaml`. An item gets a higher version when its spec changes. The importer then puts the item back in dry-run until the subscription promotes the new version.

## Items

The input column is the type of log input that the item needs. None of the items is derived from a fail2ban filter.

| Kind | Name | Version | Input | Description |
|---|---|---|---|---|
| Jail | `envoy-login` | 1.1.0 | `envoy-gateway` | Five failed logins (POST with 401) on `/login`, `/signin` or `/sign_in` within 10 minutes. |
| Jail | `stalwart` | 1.0.0 | `regex` | Three Stalwart invalid EHLO events within 6 hours. |
| Jail | `stalwart-scan` | 1.0.0 | `regex` | One Stalwart scan-ban event. |
| Jail | `vaultwarden` | 1.0.0 | `any` | Ten failed Vaultwarden logins or wrong admin tokens within 10 minutes. |
| Jail | `warpgate-ssh` | 1.0.0 | `json` | Five failed Warpgate SSH logins within 10 minutes. |
| Jail | `warpgate-ssh-flood` | 1.0.0 | `envoy-gateway` | Twenty SSH connections to the TCPRoute `warpgate-ssh` within 10 minutes. |
| Scenario | `http-4xx-burst` | 1.2.0 | `envoy-gateway` | A burst of 31 client errors (4xx), without the 401 and 404 answers under `/v2/` and without the requests of a page of another site. |
| Scenario | `http-bad-user-agents` | 1.0.0 | `envoy-gateway` | Two requests within one hour with the user agent of a known scanner. |
| Scenario | `http-fake-browser` | 1.0.0 | `envoy-gateway` | Two requests within one hour with the JA4 of an HTTP library and the user agent of a browser. |
| Scenario | `http-login-bruteforce` | 1.0.0 | `envoy-gateway` | Repeated 401 or 403 answers on a login path. |
| Scenario | `http-request-rate` | 1.0.0 | `envoy-gateway` | More than 300 requests in a burst, or a steady rate above 1 per second. |
| Scenario | `http-scanner-paths` | 1.0.0 | `envoy-gateway` | Three probes of known scanner paths within one minute. |
| Scenario | `http-scanner-paths-wide` | 1.0.0 | `envoy-gateway` | Three probes of scanner paths under any directory, or of any `.php` path, within one minute. |

The scenarios name a built-in scenario (`builtin:`), so each one follows the lists and the bucket of the fail8ban release that runs it. `http-4xx-burst` keeps the bucket of the built-in and sets its own filter: it leaves out the answers 401 and 404 under `/v2/`, which a normal `docker push` to a container registry gets. Like the built-in, it skips the requests of a page of another site, see [the http-4xx-burst requirements](#http-4xx-burst). WebDAV, CalDAV and S3 clients also get bursts of 4xx in normal use. A site with such clients keeps `http-4xx-burst` in dry-run or uses an own scenario. `http-scanner-paths-wide` adds entries to the list of `http-scanner-paths`, for sites that serve no PHP. `http-fake-browser` needs fail8ban v0.7.0 or later and the JA4 setting of the gateway.

The stalwart jails need a `regex` parser with an `event` group, and `warpgate-ssh` needs a `json` parser, as in `charts/fail8ban/examples` of fail8ban. `vaultwarden` matches the raw line, so it fits any parser. The comment at the top of each item file says what the item needs.

## Requirements

### The path on Envoy Gateway

`envoy-login`, `http-4xx-burst`, `http-login-bruteforce`, `http-scanner-paths` and `http-scanner-paths-wide` read the field `path` of the `envoy-gateway` preset. When the gateway has a client IP detection, remove the request header `x-envoy-original-path` early, in a `ClientTrafficPolicy` of the gateway:

```yaml
spec:
  headers:
    earlyRequestHeaders:
      remove:
        - x-envoy-original-path
```

### http-4xx-burst

- fail8ban v0.8.0 or later. The filter uses `exists`, which fail8ban v0.7.0 and earlier refuse. On such a release, the subscription reports the item as `Invalid` and deletes its resource `hub-http-4xx-burst`, so the earlier version of the item stops too. Pin the tag v1.2.0 until fail8ban runs v0.8.0.
- The access log format of the gateway needs the field `sec-fetch-site: "%REQ(SEC-FETCH-SITE)%"`, and `ja4` with the JA4 setting, see [the access log](https://github.com/CappyT/fail8ban/blob/main/docs/gateway.md#the-access-log) and [requests of another site](https://github.com/CappyT/fail8ban/blob/main/docs/scenarios.md#requests-of-another-site). Without `sec-fetch-site`, the item counts every 4xx, and a page of another site can get its visitors banned. Without `ja4`, the item skips a script that forges the header.

### vaultwarden

- Vaultwarden 1.37.4 or later.
- Vaultwarden takes the client address from the header that `IP_HEADER` names. The proxy must set that header itself. Envoy Gateway does not set the default header.
- Behind Envoy Gateway without a client IP detection, set `IP_HEADER=X-Envoy-External-Address`.
- With a client IP detection, set `IP_HEADER=X-Forwarded-For` and set `IP_HEADER_TRUSTED_PROXIES` to the pod range of the proxy. When a CDN is in front, add the CDN ranges.

### stalwart-scan

- Stalwart 1.3.0 or later.
- Stalwart must take the HTTP client address from the peer, from PROXY protocol, or from `X-Forwarded-For` with the correct hop count. Behind Envoy, Stalwart must not take it from the header `Forwarded`.

### warpgate-ssh

- Only the proxy may reach the Warpgate port, because Warpgate accepts a PROXY header from any peer. Set a NetworkPolicy that allows only the proxy.

### warpgate-ssh-flood

- The listener of the SSH route is port 22. Browsers refuse to connect to port 22, and they accept other ports such as 2222.
- The access log format of the gateway needs the field `upstream_cluster: "%UPSTREAM_CLUSTER%"`.

## Subscribe

This subscription reads the default hub of the fail8ban chart, pinned to the tag v1.3.0. It runs `envoy-login` live at version 1.1.0 with the content of that digest, and `http-scanner-paths` in dry-run:

```yaml
apiVersion: fail8ban.io/v1alpha1
kind: HubSubscription
metadata:
  name: hub
  namespace: fail8ban
spec:
  repository:
    ref:
      tag: v1.3.0
  items:
    - kind: Jail
      name: envoy-login
      input: envoy-gateway-logs
    - kind: Scenario
      name: http-scanner-paths
      input: envoy-gateway-logs
  promote:
    - name: envoy-login
      version: 1.1.0
      digest: sha256:6533cb3821d4dca01e24fb2f2c6ff2e96d68112509cf934200cf35155eaad444
```

Without `repository.url`, the subscription checks the tag with the keys of the chart value `hub.publicKeys`, which hold the signing key below. A subscription that sets `repository.url` needs `verify.publicKeys`, else nothing is checked.

## Signing key

Every tag is signed with this SSH key. The fail8ban chart lists it as the default `hub.publicKeys`.

```
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIGr+QimgOq3iL/Wfeh13pkQSaW4J9ATiKRUTjIBs4D/m fail8ban-hub
```

Fingerprint: `SHA256:iV0Qsatpqc6s9KTlj9y++6AIZxZ/9JukVVkh+238RMc`

Verify a tag with git:

```sh
echo 'fail8ban-hub namespaces="git" ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIGr+QimgOq3iL/Wfeh13pkQSaW4J9ATiKRUTjIBs4D/m' > allowed_signers
git -c gpg.ssh.allowedSignersFile=allowed_signers verify-tag v1.3.0
```

## License

This catalog is free software: you can redistribute it and modify it under the terms of the GNU General Public License as published by the Free Software Foundation, version 2 of the License or (at your option) any later version (`GPL-2.0-or-later`), see [LICENSE](LICENSE).

fail2ban uses the same license, so an item derived from an upstream fail2ban filter fits in the catalog. Such an item keeps the copyright notice of its upstream filter.
