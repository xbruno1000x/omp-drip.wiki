# Wiki do omp-drip

**Português (Brasil)** · [English](https://github.com/xbruno1000x/omp-drip/wiki/Home-English) · [Idiomas](https://github.com/xbruno1000x/omp-drip/wiki)

O `omp-drip` sincroniza roupas no estilo do CJ por parte do corpo, usando um
componente de servidor open.mp e um plugin cliente para SA-MP.

## Guias

- [Instalação com sampctl](https://github.com/xbruno1000x/omp-drip/wiki/Instalacao-com-sampctl-pt-BR): instale o componente Windows x86 e os includes Pawn em um gamemode open.mp.
- [API Pawn](https://github.com/xbruno1000x/omp-drip/wiki/API-Pawn-pt-BR): aparência, prévias no provador, sincronização e callbacks do cliente.
- [player.img personalizado](https://github.com/xbruno1000x/omp-drip/wiki/Player-img-personalizado-pt-BR): gere um catálogo, configure os itens padrão e valide arquivos de roupas personalizados.
- [Builds e releases](https://github.com/xbruno1000x/omp-drip/wiki/Builds-e-releases-pt-BR): compile, empacote e publique os binários Windows x86 pelo GitHub Actions.

## Primeiros passos

Siga o [README do repositório](https://github.com/xbruno1000x/omp-drip#readme)
para gerar um catálogo com seus arquivos do GTA, compilar os binários nativos
e empacotar o cliente. Os jogadores precisam do ASI e do pacote de arquivos
correspondente; instalar o componente no servidor não instala o cliente.

O cliente compatível é o GTA San Andreas 1.0 US com SA-MP 0.3.7-R3,
um carregador ASI e o Mod Loader. Os binários do servidor e do cliente são
para Windows x86.

## Exemplos e downloads

- [Exemplo básico em Pawn](https://github.com/xbruno1000x/omp-drip/blob/main/examples/basic.pwn)
- [Demonstração da loja de roupas do CJ — português](https://github.com/xbruno1000x/omp-drip/blob/main/examples/README.md)
- [Demonstração da loja de roupas do CJ — inglês](https://github.com/xbruno1000x/omp-drip/blob/main/examples/README.en.md)
- [Releases publicadas](https://github.com/xbruno1000x/omp-drip/releases)

A demonstração do CJ usa categorias no `CreateMenu` nativo, spawn dentro da
Didier Sachs (interior 14) e uma câmera na frente do jogador durante a prova
das roupas.

## Como atualizar esta Wiki

Use o editor de páginas do GitHub ou clone o repositório Git separado da Wiki:

```sh
git clone https://github.com/xbruno1000x/omp-drip.wiki.git
```

Faça commit e push das alterações da documentação nesse repositório.
O repositório principal mantém o código-fonte, os exemplos e a automação de releases.

Ao alterar um guia, mantenha as versões em inglês e português brasileiro
sincronizadas. Preserve os identificadores de código e os comandos nos dois
idiomas, além do link de cada página para sua tradução correspondente.
