## [Unreleased](https://github.com/readium/readium-js/tree/HEAD)

[Full Changelog](https://github.com/readium/readium-js/compare/0.17...HEAD)

**Merged pull requests:**

- updated zip lib \(WIP, not tested yet\) [\#92](https://github.com/readium/readium-js/pull/92) ([danielweck](https://github.com/danielweck))

## [0.17](https://github.com/readium/readium-js/tree/0.17) (2015-03-20)

[Full Changelog](https://github.com/readium/readium-js/compare/0.15...0.17)

**Closed issues:**

- Windows Store WebView "safe" DOM mutations [\#91](https://github.com/readium/readium-js/issues/91)

- SVG spine item: no head element =\> base injection fatally fails [\#90](https://github.com/readium/readium-js/issues/90)

- NCX supported in code, but unused feature? \(only EPUB3 navigation document?\) [\#89](https://github.com/readium/readium-js/issues/89)

- Use of new Blob\(\) causes problems on Android [\#79](https://github.com/readium/readium-js/issues/79)

- Programmatic fetch: resource cache invalidation strategy + cleanup / flush [\#60](https://github.com/readium/readium-js/issues/60)

**Merged pull requests:**

- support for HTML injection of MathJax and epubReadingSystem in cloud reader [\#88](https://github.com/readium/readium-js/pull/88) ([danielweck](https://github.com/danielweck))

- Replace image href in SVG element with blob url [\#81](https://github.com/readium/readium-js/pull/81) ([johanpoirier](https://github.com/johanpoirier))

- Feature/resource cache configuration [\#80](https://github.com/readium/readium-js/pull/80) ([aadamowski](https://github.com/aadamowski))

- Resource cache invalidation. [\#69](https://github.com/readium/readium-js/pull/69) ([aadamowski](https://github.com/aadamowski))

- Issue 54 IE fixes - construct the DOM using document.write. [\#56](https://github.com/readium/readium-js/pull/56) ([aadamowski](https://github.com/aadamowski))

## [0.15](https://github.com/readium/readium-js/tree/0.15) (2014-09-12)

[Full Changelog](https://github.com/readium/readium-js/compare/Release-0.10...0.15)

**Fixed bugs:**

- Regression: cloud reader does not load epubReadingSystem and MathJAX anymore [\#71](https://github.com/readium/readium-js/issues/71)

- ZIP iframe loader does not implement all the "basic iframe loader" methods [\#67](https://github.com/readium/readium-js/issues/67)

- Adobe-obfuscated fonts are not being de-obfuscated [\#66](https://github.com/readium/readium-js/issues/66)

- Internet Explorer "details" view, XPathResult is undefined [\#55](https://github.com/readium/readium-js/issues/55)

- Zipped EPUBs not working on Internet Explorer [\#52](https://github.com/readium/readium-js/issues/52)

**Closed issues:**

- Application crashes in ios devices on increasing the font size [\#58](https://github.com/readium/readium-js/issues/58)

- Images not resizing to fit the screen in scrollview [\#57](https://github.com/readium/readium-js/issues/57)

- In 2 pages mode, the second page may not show up entirely [\#49](https://github.com/readium/readium-js/issues/49)

- Reading position is lost when resizing the browser window in a reflow document [\#48](https://github.com/readium/readium-js/issues/48)

- Unprecise CFI for getFirstVisibleElementCfi\(\) / cfi\_navigation\_logic.js [\#47](https://github.com/readium/readium-js/issues/47)

- openPackageDocument callback should wait for iframe to render [\#18](https://github.com/readium/readium-js/issues/18)

- epub-fetch module treatment of css ressources [\#3](https://github.com/readium/readium-js/issues/3)

**Merged pull requests:**

- Submodule update with @larsvoigt's work [\#70](https://github.com/readium/readium-js/pull/70) ([dmitrym0](https://github.com/dmitrym0))

- getWidthFactor \(readium-js\) [\#68](https://github.com/readium/readium-js/pull/68) ([danielweck](https://github.com/danielweck))

- MathJax support, non-delayed epubReadingSystem & iframe security fix [\#62](https://github.com/readium/readium-js/pull/62) ([JCCR](https://github.com/JCCR))

- More fixes for Firefox XML namespace handling incompatibilities in package document parser [\#50](https://github.com/readium/readium-js/pull/50) ([JCCR](https://github.com/JCCR))

- Fetch SCRIPT, IFRAME srcs when fetching programmatically. [\#46](https://github.com/readium/readium-js/pull/46) ([aadamowski](https://github.com/aadamowski))

- programmatic asset fetch, iframe source attribute re-initialised \(no contentDocument swap\) [\#45](https://github.com/readium/readium-js/pull/45) ([danielweck](https://github.com/danielweck))

- Hotfix/css url regexps [\#44](https://github.com/readium/readium-js/pull/44) ([aadamowski](https://github.com/aadamowski))

- Stop fetching media assets programmatically if the EPUB is exploded. [\#43](https://github.com/readium/readium-js/pull/43) ([aadamowski](https://github.com/aadamowski))

- Feature/epub module refactoring [\#42](https://github.com/readium/readium-js/pull/42) ([aadamowski](https://github.com/aadamowski))

- Feature/epub module refactoring [\#41](https://github.com/readium/readium-js/pull/41) ([aadamowski](https://github.com/aadamowski))

- Feature/epub module refactoring [\#40](https://github.com/readium/readium-js/pull/40) ([aadamowski](https://github.com/aadamowski))

- Support audio and video tags in epub-fetch [\#39](https://github.com/readium/readium-js/pull/39) ([aadamowski](https://github.com/aadamowski))

- Fix a bug with iBooks display options fetching. [\#38](https://github.com/readium/readium-js/pull/38) ([aadamowski](https://github.com/aadamowski))

- Feature/epub module refactoring [\#36](https://github.com/readium/readium-js/pull/36) ([aadamowski](https://github.com/aadamowski))

- Remove unused getEpub3Toc method [\#35](https://github.com/readium/readium-js/pull/35) ([aadamowski](https://github.com/aadamowski))

- Feature/epub module refactoring [\#34](https://github.com/readium/readium-js/pull/34) ([aadamowski](https://github.com/aadamowski))

- No export for console\_shim [\#33](https://github.com/readium/readium-js/pull/33) ([yuriyp](https://github.com/yuriyp))

- Proper escape for navPoint links with quotation marks etc. [\#32](https://github.com/readium/readium-js/pull/32) ([yuriyp](https://github.com/yuriyp))

- Feature/epub module refactoring [\#31](https://github.com/readium/readium-js/pull/31) ([aadamowski](https://github.com/aadamowski))

- Add missing "var" keyword to avoid implicit global variable usage. [\#30](https://github.com/readium/readium-js/pull/30) ([aadamowski](https://github.com/aadamowski))

- Fix Firefox XML namespace handling incompatibilities in package document parser [\#29](https://github.com/readium/readium-js/pull/29) ([aadamowski](https://github.com/aadamowski))

- Better Safari Support [\#28](https://github.com/readium/readium-js/pull/28) ([pusherman](https://github.com/pusherman))

- Externalizing openPageRequest \(to separate its lifecycle from Readium's one\) [\#27](https://github.com/readium/readium-js/pull/27) ([yuriyp](https://github.com/yuriyp))

- Feature/epub fetch refactoring [\#26](https://github.com/readium/readium-js/pull/26) ([aadamowski](https://github.com/aadamowski))

- Feature/epub fetch refactoring [\#25](https://github.com/readium/readium-js/pull/25) ([aadamowski](https://github.com/aadamowski))

- Initial changes for cross-platform support  [\#24](https://github.com/readium/readium-js/pull/24) ([yuriyp](https://github.com/yuriyp))

- Fix a bug with CSS url\(\) replacement [\#22](https://github.com/readium/readium-js/pull/22) ([aadamowski](https://github.com/aadamowski))

- Feature/deep link cfi resolve [\#21](https://github.com/readium/readium-js/pull/21) ([bormind](https://github.com/bormind))

- Feature/font mangling [\#19](https://github.com/readium/readium-js/pull/19) ([aadamowski](https://github.com/aadamowski))

- Add support for passing options into the reader [\#15](https://github.com/readium/readium-js/pull/15) ([dmitrym0](https://github.com/dmitrym0))

- Correctly check if rootUrl ends with ".epub" [\#14](https://github.com/readium/readium-js/pull/14) ([pivotal-versapub](https://github.com/pivotal-versapub))

- Touch gestures [\#13](https://github.com/readium/readium-js/pull/13) ([JCCR](https://github.com/JCCR))

- Fix TOC URL resolution and related function definition scopes in package\_document.js [\#12](https://github.com/readium/readium-js/pull/12) ([aadamowski](https://github.com/aadamowski))

- Feature/web annotations [\#11](https://github.com/readium/readium-js/pull/11) ([dmitrym0](https://github.com/dmitrym0))

- Media Overlays initial implementation [\#9](https://github.com/readium/readium-js/pull/9) ([yuriyp](https://github.com/yuriyp))

- Remove built-in touch gesture support. Hosts now have to implement their own. [\#37](https://github.com/readium/readium-js/pull/37) ([JCCR](https://github.com/JCCR))

- Initial changes for cross-platform support [\#23](https://github.com/readium/readium-js/pull/23) ([yuriyp](https://github.com/yuriyp))

- Adding blank data for non-smilled spine items [\#20](https://github.com/readium/readium-js/pull/20) ([yuriyp](https://github.com/yuriyp))

- Get access to the epub model [\#4](https://github.com/readium/readium-js/pull/4) ([pivotal-versapub](https://github.com/pivotal-versapub))

## [Release-0.10](https://github.com/readium/readium-js/tree/Release-0.10) (2013-12-20)

**Merged pull requests:**

- Fix missing markup parser definition. [\#10](https://github.com/readium/readium-js/pull/10) ([aadamowski](https://github.com/aadamowski))

- Implement Adobe font deobfuscation algorithm [\#8](https://github.com/readium/readium-js/pull/8) ([aadamowski](https://github.com/aadamowski))

- Added a way to access the original toc url [\#7](https://github.com/readium/readium-js/pull/7) ([ryanackley](https://github.com/ryanackley))

- Changes to get table of contents working in readium-js-viewer [\#6](https://github.com/readium/readium-js/pull/6) ([ryanackley](https://github.com/ryanackley))

- Added a missing dependency [\#5](https://github.com/readium/readium-js/pull/5) ([ryanackley](https://github.com/ryanackley))

- Fix build errors when using optional switches. [\#2](https://github.com/readium/readium-js/pull/2) ([aadamowski](https://github.com/aadamowski))

- Feature/static viewer [\#1](https://github.com/readium/readium-js/pull/1) ([bormind](https://github.com/bormind))



\* *This Change Log was automatically generated by [github_changelog_generator](https://github.com/skywinder/Github-Changelog-Generator)*