# selinuxd-image

[selinuxd](https://github.com/containers/selinuxd)'s el9 image, built from
upstream's own `images/el9/Dockerfile` at a pinned commit, unchanged, because
upstream's images on `quay.io/security-profiles-operator` have not been
rebuilt since 2023 ([containers/selinuxd#167](https://github.com/containers/selinuxd/issues/167)).
This repository holds only the build; the code is upstream's.

| Tag | Moves |
| --- | --- |
| `ghcr.io/janwelker/selinuxd-el9:el9` | Every build |
| `ghcr.io/janwelker/selinuxd-el9:el9-<date>-<commit>` | Never |

| Rule | Why |
| --- | --- |
| Rebuilt every Monday without cache | The base image's package fixes only arrive with a rebuild |
| Commit pinned in the workflow, bumped by Renovate | A new upstream commit is a reviewed change, not a moving branch |
| `linux/amd64` only | The only architecture the consumer runs |
| No tag before the smoke test and a Trivy gate on fixable criticals | A tag is what consumers pin |
| Signed with cosign, keyless | Shows the image came from this workflow |

Verify a digest:

```bash
cosign verify ghcr.io/janwelker/selinuxd-el9@sha256:<digest> \
  --certificate-identity-regexp '^https://github\.com/JanWelker/selinuxd-image/' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

Once upstream publishes current images again, this repository is archived.
