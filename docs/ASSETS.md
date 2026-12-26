# Assets: Transportadora Impossível

Lista de produção e registro de origem. Arquivo sem linha aqui não entra no jogo. A coluna IA alimenta a declaração exigida por itch.io e Steam.

Regra: só entra em repositório público o que permite redistribuição do arquivo.

## Onde cada coisa é feita

| Tipo | Ferramenta | Original | No jogo |
|---|---|---|---|
| Sócios, carroça, cargas e cenários | Blockbench | `art/models/*.bbmodel` | `assets/models/*.glb` |
| Paleta e peças da interface | Pixelorama | `art/ui/*.pxo` | `assets/ui/*.png` |
| Montagem das rotas | Editor da Godot | `game/rotas/*.tscn` | o mesmo arquivo |
| Efeitos sonoros | A decidir na issue de áudio; o Templo Torto usa Earshot | `art/audio/` | `assets/audio/sfx/` |
| Música | A decidir na issue de áudio; o Templo Torto usa ACE-Step | pedido em texto, anotado aqui | `assets/audio/music/` |
| Logo e ícone | SVG gerado por script | `design/brand/` | `assets/ui/` |

## Lista de produção
Status: aprovado em 2026-12-26 (Lucas).

| ID | Nome | Tipo | Marco | Estado |
|---|---|---|---|---|
| A01 | Quatro sócios | personagem | fatia | a fazer |
| A02 | Carroça em três tamanhos, com canhão | objeto | fatia | a fazer |
| A03 | Tâmaras, vidro e barris | objeto | fatia | a fazer |
| A04 | Rotas 1 a 3: cidade, estrada e oásis | cenário | fatia | a fazer |
| A05 | Três ajudantes | personagem | fatia | a fazer |
| A06 | Quatro peças da oficina | objeto | fatia | a fazer |
| A07 | Cabras, gelo, piano, pipas e mudança | objeto e bicho | lançamento | a fazer |
| A08 | Rotas 4 a 8: dunas, ruínas e rio | cenário | lançamento | a fazer |
| A09 | Tempestade e armadilhas | efeito e objeto | lançamento | a fazer |
| A10 | Cinco enfeites | objeto | lançamento | a fazer |
| A11 | Dona Nadia e quem recebe | personagem | lançamento | a fazer |
| A12 | Cenas da história | ilustração | lançamento | a fazer |

## Origem e licença

| Arquivo | Autor / fonte | Licença | IA | Alterações |
|---|---|---|---|---|
| `design/brand/logo-*`, `design/brand/icone*` | Claude (IA), escolha de Lucas Stopinski | reservada, ver `LICENSE-ASSETS.md` | sim | nenhuma |
| `design/brand/fonte/SairaStencilOne-Regular.ttf` | Saira Stencil One, Google Fonts | SIL OFL 1.1 | não | nenhuma |
