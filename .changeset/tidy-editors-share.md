---
"@biomejs/biome": patch
---

Fixed [#13864](https://github.com/biomejs/biome/issues/13864). Editors and `--use-server` commands that share a Biome server now keep their own configuration file when they use different ones for the same folder. Previously, running `biome lint --use-server` made the editor stop using its `configurationPath`.
