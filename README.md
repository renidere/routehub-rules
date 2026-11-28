# RouteHub public rule bundles

This repository contains routing data, signed manifests and a public verification
key only. It contains no application source, credentials, account data or private
signing key.

`bundle.json` is one complete JSON envelope: a base64-encoded manifest, its usign
detached signature and the base64 payloads named by the manifest. The manifest
records a monotonic version, publication date, exact file names, sizes and SHA256.
`SOURCES.json` records immutable upstream locations and their provenance.

The current collection preserves the itdoginfo/allow-domains presets, including
`google_ai`, and IPv4 lists. It is not a proxy service or an AI API. Publishing a
bundle does not promise that a particular external service is accessible.

Clients must pin the trusted verification key independently, then validate the
signature, complete file set, sizes, hashes and anti-rollback state before use.
Do not trust a replacement key supplied with downloaded data. The reference
public key fingerprint is `03b2360860743e28`.

Primary: <https://raw.githubusercontent.com/renidere/routehub-rules/main/bundle.json>.
Mirror: <https://cdn.jsdelivr.net/gh/renidere/routehub-rules@1/bundle.json>.
For immutable access, replace `1` with an exact data version tag or public commit.

The publisher must request and hash-check the complete immutable bundle through
the mirror before declaring a version mirrored. A first cache miss still needs
the origin; the retained semver channel may temporarily serve an earlier signed version.
An unavailable or stale source must leave the client's last-good rules intact.

Upstream data: [itdoginfo/allow-domains](https://github.com/itdoginfo/allow-domains).
Storage/cache behaviour: [jsDelivr documentation](https://github.com/jsdelivr/jsdelivr#github).
Upstream contents retain their upstream terms and provenance.
