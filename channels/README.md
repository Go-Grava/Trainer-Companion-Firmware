# OTA channel manifests

The Trainer Companion firmware updater looks for signed channel files:

- `development.manifest` and `development.manifest.sig`
- `stable.manifest` and `stable.manifest.sig`

**None are published yet.** Missing manifests are intentional: the client must fail closed until an approved binary and matching detached ECDSA signature are available.

## Publishing contract

The manifest format begins with `TCOTA1` and the exact ordered ASCII lines `hardware`, `channel`, `version`, `length`, `sha256` and `url`, each terminated by LF. The signature file holds a detached binary DER ECDSA P-256/SHA-256 signature of the raw manifest bytes. The referenced image is a GitHub Release asset named `crowpanel_companion.bin` from **this repository**, at the signed tag.

Do **not** put private keys, temporary test images, unsigned placeholders or in-progress manifests in this folder. Each channel must advance only after human approval, CI validation and applicable device acceptance tests.
