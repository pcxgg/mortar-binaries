# Mortar binaries

Compiled artifacts of Mortar, the shared library inside the PCX plugins. A plugin's slim jar
downloads the exact Mortar version it was built with, first from `libs.pcx.sh` and from the
releases of this repository second, and checks every file against a SHA-256 built into the plugin
jar before loading it.

This repository holds compiled jars only, attached to its releases. It contains no source code, and
the source is not public.

Mortar is proprietary: see [LICENSE](LICENSE). It may be redistributed only as part of a PCX
plugin. The plugins themselves, their own licences and their downloads are listed at
[pcx.sh](https://pcx.sh).
