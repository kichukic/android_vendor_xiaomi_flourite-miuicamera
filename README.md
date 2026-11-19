# Xiaomi Camera vendor files for flourite

MiCamera6.8.002230.0 with the local Flourite r14 adaptation and native
components from OS3.0.308.0.WPRMIXM. Place this repository at
`vendor/xiaomi/flourite-miuicamera`, with the matching device companion.

The product selects the local Leica payload by default. Its three binary
parts live under `experimental-leica/proprietary/` and are joined by Soong.
The unsigned complete APK SHA-256 is
`eb3fa708d7bc563d3b3bc9c5f228775607a080d35fa746a55fab250d1f2e2d68`.
Platform signing is applied by the ROM build. Cloud AI is disabled.

The retained6.7 fallback consists of the three existing root APK parts:
`d661771a3931f45bf470a76ed94050f30889f3272c698ef9a7900fca28b639d6`.
Set `FLOURITE_MIUI_CAMERA_EXPERIMENTAL_LEICA=false` for a rollback build.

Follow `LEICA.md` in the device companion for pinned inputs and regeneration.
The three APK parts are required build inputs; local staging provenance and
old experiments are excluded. The custom icon comes from the device overlay.

Native libraries are Flourite's coherent Global308 baseline, not flagship
donor HALs. The APK's own49 bundled libraries remain untouched. Proprietary
files remain subject to their respective owners' terms.
