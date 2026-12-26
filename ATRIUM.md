# Synapse for Atrium

Fork of [element-hq/synapse](https://github.com/element-hq/synapse) (AGPL-3.0), used as the chat homeserver of Atrium.

**This repository is public.** Do not commit secrets, hostnames, account IDs or deployment configuration.
Deployment lives in the private Atrium repository.

| Ref | Purpose |
|---|---|
| `develop` | Mirror of upstream; never commit here |
| `atrium` | Upstream release plus Atrium changes; images are built from its tags |
| `atrium-<synapse version>-<n>` | Immutable build tag, e.g. `atrium-1.167.1-1` |

Current base: `v1.167.1`. Atrium changes to Synapse code: none.

## Update to a new upstream release

```sh
git remote add upstream https://github.com/element-hq/synapse.git   # once
git fetch upstream tag vX.Y.Z --no-tags
git switch atrium && git merge vX.Y.Z
# read docs/upgrade.md, update "Current base" above, commit
git tag -a atrium-X.Y.Z-1 -m "Synapse X.Y.Z for Atrium"
git push origin atrium atrium-X.Y.Z-1
```

Do not push upstream `v*` tags here: they trigger upstream's release workflows.

Keep changes to upstream files small. Anyone who uses a modified version over the network must be offered
its source (AGPL section 13), so push every change here before it is deployed.
