# kazexor-photos-builder

Automated GitHub Actions builder for **Google Photos** patched with [k4z3x0r/kazexor-patches](https://github.com/k4z3x0r/kazexor-patches) using [MorpheApp/morphe-cli](https://github.com/MorpheApp/morphe-cli), built **without** the `GmsCore / MicroG-RE support` patch (for stock / Sandboxed Google Play Services).

## Outputs

Every release publishes both artifacts in [Releases](../../releases):

- **Standalone APK** (`google-photos-k4z3x0r-v<version>-all.apk`) — signed with a private keystore, `GmsCore / MicroG-RE support` excluded.
- **Magisk / KernelSU module** (`google-photos-k4z3x0r-module-v<version>-all.zip`) — includes stock split APKs and bind-mounts the patched APK without MicroG. Use [zygisk-detach](https://github.com/j-hc/zygisk-detach) to detach Google Photos from the Play Store.

## Automation

- **Scheduled checks:** [CI](../../actions/workflows/ci.yml) runs twice daily (`04:15` and `16:15` UTC) and triggers a new build whenever `k4z3x0r/kazexor-patches` or the target Google Photos version updates.
- **Manual build:** Trigger [CI](../../actions/workflows/ci.yml) with `force_build: true`, or run [Build Modules](../../actions/workflows/build.yml) directly.

## Required GitHub Secrets

Signing keys are never committed to this repository. Set these repository secrets before running the build workflow:

| Secret | Description |
| --- | --- |
| `RVB_KEYSTORE_B64` | Base64-encoded PKCS#12 keystore (`.p12`) |
| `RVB_KEYSTORE_PASS` | Keystore and key entry password |
| `RVB_KEYSTORE_ALIAS` | Key entry alias |

## Credits

- Patches: [k4z3x0r/kazexor-patches](https://github.com/k4z3x0r/kazexor-patches)
- Builder base: [byehi98/revanced-builder](https://github.com/byehi98/revanced-builder) & [j-hc/revanced-magisk-module](https://github.com/j-hc/revanced-magisk-module)
- Patcher CLI: [MorpheApp/morphe-cli](https://github.com/MorpheApp/morphe-cli)
