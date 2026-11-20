# Xiaomi Camera vendor files for flourite

MiCamera 6.8.002230.0 with the local Flourite r14 adaptation, an embedded custom
icon refresh, and native
components from OS3.0.308.0.WPRMIXM. Place this repository at
`vendor/xiaomi/flourite-miuicamera`, with the matching device companion.

The product selects the local Leica payload by default. Its three binary
parts live under `experimental-leica/proprietary/` and are joined by Soong.
The unsigned complete APK SHA-256 is
`0a78e3ff0db6e1decbebc8f791321ff8ff38647cca697bf8b240f45dd9c5c117`.
Platform signing is applied by the ROM build. Cloud AI is disabled.

The retained6.7 fallback consists of the three existing root APK parts:
`d661771a3931f45bf470a76ed94050f30889f3272c698ef9a7900fca28b639d6`.
Set `FLOURITE_MIUI_CAMERA_EXPERIMENTAL_LEICA=false` for a rollback build.

Follow `LEICA.md` in the device companion for pinned inputs and regeneration.
The three APK parts are required build inputs; local staging provenance and
old experiments are excluded. The custom icon is embedded in the 6.8 APK,
without a runtime overlay. All eleven DEX, the manifest and bundled libraries
remain identical to the working r14 payload; only launcher resources and stale
signing metadata are refreshed before ROM signing.

Native libraries are Flourite's coherent Global308 baseline, not flagship
donor HALs. The APK's own49 bundled libraries remain untouched. Proprietary
files remain subject to their respective owners' terms.
