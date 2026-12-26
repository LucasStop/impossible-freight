# Guia de marca: Transportadora Impossível

Status: aprovada em 2026-12-25 (Lucas).

Em português: **Transportadora Impossível**. Em inglês: **Impossible Freight**. Estúdio: **Draft Take**.

## Conceito
- **Produto:** jogo cooperativo em que o recuo de um canhão empurra uma carroça cheia de carga.
- **Público:** de 1 a 4 pessoas, no computador, em viagens curtas; quem gosta de plano que dá errado.
- **Personalidade:** ousado, confiante, desastrado.
- **Ideia central:** etiqueta de frete muito carimbada. Um carimbo oficial e, por cima, a palavra que ninguém quis ouvir.
- **Visual do jogo:** mundo de papelão e etiquetas, com carimbos nos acertos e erros.
- **Evitar:** guerra e tanque, caminhão moderno, tema militar, canhão apontado para gente.

## Logo

| Arquivo | Uso |
|---|---|
| `logo-pt.svg`, `logo-pt.png` | Versão completa em português |
| `logo-en.svg`, `logo-en.png` | Versão completa em inglês, com o mesmo desenho |
| `logo-pt-uma-cor.svg`, `logo-en-uma-cor.svg` (e PNG) | Uma cor só: impressão, carimbo, marca d'água |
| `icone.svg`, `icone.png`, `icone-32.png` | Versão reduzida: carroça com canhão dentro do carimbo. Aplicativo, avatar, janela |

- **Regra própria:** O carimbo vermelho fica torto e por cima. Em inglês o arco diz THIS SIDE UP e FREIGHT vai embaixo, para a leitura ser Impossible Freight.
- **Área livre:** 5% da largura do logo em todos os lados.
- **Tamanho mínimo:** logo completo com 240 px de largura; abaixo disso, usar o ícone.
- **Fundos:** creme, areia clara, branco ou papelão claro. Não usar sobre azul, vermelho ou papelão da marca. Sobre cena do jogo ou fundo escuro, pôr uma chapa clara atrás.
- **Dentro do jogo:** usar o PNG. A Godot pode não desenhar os filtros e recortes do SVG.
- **Origem:** gerado por `draft-take/ferramentas/`, fora deste repositório. O SVG daqui é o mestre.

## Cores

| Nome | Cor | Função |
|---|---|---|
| papelão | `#C89B6A` | fundo e caixas |
| azul | `#1D3F72` | carimbo redondo e texto |
| vermelho | `#C7352B` | carimbo por cima, avisos |
| areia | `#E9C77B` | fundo e deserto |
| creme | `#FAF1DF` | etiqueta e fundo de texto |

Contraste medido. Texto pequeno pede pelo menos 4,5; texto grande e ícone, 3.

| Texto | Fundo | Contraste | Uso |
|---|---|---|---|
| azul | creme | 9,3 | qualquer texto |
| azul | areia | 6,4 | qualquer texto |
| vermelho | creme | 4,7 | qualquer texto |
| vermelho | papelão | 2,1 | proibido para texto |

## Fontes
- **Título e logo:** Saira Stencil One, em `fonte/SairaStencilOne-Regular.ttf`, licença OFL em `fonte/OFL.txt`. Tem os acentos do português. Só em títulos curtos.
- **Texto e interface:** Nunito (proposta), licença OFL, a mesma do Templo Torto. Entra em `assets/fonts/` quando a interface começar.

## Tom de voz
Frases curtas, em português do Brasil, com "você". Humor na situação, nunca contra quem joga. Erro diz o que houve e o próximo passo.

| Momento | Exemplo |
|---|---|
| Entrega | Entregue. Não abra perto do rosto. |
| Carga perdida | Três barris a menos. O cliente contou. |
| Nova viagem | Ninguém quis esta entrega. Aceitamos. |

## Usos proibidos
- Esticar, girar, trocar cores ou refazer o nome com outra fonte.
- Acrescentar brilho, degradê ou sombra que não esteja no desenho.
- Usar a versão completa em tamanho de ícone.
- Misturar o nome em português com o desenho em inglês, ou o contrário.

## Loja
Capas e imagens da Steam e do itch.io dependem de cenas do jogo e ficam para uma issue própria. O logo vai sobre arte do jogo, sem frase de propaganda. A capa pequena usa logo grande e, no máximo, um personagem.

## Uso de IA
Logo e ícone foram desenhados por IA (Claude, em SVG) e escolhidos por Lucas Stopinski. Isso entra em `docs/ASSETS.md` e na declaração da Steam.
