# Adaptando o omp-drip a um player.img personalizado

**Português (Brasil)** · [English](https://github.com/xbruno1000x/omp-drip/wiki/Custom-player.img) · [Início](https://github.com/xbruno1000x/omp-drip/wiki/Inicio-pt-BR)

O gerador de catálogo combina os registros de `shopping.dat` com os arquivos
que realmente existem em `player.img`. A geração é interrompida quando um
`.txd` ou `.dff` referenciado está ausente, evitando distribuir um pacote
incompleto aos jogadores.

## Personalizações (overrides)

As personalizações usam o nome da textura em `shopping.dat` como chave:

```json
{
  "tshirtwhite": {
    "name": "Camiseta branca",
    "category": "Torso",
    "price": 120,
    "enabled": true
  },
  "cj_only_mesh": { "enabled": false },
  "$defaults": {
    "0": "player_torso",
    "1": "player_face",
    "2": "player_legs",
    "3": "foot"
  }
}
```

`enabled` controla a visibilidade no catálogo para o gamemode. Todos os
registros permanecem no catálogo binário para que IDs salvos anteriormente
continuem sendo decodificados.

Os slots estruturais `0..3` usam, por padrão, as texturas base do CJ original
quando elas estão presentes. Os slots opcionais `4..17` usam zero por padrão,
evitando que o personagem apareça com uma tatuagem ou um acessório de cada categoria.

## Detectando modelos originais do CJ incompatíveis

Quando um `player.img` personalizado substitui o CJ, mas mantém as malhas
originais das roupas, forneça um arquivo original com `--base-player-img`.
Os DFFs que não foram alterados serão desabilitados por padrão.
Uma configuração explícita de `"enabled": true` permite habilitar arquivos
que você já testou com o modelo substituto.

```powershell
node tools/generate-catalog.mjs `
  --player-img "custom/player.img" `
  --base-player-img "original/player.img" `
  --clothes-dat "custom/clothes.dat" `
  --shopping-dat "custom/shopping.dat" `
  --overrides catalog-overrides.json
```

## IDs estáveis

O ID de um item é um hash FNV-1a do slot, da textura e do modelo. Preços e nomes
de exibição podem mudar sem invalidar as roupas salvas. Renomear uma textura
ou um modelo cria um novo ID e exige uma migração no gamemode que usa o componente.

## Implantação segura

1. Gere e revise todos os registros habilitados.
2. Teste torso, cabeça, pernas e calçados antes dos slots opcionais.
3. Teste as prévias repetidamente; combinações de modelos inválidas podem fechar o GTA.
4. Empacote exatamente os arquivos testados.
5. Recompile o componente do servidor após gerar o manifesto.
6. Implante o servidor e o cliente como uma única versão.
