# fail8ban-hub

The default catalog of the fail8ban hub: versioned `Jail` and `Scenario` items that a `HubSubscription` imports. An imported item always starts in dry-run. It runs live only after the subscription promotes it at its version.

The catalog format (`index.yaml`, `items/<kind>/<name>.yaml`) is in the fail8ban documentation, `docs/hub.md`.

## Versions

Each version is a signed tag `vX.Y.Z`. A subscription pins a tag or a commit. A tag never moves: a change is a new tag.

No version is released yet. Version 1.0.0 brings the built-in scenarios and jails of fail8ban.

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
