## Migracja z zpe-projekty

```shell
git submodule set-url packages/zpe-port https://github.com/MaxCooltura/zpe-port.git
git submodule sync
git submodule update --init --recursive
```