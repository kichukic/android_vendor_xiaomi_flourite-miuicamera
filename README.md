# Xiaomi Camera vendor files for flourite

MiCamera6.8.002230.0 with the local Flourite r18 adaptation: r17 CN-only telephoto
selection and a restored adaptive custom lens icon, retaining r14 capture fixes.
CN telephoto AF at2.5x/3x remains unresolved; this update does not fix focus.
Native
components from OS3.0.308.0.WPRMIXM. Place this repository at
`vendor/xiaomi/flourite-miuicamera`, with the matching device companion.

The product selects the local Leica payload by default. Its three binary
parts live under `experimental-leica/proprietary/` and are joined by Soong.
The unsigned complete APK SHA-256 is
`324cdae9ef59a16487bc79967d31c1f58544f68fc8a2fdb319417d17cffde779`.
Platform signing is applied by the ROM build. Cloud AI is disabled.

The retained6.7 fallback consists of the three existing root APK parts:
`d661771a3931f45bf470a76ed94050f30889f3272c698ef9a7900fca28b639d6`.
Set `FLOURITE_MIUI_CAMERA_EXPERIMENTAL_LEICA=false` for a rollback build.

Follow `LEICA.md` in the device companion for pinned inputs and regeneration.
The three APK parts are required build inputs; local staging provenance and
old experiments are excluded. The custom icon is embedded in the 6.8 APK,
without a runtime overlay. All eleven DEX and49 bundled libraries remain
identical to r17. The only differences from r17 are one new adaptive wrapper,
its appended resource entry and the application icon reference. The original
foreground PNGs retain their exact bytes; no donor resource package is relinked.
AF, post-processing, HALs and Global lens routing are unchanged. Old payloads
are preserved locally for rollback before staging; provenance includes the
known AF issue and the CN routing scope.

Native libraries are Flourite's coherent Global308 baseline, not flagship
donor HALs. The APK's own49 bundled libraries remain untouched. Proprietary
files remain subject to their respective owners' terms.
