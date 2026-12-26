# GDD: Transportadora Impossível (Impossible Freight)

Documento de design do jogo: regras, conteúdo e sensação. Histórias e aceite ficam no [PRD](PRD.md); visual no [DESIGN](../DESIGN.md); origem dos arquivos em [ASSETS](ASSETS.md).

Status: aprovado em 2026-12-26 (Lucas).

Como ler: o que não tem marca foi decidido pelo Lucas em 2026-12-25. O que tem **(proposta)** foi sugerido por IA e aceito como ponto de partida nessa aprovação; pode mudar com o protótipo.

## 1. Resumo
- **Em uma frase:** quatro sócios atravessam o Egito numa carroça empurrada pelo recuo de um canhão, e cada tiro que faz andar também balança a carga.
- **Gênero, câmera e jogadores:** aventura cooperativa de travessia, em 3D com pixel art e contorno. De 1 a 4 pessoas, sozinho ou online. Câmera oblíqua que acompanha a carroça (proposta).
- **Duração:** 8 rotas, cerca de 1 hora com cenas, paradas e oficina.
- **Clima:** aventura, uma travessia grande com perigo e descoberta.
- **Pilares**, em ordem de desempate (proposta):
  1. O tiro é o motor e o problema. Toda decisão passa por ele.
  2. A carga manda no jeito de atirar. Trocar a carga troca o jogo.
  3. Perder carga vira história para contar, não tela de derrota.

### Parentes próximos e o que muda

| Jogo | Em comum | O que muda aqui |
|---|---|---|
| RV There Yet? | Amigos numa viagem difícil, com humor | O veículo anda a tiro, e cada pessoa tem um posto |
| Unrailed 2 | Grupo que mantém um transporte andando | Quem joga escolhe quando andar; há carga e história |
| Heavy Mental (não lançado) | Canhão e veículo | Sem guerra e sem inimigo: o canhão empurra |

## 2. Ciclo de jogo
- **A cada segundo:** carregar, mirar, avisar, atirar, segurar a carga, frear.
- **A cada viagem:** ler o pedido, dividir os postos, atravessar, entregar.
- **Entre viagens:** cena curta, pagamento, oficina, próxima rota.

## 3. Regras

### Tiro e carroça
1. O recuo empurra a carroça para o lado contrário da mira. É o único motor (proposta).
2. Tiro para trás anda; tiro de lado vira a carroça; tiro para a frente freia (proposta).
3. A força tem três medidas de pólvora. Mais força anda mais e balança mais (proposta).
4. A bala é um saco de areia (proposta). Quebra pedra solta e portão de madeira no caminho, e vira poeira perto de gente e bicho. Nada vivo é atingido.
5. A carroça não vira. Só a carga cai (proposta).
6. Cair num barranco devolve a carroça ao último marco da estrada, com um volume a menos (proposta).

### Postos
As funções são fixas dentro da viagem e podem mudar de uma viagem para outra.

| Posto | O que faz | O que decide (proposta) |
|---|---|---|
| Mirar | Gira o canhão e atira | Direção e hora do tiro |
| Carregar | Põe pólvora e saco | Uma, duas ou três medidas |
| Segurar a carga | Aperta a cinta e se apoia no tranco | Que lado segurar e quando |
| Consertar | Freio e rodas | Quando frear e quando gastar tempo na roda |

Todo posto sempre tem dono. Com menos gente, alguém fica com mais de um e troca só entre os seus, com um botão (proposta). Posto deixado sozinho fica como estava: canhão parado na mira, cinta apertada, freio na posição (proposta).

| Pessoas (proposta) | Divisão sugerida, que o grupo pode mudar antes de sair |
|---|---|
| 4 | Um posto para cada pessoa |
| 3 | Uma pessoa segura e conserta |
| 2 | Uma mira e conserta; a outra carrega e segura |
| 1 | Mira, segura e conserta; um ajudante já carrega desde a primeira viagem |

### Carga
Cada viagem leva uma carga diferente, e cada uma muda como atirar. As oito são proposta.

| Rota | Carga (proposta) | O que acontece | O jeito que funciona |
|---|---|---|---|
| 1 | Caixas de tâmaras | Empilhadas, caem com tranco repetido | Livre: serve para aprender |
| 2 | Vidros de perfume | Quebram com qualquer tranco forte | Duas medidas, sem pressa |
| 3 | Barris de azeite | Rolam para trás a cada tiro e para o lado na curva | Tiro forte e um toque no freio, que traz os barris de volta |
| 4 | Cabras | Assustam-se com o barulho e fogem | Poucos tiros fortes, com pausa para acalmar |
| 5 | Gelo | Derrete com o tempo | Três medidas, sem parar |
| 6 | Piano | Um volume só, pesado, que embala na descida; tranco apaga suas 8 notas | Três medidas e freio para não passar da velocidade |
| 7 | Pipas | Voam quando a carroça corre | Uma medida por vez, sempre devagar |
| 8 | Mudança completa | Vidro, cabra e barril juntos | Tiro forte, freio e pausa; o grupo combina |

- **Tranco:** cada tiro e cada buraco balançam a carga. Passou do limite, começa a cair. O balanço some sozinho em poucos segundos.
- **Volume caído:** fica no chão até a carroça se afastar 60 metros (proposta).
- **Dá para parar e recolher.** Com a carroça parada, qualquer pessoa desce, pega um volume por vez e volta (proposta).
- **O pagamento depende do que chegar inteiro.** O que quebrou ou derreteu não volta.
- **Sem carga nenhuma, a viagem recomeça.** Vale quando não há nada na carroça nem no chão que ainda dê para recolher (proposta). Não há outro castigo.

### Desafios do Egito
Um novo a cada duas ou três rotas, e todos juntos na última.

| Desafio | A partir da rota (proposta) | Como funciona (proposta) |
|---|---|---|
| Areia que engole quem para | 2 | Manchas marcadas, mais escuras. Parar nelas afunda; um tiro forte ou dois médios tiram. Há chão firme a cada 40 metros |
| Tempestade de areia | 4 | Avisa antes, dura 20 segundos, empurra de lado e encurta a vista. Uma fila de lampiões mostra a estrada |
| Armadilhas nas ruínas | 6 | Laje que afunda com o peso e solta coluna rolando ou fecha portão. A laje range e solta poeira antes |

- Volume caído na areia que engole continua por cima, e quem desce a pé não afunda. Assim, sempre dá para recolher (proposta).
- As ruínas com armadilha são inventadas. Monumento real aparece de longe e nunca é danificado (proposta).

### Ajudantes
1. Começa-se com carroça e carga menores. Ao longo da história, compram-se ajudantes, e cada um automatiza uma tarefa.
2. São três: carregar, amarrar e consertar. Não existe ajudante de mira, porque mirar é o jogo (proposta).
3. Num posto sem pessoa, o ajudante faz o trabalho em ritmo simples. Num posto com pessoa, ajuda, e o trabalho sai um quarto mais rápido (proposta).
4. Sozinho, o ajudante que carrega já vem de graça. Se mais gente entra, ele fica (proposta).

### Oficina
- Vende peças da carroça, ajudantes e enfeites.
- Nenhuma compra é obrigatória para terminar a história (proposta).
- Enfeite não muda nada nas regras (proposta).
- Refazer uma rota paga só a diferença para o melhor resultado anterior (proposta).

### Dificuldade
Fácil, médio e difícil, escolhidos antes da viagem. O que muda é proposta.

| Muda | Fácil | Médio | Difícil |
|---|---|---|---|
| Tranco que a carga aguenta | 1,25 vez | 1 vez | 0,85 vez |
| Aviso antes de cada desafio | 4 s | 3 s | 2 s |
| Parado na areia antes de afundar | 6 s | 4 s | 3 s |

O pagamento é igual nas três.

### Número de pessoas
A rota, a carga e o pagamento são os mesmos (proposta). Mais gente significa mais mãos, não mais carga.

### Casos de borda (proposta)
- **Entrar no meio da viagem:** a pessoa espera a próxima parada e assume um posto de quem tem mais de um.
- **Alguém cai da conexão:** os postos passam para quem tem menos. Volume que estava na mão fica no chão.
- **Quem abriu a sala sai:** a viagem termina sem valer. Volta-se à oficina.
- **Dois pegam o mesmo volume:** fica com quem o anfitrião viu primeiro.
- **Partir com alguém no chão:** a pessoa sobe sozinha quando a carroça se afasta 30 metros.
- **Pausa sozinho:** o jogo para. **Pausa online:** só abre o menu de quem pausou.

## 4. Números de balanceamento
Todos são proposta e moram em um arquivo de dados.

| Número | Valor inicial |
|---|---|
| Empurrão do tiro, na carroça pequena | 2,8, 4,8 e 6,6 m/s, para uma, duas e três medidas |
| Tranco do tiro, de 0 a 100 | 14, 30 e 50 |
| Carregar | 2,5, 3,5 e 4,5 s |
| Mirar de novo | 1 s |
| Segurar a carga | tira 45% do tranco; cinta apertada e sem ninguém tira 30% |
| Balanço que some | 12 por segundo |
| Volumes | 6 nas rotas 1 a 3; 8 nas rotas 4 a 6; 10 nas rotas 7 e 8. No piano, são as 8 notas |
| Roda | gasta 1,5% por tiro forte e 5% por buraco; em 100% trava até o conserto de 6 s |

### Rotas
Tempo calculado com o melhor jeito de atirar, sem contar desafios, curvas, paradas e consertos. A última coluna mostra quantos volumes chegam atirando forte e sem parar.

| Rota | Tamanho | Volumes | Em grupo | Sozinho, só com o primeiro ajudante | Chegam atirando forte sem parar |
|---|---|---|---|---|---|
| 1. Alexandria a Cairo | 700 m | 6 | 3:37 | 4:49 | 6 de 6 |
| 2. Cairo ao Faium | 640 m | 6 | 4:01 | 5:25 | 0 de 6 |
| 3. Faium a Baharia | 660 m | 6 | 3:59 | 4:23 | 0 de 6 |
| 4. Baharia a Farafra | 690 m | 8 | 6:53 | 6:54 | 0 de 8 |
| 5. Farafra a Dakhla | 820 m | 8 | 4:38 | 6:06 | 8 de 8 |
| 6. Dakhla a Luxor | 640 m | 8 | 4:37 | 5:53 | 0 de 8 |
| 7. Luxor a Assuã | 760 m | 10 | 6:31 | 8:36 | 0 de 10 |
| 8. Assuã a Abu Simbel | 650 m | 10 | 6:46 | 6:48 | 0 de 10 |

Somando, são 41 minutos em grupo e 49 sozinho. Desafios, paradas, cenas e oficina levam a história para perto de 1 hora em grupo; sozinho deve passar um pouco. No cálculo, sozinho no difícil, o gelo é a pior viagem: chegam 4 de 8. O protótipo confirma.

### Dinheiro
Pagamento por volume inteiro, da rota 1 à 8: 10, 14, 18, 18, 22, 26, 26 e 32 moedas.

| Compra | Preço | O que faz |
|---|---|---|
| Ajudante que amarra | 90 | Mantém a cinta apertada |
| Rodas largas | 100 | Afundam menos na areia |
| Ajudante que carrega | 150 | Põe pólvora e saco; sozinho, já vem de graça |
| Molas | 160 | Menos tranco nos buracos |
| Freio de ferro | 120 | Freia mais rápido |
| Ajudante que conserta | 200 | Cuida das rodas e do freio |
| Laterais altas | 140 | Volume cai menos na curva |
| Enfeites | 30 cada | Só aparência |

Dinheiro ganho nas 8 rotas e quantas das 7 compras de peça e ajudante cabem, sem refazer rota:

| Volumes entregues | Dinheiro | Compras que cabem |
|---|---|---|
| 100% | 1360 | 7 |
| 80% | 1070 | 7 |
| 60% | 846 | 6 |
| 40% | 514 | 4 |

Sozinho, o ajudante que carrega já vem de graça, então sobra mais. Quem entrega mal compra menos, mas termina a história.

## 5. Controles (proposta)

| Ação | Teclado e mouse | Controle |
|---|---|---|
| Mirar, segurar para um lado, andar no chão | Mouse ou WASD | Analógico esquerdo |
| Ação do posto: atirar, pôr pólvora, apertar cinta, consertar | Espaço ou clique | A / Cruz |
| Freio, para quem conserta | Shift, segurar | Gatilho direito, segurar |
| Pegar e largar volume, descer e subir | E | X / Quadrado |
| Trocar entre os próprios postos | Q | Y / Triângulo |
| Carimbo rápido | 1 a 4 | Direcional |
| Pausar | Esc | Start |

Toda tecla pode ser trocada. Não há voz no jogo. O **carimbo rápido** aparece sobre a pessoa e diz "mais forte", "mais fraco", "espera" ou "freia".

## 6. Personagens
Quatro sócios bem diferentes. Só a aparência muda; todos fazem qualquer posto. Cada um tem cor, símbolo e silhueta (proposta):
- **Sócia de óculos de solda:** alta, macacão largo, sempre com graxa no rosto.
- **Sócio de gravata curta:** baixo, pasta debaixo do braço, assina tudo.
- **Sócia de chapéu enorme:** redonda, mapa saindo de todos os bolsos.
- **Sócio de colete salva-vidas:** magro, preparado para o acidente errado.

Duas pessoas não usam o mesmo sócio (proposta).

## 7. História
A transportadora impossível. A turma abre uma empresa que aceita as entregas que ninguém quer e fica conhecida país por país. O primeiro país é o Egito.

| Rota (proposta) | O que acontece |
|---|---|
| 1 | Dona Nadia precisa mandar tâmaras para a irmã. Nenhuma empresa aceitou, e esta não perguntou por quê |
| 2 e 3 | Os perfumes e o azeite chegam, mais ou menos. A notícia corre pelos oásis |
| 4 e 5 | Já pedem a transportadora pelo nome. Alguém encomenda gelo, no deserto, de propósito |
| 6 e 7 | Um piano atravessa as ruínas. Uma concorrente séria tenta fazer igual e desiste |
| 8 | Dona Nadia vai se mudar para Abu Simbel e só confia em uma empresa. A carga é a casa inteira |
| Final | Na porta da casa nova espera uma caixa carimbada em outra língua. É a próxima entrega, em outro país |

Cenas de até 20 segundos, com texto, antes e depois das rotas. Podem ser puladas quando todos concordam (proposta). A graça está na encomenda e nos sócios, nunca no povo, na língua ou na religião de quem recebe (proposta).

## 8. Conteúdo do lançamento
- Egito, com 8 rotas, 8 cargas (proposta) e 3 desafios.
- 4 sócios, 3 ajudantes (proposta), 4 peças (proposta) e 5 enfeites (proposta): bandeirinha, toldo listrado, buzina de latão, pintura e placa.
- História completa, sozinho ou online.

### Depois do lançamento
Outros países, cada um com rotas e desafio próprio. Exemplos do Lucas: ladrões no Brasil, terremotos no Japão.

## 9. Som e música (proposta)
- O canhão soa como rolha gigante, não como arma.
- Cada carga avisa do seu jeito antes de cair: vidro tilinta, cabra bale, piano desafina.
- Carimbo batendo marca acerto, perda e entrega.
- Música original que ganha instrumentos conforme a carroça pega embalo.
- Toda ação importante responde em som e imagem, sem mudar o estado do jogo.

## 10. Progressão
- Rota abre em ordem e fica guardada. Rota feita pode ser refeita.
- Online, a empresa é de quem abriu a sala. Quem visita joga tudo, mas a própria empresa não avança (proposta).
- Guarda (proposta): rotas, melhor entrega por rota e dificuldade, dinheiro, compras e enfeites.

## 11. Acessibilidade (proposta)
- Teclas e botões configuráveis; segurar ou alternar para freio e cinta.
- Reduzir movimento: a tela não treme no tiro, e o clarão do canhão some.
- Tranco e desafio aparecem em forma e som, nunca só em cor.
- Tamanho do texto e legendas para sons importantes.

## 12. Fora do primeiro lançamento
Duas pessoas no mesmo computador, outros idiomas, disputa entre carroças e jogar com desconhecidos. Também ficam fora (proposta): voz, criador de rotas, celular e console.

## 13. Perguntas do protótipo e do playtest
1. Andar a tiro é divertido sem carga nenhuma?
2. A pessoa entende, sem ler, que o tiro empurra para o lado contrário?
3. Os quatro postos têm o que fazer o tempo todo?
4. Sozinho, trocar de posto é ritmo bom ou sufoco?
5. Parar para recolher um volume parece escolha ou castigo?
6. A segunda carga fez o grupo mudar o jeito de atirar?
7. Pedem mais uma viagem?
