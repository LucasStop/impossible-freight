# Transportadora Impossível: DESIGN.md

Fonte única da identidade visual e dos padrões de interface. Regras do jogo ficam no [GDD](docs/GDD.md).

Status do design system: aprovado em 2026-12-26 (Lucas).

## 1. Brand
- Produto: jogo cooperativo em que o recuo de um canhão empurra uma carroça cheia de carga.
- Público: de 1 a 4 pessoas, no computador, em viagens curtas; quem gosta de plano que dá errado.
- Personalidade: ousado, confiante, desastrado.
- Conceito visual: etiqueta de frete muito carimbada. Um carimbo oficial e, por cima, a palavra que ninguém quis ouvir.
- Visual do jogo: mundo de papelão e etiquetas, com carimbos nos acertos e erros.
- Anti-referências: guerra e tanque, caminhão moderno, tema militar, canhão apontado para gente.
- Logo, ícone, cores, fontes e regras de uso: [design/brand/README.md](design/brand/README.md)

## 2. Princípios
1. Ler a carga vem antes de enfeitar.
2. A silhueta identifica; a cor confirma.
3. Perigo aparece sempre em som e imagem.
4. O jogo é pixelado; o texto é nítido.

## 3. Imagem do jogo (proposta)

| Item | Regra |
|---|---|
| Altura interna | 360 linhas, ampliadas por número inteiro com `nearest` |
| Janela fora de 16:9 | O fator continua inteiro e a câmera mostra mais cenário; nunca estica |
| Câmera | Ortográfica, oblíqua, acompanha a carroça e mostra mais estrada à frente. Não gira |
| Contorno | 1 pixel externo na cor `outline` |
| Luz | Sol de deserto, da manhã ao fim da tarde conforme a rota, em 4 níveis, sombra de borda dura |
| Formas | Papelão dobrado, fita, etiqueta; duna em camadas recortadas |
| Resposta | Acerto, perda e entrega batem um carimbo na tela, sem cobrir a carga |

Diferença para os outros jogos do estúdio: papelão e etiqueta em tudo, areia e azul de carimbo, um só veículo sempre no centro.

## 4. Tokens da interface (proposta)
Valores no tema da Godot. Nenhum componente usa valor literal. Tema único, claro.

### 4.1 Cor

| Token | Valor | Uso | Contraste |
|---|---|---|---|
| `background` | `#FAF1DF` | Fundo de tela |  |
| `surface` | `#FFFBF2` | Painel e HUD |  |
| `foreground` | `#1D3F72` | Texto | 9,3 |
| `muted` | `#4A5C7A` | Texto secundário | 6,0 |
| `outline` | `#1D3F72` | Bordas e contorno do jogo | 9,3 |
| `primary` | `#1D3F72` | Ação principal, com texto branco | 10,4 |
| `highlight` | `#E9C77B` | Seleção e destaque, com texto `foreground` | 6,4 |
| `danger` | `#B02A21` | Erro e perigo, com texto branco | 6,5 |
| `warning` | `#7A4A00` | Atenção | 6,6 |
| `focus-ring` | `#8A2A7A` | Foco de teclado e controle | 6,9 |

Contraste medido contra `background`, ou contra o texto indicado.

HUD sobre o jogo usa painel opaco, nunca texto solto.

### 4.2 Tipografia
Títulos em Saira Stencil One, texto e interface em Nunito. As duas têm licença OFL e acentos do português.

| Estilo | Tamanho / linha em 1080p | Fonte | Uso |
|---|---|---|---|
| `display` | 72 / 80 | Saira Stencil One | Entregue |
| `h1` | 48 / 56 | Saira Stencil One | Título de tela |
| `h2` | 32 / 40 | Saira Stencil One | Seção |
| `body` | 24 / 32 | Nunito 600 | Texto e botões |
| `caption` | 20 / 28 | Nunito 600 | Dicas e legendas |
| `code` | 40 / 48 | Nunito 700 | Código da sala |

O texto acompanha a altura da janela. A opção de tamanho vai de 100% a 150%.

### 4.3 Espaço, forma e movimento
- Escala em 1080p: 8, 16, 24, 32, 48, 64. Margem de segurança: 48.
- Raio de 8 em botão e 16 em painel. Borda de 3. Elevação é faixa sólida de 4, sem desfoque.
- Resposta de botão em 100 ms, painel em 200 ms, resultado em 400 ms.
- Com "reduzir movimento", a câmera não treme e o painel aparece sem deslizar.

### 4.4 Ícones
PNG de 16 × 16 ampliado por número inteiro, com contorno. O ícone de botão muda conforme teclado ou controle.

## 5. Componentes
Estados obrigatórios: padrão, foco, pressionado e desabilitado; carregando e erro quando houver rede.

| Componente | Variantes | Telas |
|---|---|---|
| Botão | primário, secundário, perigo | todas |
| Cartão de sócio | livre, ocupado, escolhido | T04 |
| Cartão de posto | livre, de uma pessoa, do ajudante | T04 |
| Etiqueta de rota | bloqueada, aberta, entregue, com melhor resultado | T02 |
| Seletor de dificuldade | fácil, médio, difícil | T02 |
| Campo de código | vazio, preenchido, erro | T03 |
| Medida de pólvora | vazia, uma, duas, três | T05 |
| Medidor de tranco | calmo, perto do limite, caindo | T05 |
| Lista de volumes | na carroça, no chão, perdido | T05, T06 |
| Aviso de desafio | areia, tempestade, armadilha | T05 |
| Carimbo rápido | mais forte, mais fraco, espera, freia | T05 |
| Cartão da oficina | disponível, sem dinheiro, comprado, em uso | T07 |
| Quadro de cena | texto, avançar, pular | T08 |
| Linha de tecla | normal, ouvindo, conflito | T08 |
| Diálogo e aviso | confirmação, informação, erro | todas |

## 6. Padrões
- Tudo funciona só com teclado ou só com controle. O foco começa na ação principal.
- Um botão primário por tela.
- Espera de rede mostra texto depois de 300 ms, sempre com opção de cancelar.
- Só sair no meio da viagem e recomeçar pedem confirmação.

## 7. Acessibilidade
- Contraste mínimo de 4,5:1 em texto e 3:1 em ícone.
- Teclas configuráveis, texto ajustável, legendas, reduzir movimento.
- Tranco, desafio e estado da carga aparecem em forma, som ou número, nunca só em cor.
- Conferência manual com teclado, controle, imagem em cinza e som desligado.

## 8. Texto
- Português do Brasil, "você", frases curtas. Botão começa com verbo: "Criar sala".
- Erro diz o que houve e o que fazer: "Sala não encontrada. Confira o código com quem criou."
- Texto mora em `ui/texts.csv`, nunca na cena. O inglês entra depois, na mesma tabela.

## 9. Regras
Nenhuma tela é prototipada antes da B00 aprovada, nem implementada sem protótipo aprovado ([design/telas.md](design/telas.md)). Mudança em token ou componente atualiza este arquivo no mesmo PR.

## Histórico
- 2026-12-25: marca escolhida pelo Lucas; primeira versão deste documento.
