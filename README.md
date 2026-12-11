# lawton1964.github.io

Root of the GitHub Pages site. It holds:

- `.well-known/assetlinks.json`: proves the Diverse Universe Android app (`io.github.lawton1964.diverseuniverse`) and this website have the same owner, so the app opens full-screen without a browser bar.
- `index.html`: forwards to the app at `/diverse-universe/`.

When Google Play shows the **app signing key** SHA-256 fingerprint (Play Console → Test and release → App integrity), add it to the `sha256_cert_fingerprints` list next to the upload key.
