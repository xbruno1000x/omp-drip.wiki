# omp-drip Wiki

**English** · [Português (Brasil)](https://github.com/xbruno1000x/omp-drip/wiki/Inicio-pt-BR) · [Languages](https://github.com/xbruno1000x/omp-drip/wiki)

`omp-drip` synchronizes CJ-style clothing by body slot through an open.mp
server component and a SA-MP client plugin.

## Guides

- [Installing with sampctl](https://github.com/xbruno1000x/omp-drip/wiki/Installing-with-sampctl): install the Windows x86 component and Pawn includes in an open.mp gamemode.
- [Pawn API](https://github.com/xbruno1000x/omp-drip/wiki/Pawn-API): appearance, fitting-room previews, synchronization and client callbacks.
- [Custom player.img](https://github.com/xbruno1000x/omp-drip/wiki/Custom-player.img): generate a catalog, configure defaults and validate custom clothing assets.
- [Builds and releases](https://github.com/xbruno1000x/omp-drip/wiki/Builds-and-releases): compile, package and publish Windows x86 binaries through GitHub Actions.

## Getting started

Follow the [repository README](https://github.com/xbruno1000x/omp-drip#readme)
to generate a catalog from your GTA files, build the native binaries and
package the client. Players need the ASI and the matching asset package;
installing the server component alone does not install the client.

The supported client is GTA San Andreas 1.0 US with SA-MP 0.3.7-R3,
an ASI loader and Mod Loader. Server and client binaries target Windows x86.

## Examples and downloads

- [Basic Pawn example](https://github.com/xbruno1000x/omp-drip/blob/main/examples/basic.pwn)
- [CJ clothing shop demo — Portuguese](https://github.com/xbruno1000x/omp-drip/blob/main/examples/README.md)
- [CJ clothing shop demo — English](https://github.com/xbruno1000x/omp-drip/blob/main/examples/README.en.md)
- [Published releases](https://github.com/xbruno1000x/omp-drip/releases)

The CJ demo uses native `CreateMenu` categories, a spawn inside Didier Sachs
(interior 14), and a fitting-room camera in front of the player.

## Updating this Wiki

Use GitHub's page editor, or clone the Wiki's separate Git repository:

```sh
git clone https://github.com/xbruno1000x/omp-drip.wiki.git
```

Commit and push documentation changes there. The main repository keeps the
source code, examples and release automation.

Keep the English and Brazilian Portuguese versions in sync when changing a
guide. Preserve code identifiers and commands in both languages, and keep
each page's translation link pointing to its counterpart.
