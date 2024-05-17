# Multiple outputs

Syft can also output _multiple_ files in differing formats by appending
`=<file>` to the option, for example to output Syft JSON and SPDX JSON:

```shell
syft <image> -o syft-json=sbom.syft.json -o spdx-json=sbom.spdx.json
```
