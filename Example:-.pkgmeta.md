This is an example config for the [packager](https://github.com/BigWigsMods/packager).

**.pkgmeta**
```
ignore:
    - LICENSE
    - README.md
    - CHANGELOG.md
    - Libs/*/LICENSE
    - Libs/*.toc
    - Libs/LibStub/tests
    - Screenshot.lua
    - Images

externals:
    Libs/LibStub:
        url: https://repos.wowace.com/wow/libstub/trunk
        curse-slug: libstub

tools-used:
    - gallery-generator
```
Please keep in mind, that we don't like to publish the Screenshot.lua and Images. That would just bloat the zip-file unnecessarily.
Therefore you should not load the Screenshot.lua in your published toc-file.

**MyAddon.toc**
```
## Interface: 100205
## Title: My Addon

Libs\LibStub\LibStub.lua
#@do-not-package@
Screenshot.lua
#@end-do-not-package@
```