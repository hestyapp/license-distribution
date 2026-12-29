# license-distribution

The files every Hesty installation may fetch from `https://licenses.hesty.app`. **Everything in this repository is
public**, or will be: GitHub Pages serves it.

| Path | What |
| --- | --- |
| `v1/revocations.json` | The signed list of revoked licence IDs |
| `v1/releases.json` | The signed list of Hesty's releases, from the first public release on |
| `CNAME` | The address GitHub Pages answers at |

Both lists are signed; an installation ignores one whose signature does not verify. They hold no customer data: licence
IDs are opaque.

Nothing else goes in: no request, no licence, no token, no key. The files are written by the signing tool's `site`
command from the private records and copied here unchanged. Never edit them by hand.
