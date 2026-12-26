# PRD: Transportadora Impossível (Impossible Freight)

Jogo de travessia para 1 a 4 pessoas, sozinho ou online, em que o recuo de um canhão empurra uma carroça cheia de carga. Regras completas no [GDD](GDD.md).

Status: aprovado em 2026-12-26 (Lucas).

## Problem Statement
Quem procura um jogo para rir com até três amigos encontra muitos em que todos fazem a mesma coisa ao mesmo tempo. Falta aquele em que cada pessoa tem um trabalho, o plano parece bom e dá errado por causa de todos. E a maioria perde a graça quando se joga sozinho.

## Solution
Uma carroça que só anda com o recuo de um canhão. Atirar faz andar e balança a carga, e cada carga pede um jeito diferente de atirar. Quatro postos dividem o trabalho; com menos gente, ajudantes cobrem parte dele. São 8 rotas pelo Egito e a história de uma empresa que aceita as entregas que ninguém quer.

## User Stories
Cada história tem critério de aceite, que vira teste ([TESTING.md](TESTING.md), Rastreabilidade). História com tela aparece em [../design/telas.md](../design/telas.md).

Marcos: "P" é o protótipo cinza; "V", as três primeiras rotas completas, com arte; "L", o lançamento; "D", depois dele. Os critérios com números são proposta, como no GDD.

| ID | Marco | História | Critério de aceite (dado / quando / então) |
|---|---|---|---|
| US-01 | P | Como jogador, quero atirar para empurrar a carroça, para atravessar o deserto do jeito errado | Dado a carroça parada, quando atiro para trás com uma, duas ou três medidas, então ela anda conforme a força; tiro de lado vira; tiro para a frente freia; o tiro nunca atinge gente nem bicho |
| US-02 | P | Como jogador, quero que cada tiro balance a carga, para pensar antes de atirar | Dado uma carga na carroça, quando o tranco passa do limite dela, então volumes começam a cair, e o número na carroça e no chão sempre fecha com o que saiu |
| US-03 | P | Como jogador, quero cuidar de um posto fixo na viagem, para depender dos meus sócios | Dado de 1 a 4 pessoas, quando a viagem começa, então os quatro postos têm dono; quem tem mais de um troca só entre os seus; posto deixado fica como estava |
| US-04 | P | Como jogador, quero descer e buscar o que caiu, para salvar o pagamento | Dado um volume no chão a até 60 metros, quando a carroça para e alguém o traz, então ele volta a contar; sem nada na carroça nem no chão para recolher, a viagem recomeça |
| US-05 | P | Como jogador, quero viajar sozinho e sem internet, para jogar em qualquer lugar | Dado um computador sem internet, sem addon da Epic e sem credencial, quando começo uma viagem, então tenho um ajudante que carrega e consigo chegar ao fim |
| US-06 | P | Como jogador, quero entrar na empresa de um amigo com um código, para viajar de casas diferentes | Dado dois computadores em redes diferentes, quando um cria a sala e o outro digita o código, então a viagem começa sem mexer no roteador; com 100 ms de atraso, todos veem a mesma carga entregue; quando um convidado cai, então os postos dele passam para quem tem menos; quando quem hospeda sai, então todos veem o aviso em até 10 segundos |
| US-07 | V | Como jogador, quero levar cargas que se comportam diferente, para mudar meu jeito de atirar | Dado as três primeiras cargas no médio, quando uso em cada uma o jeito do GDD, então tudo chega; atirando forte sem parar, vidro e barris não chegam |
| US-08 | V | Como jogador, quero reconhecer a areia que engole, para escolher onde parar | Dado uma mancha marcada, quando paro nela além do tempo da dificuldade, então a carroça afunda e sai com um tiro forte ou dois médios; sempre há chão firme a até 40 metros; volume caído nela continua recolhível |
| US-09 | V | Como jogador, quero receber pelo que chegou inteiro e comprar peças, para melhorar a carroça | Dado uma entrega, quando recebo, então o valor segue os volumes inteiros; refazer rota paga só a diferença; peça comprada vale na viagem seguinte; nenhuma compra é exigida para avançar |
| US-10 | V | Como jogador, quero contratar quem automatize tarefas, para cuidar do que importa | Dado um ajudante comprado, quando o posto não tem pessoa, então ele faz só aquela tarefa; quando tem, o trabalho sai um quarto mais rápido; não existe ajudante de mira |
| US-11 | V | Como jogador, quero fácil, médio e difícil, para ajustar o desafio | Dado a escolha antes da viagem, quando mudo a dificuldade, então mudam só o tranco que a carga aguenta e os tempos dos desafios; o pagamento é igual |
| US-12 | V | Como jogador, quero escolher um sócio, para me reconhecer na carroça | Dado qualquer sócio, quando escolho, então só a aparência muda; duas pessoas não usam o mesmo; os quatro se distinguem também em imagem cinza |
| US-13 | V | Como jogador, quero que rotas, dinheiro e compras fiquem guardados, para continuar depois | Dado uma entrega concluída, quando o jogo fecha no meio da gravação ou abre um arquivo de versão antiga, então o progresso anterior continua legível; arquivo de versão mais nova não é sobrescrito |
| US-14 | V | Como jogador, quero ajustar som, controles, texto e movimento, para jogar com conforto | Dado as opções, quando mudo algo e reabro o jogo, então a escolha continua valendo; tudo funciona só com teclado ou só com controle; reduzir movimento tira o tremor e o clarão do tiro |
| US-15 | V | Como jogador, quero fazer as três primeiras rotas, para aprender atravessando | Dado cada rota no médio, quando atiro do jeito da carga, então chego em até 8 minutos, sozinho ou em grupo, sem lugar onde a carroça fique presa |
| US-16 | L | Como jogador, quero cargas cada vez mais estranhas, para cada viagem ser outra | Dado as cinco cargas, quando uso em cada uma o jeito do GDD, então a carga chega; cabra foge com barulho, gelo derrete com o tempo, piano perde notas, pipa voa com velocidade e a mudança junta três regras |
| US-17 | L | Como jogador, quero enfrentar tempestade e ruína, para a travessia ter perigo | Dado cada desafio, quando ele vem, então é avisado em som e imagem antes, no tempo da dificuldade; nenhum tira a carga toda de uma vez; monumento real nunca é danificado |
| US-18 | L | Como jogador, quero completar as outras cinco rotas, para atravessar o Egito | Dado cada rota no médio, quando atiro do jeito da carga, então chego em até 11 minutos, sozinho ou em grupo; tempestade começa na rota 4, armadilha na 6, e a rota 8 tem os três desafios |
| US-19 | L | Como jogador, quero ver a empresa ficar conhecida, para ter um motivo para aceitar a próxima entrega | Dado cada rota, quando ela começa e termina, então vejo uma cena de até 20 segundos, com texto; a cena pula na hora sozinho e, em grupo, quando todos aceitam; a última abre a promessa do próximo país |
| US-20 | L | Como jogador, quero enfeitar a carroça, para ela ter a cara da minha empresa | Dado um enfeite comprado, quando o coloco, então ele aparece para todos na sala e nenhuma regra muda |
| US-21 | L | Como quem joga, comprou ou instalou, quero pedir ajuda, avisar de erro ou mandar ideia, para o jogo melhorar | Dado o menu ou a pausa, quando escolho Fale com a gente, então o formulário abre no navegador com jogo e versão, e nada mais, no endereço; o contato é opcional e pede consentimento; sem navegador, a tela mostra o endereço para copiar |
| US-22 | L | Como jogador de Mac, Windows ou Linux, quero baixar e abrir sem ajuda, para jogar com qualquer amigo | Dado um computador limpo de cada sistema, quando sigo as instruções da página, então o jogo abre e entra na mesma sala que os outros dois |
| US-23 | D | Como jogador de fora do Brasil, quero jogar em inglês, para entender a história | Dado a opção de idioma, quando escolho inglês, então todo o texto aparece em inglês, com o nome e o logo Impossible Freight |
| US-24 | D | Como jogador, quero levar entregas em outro país, para enfrentar um desafio novo | Dado a atualização instalada, quando abro o jogo, então há rotas e um desafio próprios do país, e a empresa guardada continua igual |

## Implementation Decisions
- Godot 4.7.2 com GDScript tipado, com partes copiadas do Templo Torto: [ADR 0001](adr/0001-stack.md).
- Carroça e carga são conta própria, em passo fixo, decidida por quem hospeda: [ADR 0002](adr/0002-carroca-e-carga.md).
- O online é provado no protótipo, antes da primeira rota com arte.
- Sem servidor, banco de dados nem cadastro.
- Suporte pelo mesmo formulário dos seis jogos ([ARCHITECTURE](ARCHITECTURE.md)).

## Design Decisions
- Marca, cores e interface: [../DESIGN.md](../DESIGN.md) e [guia de marca](../design/brand/README.md).
- 3D com pixel art e contorno, câmera ortográfica, com o `pixel_view.gd` do Templo Torto.
- Lançamento só em português. Todo texto já nasce em arquivo de tradução.

## Testing Decisions
- Estratégia por parte: [TESTING.md](TESTING.md).
- Os dois testes mais importantes: cada carga pede mesmo um jeito diferente de atirar; e nenhum volume some nem se duplica.
- Se andar a tiro diverte, só gente jogando diz.

## Out of Scope
- Do lançamento: duas pessoas no mesmo computador, outros idiomas, disputa entre carroças e jogar com desconhecidos.
- Proposta: voz, criador de rotas, celular e console.

## Medidas de sucesso (proposta)
- **Protótipo:** o agente testa no Mac e no Nitro, sozinho e com as duas máquinas na mesma sala, e tudo funciona. Quando o Lucas joga, o sinal bom é: ele muda o jeito de atirar entre tâmaras e vidro e quer outra viagem. Se não, a regra do tiro muda antes da arte. O teste com três pessoas foi adiado em 2026-12-26; o teste do Lucas não trava. A diversão que ninguém testou é um risco aceito.
- **Lançamento:** três pessoas de fora terminam três rotas online, uma em cada sistema, sem ajuda.

## Further Notes
- **Canhão sem guerra.** Não há inimigo, bala de ferro nem tiro em gente. Isso vale para arte, som, texto e página da loja.
- **Lugar real.** As rotas usam nomes de lugares do Egito, em versão exagerada. Nada de caricatura de povo, língua ou religião, e nenhum monumento real é danificado.
- **Plano longo:** outros países, cada um com rotas e desafio próprios. O formato de rota precisa aceitar os próximos sem mudar o código.
- **Preço:** grátis por enquanto, decisão do Lucas de 2026-12-25.

### Decisões da revisão
Valem desde a aprovação de 2026-12-26:
1. Com menos de quatro pessoas, alguém fica com mais de um posto e troca por botão; quem joga sozinho já começa com um ajudante que carrega.
2. As oito cargas são tâmaras, vidro, barris, cabras, gelo, piano, pipas e a mudança completa, nessa ordem.
3. A bala é um saco de areia, que quebra pedra e portão e nunca atinge gente ou bicho.
4. As rotas usam nomes reais do Egito, de Alexandria a Abu Simbel, sem danificar monumento real.
5. A história começa e termina com a mesma cliente, dona Nadia, e acaba com uma caixa vinda de outro país, sem dizer qual.
6. O jogo é grátis por enquanto, como os outros cinco.
