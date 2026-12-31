# Changelog

## [0.4.4](https://github.com/sho7650/punyguard/compare/v0.4.3...v0.4.4) (2026-12-31)


### Bug Fixes

* give every install the same extension ID ([#27](https://github.com/sho7650/punyguard/issues/27)) ([bd9dd03](https://github.com/sho7650/punyguard/commit/bd9dd0328c2d4f901c2f2f35a2da752557eba47a))

## [0.4.3](https://github.com/sho7650/punyguard/compare/v0.4.2...v0.4.3) (2026-10-25)


### Bug Fixes

* drop stale settings loads on the options page ([8ce386d](https://github.com/sho7650/punyguard/commit/8ce386d7087beb7cc7be52dbef2e7780e7a36ea6))
* drop stale settings loads on the options page ([843547f](https://github.com/sho7650/punyguard/commit/843547f5272849bb0620275eeb7e817ed4bd8bb8))

## [0.4.2](https://github.com/sho7650/punyguard/compare/v0.4.1...v0.4.2) (2026-10-23)


### Bug Fixes

* treat the unspecified address :: as a private IP address ([e089e4b](https://github.com/sho7650/punyguard/commit/e089e4bc384a8f9db65d9ad5fe4c4a3ab5cfa015))

## [0.4.1](https://github.com/sho7650/punyguard/compare/v0.4.0...v0.4.1) (2026-10-23)


### Bug Fixes

* send the committed document, not the frame, to the warning page ([31315e1](https://github.com/sho7650/punyguard/commit/31315e124d5c06bdb824c6cda7edd1e6cbefaa03))
* send the committed document, not the frame, to the warning page ([204d5ed](https://github.com/sho7650/punyguard/commit/204d5ede20acdb72783c4bc168e5031dd000412a))

## [0.4.0](https://github.com/sho7650/punyguard/compare/v0.3.0...v0.4.0) (2026-10-21)


### Features

* block navigations that a service worker answers ([e1cfa85](https://github.com/sho7650/punyguard/commit/e1cfa8561b28a14d6ec63edc5839b18543dfcc66))
* block navigations that a service worker answers ([117af2e](https://github.com/sho7650/punyguard/commit/117af2e65a61d40600e93ef4cdf12415fb78138a))


### Bug Fixes

* catch a redirect that commits after an earlier navigation in the frame ([44a7632](https://github.com/sho7650/punyguard/commit/44a763270a272522cafffc00b977837e94810c57))
* keep navigation starts in session storage so a held redirect is caught ([03d6da6](https://github.com/sho7650/punyguard/commit/03d6da6c35fae182c4b7b961ab39a236de169f1d))

## [0.3.0](https://github.com/sho7650/punyguard/compare/v0.2.0...v0.3.0) (2026-10-18)


### Features

* block documents embedded with object and embed ([8a2706b](https://github.com/sho7650/punyguard/commit/8a2706b11a7461d3933407f2f26c19e0cc2597c4))
* block documents embedded with object and embed ([fe76134](https://github.com/sho7650/punyguard/commit/fe7613402b37615222c219d584e3ef2f926c4507))

## [0.2.0](https://github.com/sho7650/punyguard/compare/v0.1.1...v0.2.0) (2026-10-17)


### Features

* block URLs with userinfo and IP address hosts, with an options page ([7b02ffc](https://github.com/sho7650/punyguard/commit/7b02ffc3369da1734a80a3c06e2eaf40655c630f))
* block URLs with userinfo and IP address hosts, with an options page ([e35ab45](https://github.com/sho7650/punyguard/commit/e35ab45f57607cb6506532ec238ca85a49dd0897))

## [0.1.1](https://github.com/sho7650/punyguard/compare/v0.1.0...v0.1.1) (2026-10-16)


### Bug Fixes

* drop the password from the address bar and note incognito limits ([5f8531a](https://github.com/sho7650/punyguard/commit/5f8531af64833604b1314c6c9f6ce5807225c2e2))
* serialize protection checks, hide passwords and document incognito ([e2b98e4](https://github.com/sho7650/punyguard/commit/e2b98e44f6261edfdd0284ad34e3ce1c4eda5aaf))
* serialize protection checks, hide passwords and document incognito ([8a1bef3](https://github.com/sho7650/punyguard/commit/8a1bef3fb521620f1049727ef32ff57509561197))

## 0.1.0 (2026-10-16)


### Features

* add core modules for blocking IDN hosts ([244229b](https://github.com/sho7650/punyguard/commit/244229b6566e504e58107b15c577eb04cf0c43a4))
* add extension manifest, background worker and warning page ([ee1de0a](https://github.com/sho7650/punyguard/commit/ee1de0a90a45c3eb414a96f1872aac9389284d73))
* add extension manifest, background worker and warning page ([e7d1ff3](https://github.com/sho7650/punyguard/commit/e7d1ff3000dfd80b6635f4f0475b411f11dbbcb2))
* add icons, release workflow, e2e ci job and bilingual readme ([3ced1dd](https://github.com/sho7650/punyguard/commit/3ced1dd99d79bddc08561cdb57456fc91860cad3))
* add icons, release workflow, e2e ci job and bilingual readme ([09e23e0](https://github.com/sho7650/punyguard/commit/09e23e04658ab0cc4eac6c69041a003bb6069e82))
* toolchain for Chrome extension and core modules (Phase 1-2) ([d4a1a3d](https://github.com/sho7650/punyguard/commit/d4a1a3dd766c73b776d4ddb6a1744097a8a9c098))


### Bug Fixes

* build the tagged commit, scope release permissions and ship licenses ([0208801](https://github.com/sho7650/punyguard/commit/02088015a3abcf7088d55c401b7b2ada878cfd59))
* bundle the same punycode that tests run, and watch atomic saves ([ab9b123](https://github.com/sho7650/punyguard/commit/ab9b1237549aa66f7aaba720f960fd95b0080821))
* copy static files on watch events without a file name ([f41ce60](https://github.com/sho7650/punyguard/commit/f41ce60c5b5582008a34adfaeba9c5f4bbdc9b36))
* keep fragment directives in the original URL and match lang to the catalog ([d2db42f](https://github.com/sho7650/punyguard/commit/d2db42f297d0a1a8c4261e4188befe0db1050993))
* skip files release-please rewrites in oxfmt ([d8edd83](https://github.com/sho7650/punyguard/commit/d8edd83bc0cf27ff03c8e24ee66e45b6eefcd61e))
* skip files release-please rewrites in oxfmt ([4fd3a7f](https://github.com/sho7650/punyguard/commit/4fd3a7ff019acd7e12bce39451042dedcf5f45ed))
