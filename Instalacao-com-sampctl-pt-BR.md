# Instalação com sampctl (open.mp)

**Português (Brasil)** · [English](https://github.com/xbruno1000x/omp-drip/wiki/Installing-with-sampctl) · [Início](https://github.com/xbruno1000x/omp-drip/wiki/Inicio-pt-BR)

O pacote suporta servidores open.mp para Windows x86. Use sampctl 1.14.1 ou
mais recente e defina `"preset": "openmp"` no `pawn.json` do seu gamemode.

## Instalar o componente e os includes

Execute na pasta do seu gamemode:

```powershell
sampctl install component://xbruno1000x/omp-drip@main
sampctl ensure
```

A referência `@main` é intencional: a release `v1.0.0` é anterior ao `pawn.json`.
Ela lê os metadados do pacote na branch main e baixa o ZIP de servidor da
release publicada mais recente. Quando uma nova release incluir esse manifesto,
você poderá substituir `@main` por `:vX.Y.Z`, usando a tag real dessa release.

Um projeto que usa o componente pode ter este `pawn.json`:

```json
{
  "preset": "openmp",
  "entry": "gamemodes/main.pwn",
  "output": "gamemodes/main.amx",
  "dependencies": [
    "openmultiplayer/omp-stdlib",
    "component://xbruno1000x/omp-drip@main"
  ]
}
```

O esquema `component://` instala `components/omp-drip.dll`; a pasta `include/`
da dependência disponibiliza `#include <omp-drip>` ao compilador Pawn.
Não adicione essa DLL à lista `plugins` do SA-MP nem a `pawn.legacy_plugins`
do open.mp. Consulte a [documentação de dependências de componentes do sampctl](https://github.com/Southclaws/sampctl/blob/master/docs/dependency-schemes.md).

O recurso usa o campo `plugins` porque esse é o formato de arquivos compactados
do sampctl, inclusive para componentes. Ele seleciona somente o ZIP do
**servidor** Windows x86 e extrai `components/omp-drip.dll`.
O pacote não anuncia binários para Linux ou x64.

## Usar o catálogo gerado

Gere o catálogo com seus próprios arquivos do GTA, conforme o
[README do repositório](https://github.com/xbruno1000x/omp-drip#1-generate-a-catalog-for-your-playerimg).
Copie `build/catalog/generated/omp-drip-catalog.inc` para a pasta `include/`
do projeto do seu gamemode. Inclua esse arquivo explicitamente no script para
evitar que o catálogo de exemplo da dependência seja selecionado por engano.
Para um arquivo-fonte em `gamemodes/main.pwn`:

```pawn
#include <open.mp>
#include <omp-drip>
#include "../include/omp-drip-catalog.inc"
```

Em seguida, compile e execute seu gamemode:

```powershell
sampctl build
sampctl run
```

O sampctl instala a dependência do servidor. Os jogadores ainda precisam do
ASI, do catálogo e do pacote de arquivos do GTA correspondentes. O componente
público usa o manifesto de desenvolvimento não configurado; recompile-o com
o manifesto gerado para exigir os hashes do pacote. Mantenha a implantação
dessa DLL personalizada separada do `sampctl ensure`, pois ele pode reinstalar
o binário da release pública.

## Verificar o pacote a partir do código-fonte

```powershell
sampctl ensure
sampctl build
```

Isso compila `tests/pawn-api.pwn` em `build/pawn-api.amx`, verificando a API
pública com o compilador e os includes do open.mp. É uma verificação de
compilação, não a demonstração jogável do CJ. Os exemplos jogáveis e a
configuração de seus catálogos estão no
[guia da demonstração do CJ](https://github.com/xbruno1000x/omp-drip/blob/main/examples/README.md).
