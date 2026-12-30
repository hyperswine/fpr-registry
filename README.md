# fpr-registry

The default registry of `fpr pkg`, the FP-RISC package manager. It is plain files:
`index/NAME.json` lists a package's versions, and each archive is beside this file.

```sh
fpr pkg add hdl
```

## Publishing

From the package's directory, with this repository cloned next to it:

```sh
fpr pkg pack NAME VERSION ENTRY.fpr --out=../fpr-registry
cd ../fpr-registry && git add -A && git commit -m "NAME VERSION" && git push
```

`pack` prints every file it publishes. A published version never changes: publish a new
version instead. Each release is checked against the SHA-256 in its index; indexes are
not signed.

## Scripting

Scripts around this project (build, test, release and other tooling) are written in [Sol](https://github.com/hyperswine/fprisc), the scripting language of the FP-RISC toolchain, and run with `sol script.sol`. Write new scripts in Sol only: no new Bash or Python scripts.
