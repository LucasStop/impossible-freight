# Backlog: Transportadora Impossível

Fonte das issues iniciais. `~/.claude/templates/criar-issues.sh` lê este arquivo e cria uma issue por bloco `## `. Depois de criadas, a issue no GitHub é a fonte e este arquivo vira histórico.

Formato do bloco: `## título`, linhas de metadado (`id:`, `labels:`, `pai:` vira sub-issue, `depende:` vira "bloqueada por") e corpo em Markdown.

Status: Aprovado em 2026-12-26 (Lucas).

## epic: Fundação
id: fundacao
labels: epic

Base do projeto antes do protótipo: esteira, contas externas e projeto vazio.

## epic: MVP
id: mvp
labels: epic
depende: fundacao

Protótipo cinza, três primeiras rotas completas com arte e lançamento das 8 rotas do Egito.

## epic: Depois do lançamento
id: depois
labels: epic
depende: mvp

Versão em inglês e próximos países. Novas histórias entram aqui.

## chore(ci): esteira de CI e lefthook rodando
id: ci
labels: fundacao
pai: fundacao

Rodar cada passo do CI localmente, `lefthook install`, ligar o CI no GitHub e marcar como obrigatório.

Aceite: PR de teste passa no CI; commit com segredo é barrado pelo hook.

## chore(net): cadastro do jogo na Epic
id: epic-cadastro
labels: fundacao
pai: fundacao

O Lucas cria o produto na Epic e guarda as credenciais fora do git. O repositório recebe só os nomes das variáveis.

Aceite: `.env.example` com os nomes; sala criada em teste local.

## chore(suporte): ligar o jogo ao formulário comum
id: formulario
labels: fundacao
pai: fundacao

O formulário é o mesmo dos seis jogos, criado na issue de suporte do Palco Abaixo. Aqui entra só o nome do jogo e o endereço.

Aceite: resposta de teste chega com Transportadora Impossível e a versão.

## chore(build): projeto vazio exportado para os três sistemas
id: esqueleto
labels: prototipo
pai: mvp
depende: ci

Criar `project.godot`, pastas, gdUnit4 e `export_presets.cfg`, copiando do Templo Torto o que a arquitetura lista. Conferir de novo as versões do ADR 0001 antes de instalar.

Aceite: os três arquivos saem do CI e abrem em máquina real.

## feat(net): quatro postos com atraso simulado no mesmo Mac
id: rede-local
labels: prototipo
pai: mvp
depende: us-03, us-04

Quatro instâncias, a 100 ms, com tiro, queda de carga e recolhimento, conforme o ADR 0002.

Aceite: os critérios do ADR 0002 cumpridos em cinco viagens seguidas; resultado registrado nele.

## test(playtest): protótipo cinza com gente jogando
id: playtest
labels: prototipo
pai: mvp
depende: us-05, us-06

Roteiro com as perguntas da seção 13 do GDD: primeiro sem carga, depois com tâmaras e com vidro, sozinho e online.

Aceite: respostas registradas e decisão do Lucas: seguir, mudar ou parar.

## docs(design): prototipar e aprovar as telas
id: telas
labels: fatia-vertical, design
pai: mvp
depende: playtest

Um protótipo por tela de `design/telas.md`, com os tokens do `DESIGN.md`.

Aceite: toda tela do lançamento com protótipo e data de aprovação.

## feat(ui): menu, rotas, sala, postos, HUD, entrega, oficina e pausa
id: interface
labels: fatia-vertical, design
pai: mvp
depende: telas, us-06, us-09, us-10, us-11, us-12

Telas T01 a T07, T10 e T12 no lugar dos textos e atalhos do protótipo. As outras telas ficam nas próprias histórias.

Aceite: cada tela igual ao protótipo aprovado, usável só com teclado ou só com controle; sala criada e acessada por código sem linha de comando.

## docs(assets): teste de arte de um trecho da primeira rota
id: arte
labels: fatia-vertical, design
pai: mvp
depende: playtest

Um sócio, a carroça com carga e 100 metros de deserto na Godot, com o visual de papelão.

Aceite: vídeo curto e capturas em três tamanhos de janela aprovados pelo Lucas, com a carga legível durante o tiro.

## feat(audio): som e música do lançamento
id: audio
labels: lancamento
pai: mvp
depende: us-18

Canhão, rodas, aviso de cada carga, desafios, carimbos e música, com origem em `docs/ASSETS.md`.

Aceite: toda ação importante tem som e equivalente visual.

## US-01: andar com o recuo
id: us-01
labels: feature, prototipo
pai: mvp
depende: esqueleto

Como jogador, quero atirar para empurrar a carroça, para atravessar o deserto do jeito errado.

Aceite: Dado a carroça parada, quando atiro para trás com uma, duas ou três medidas, então ela anda conforme a força; tiro de lado vira; tiro para a frente freia; o tiro nunca atinge gente nem bicho.

## US-02: carga que balança e cai
id: us-02
labels: feature, prototipo
pai: mvp
depende: us-01

Como jogador, quero que cada tiro balance a carga, para pensar antes de atirar.

No protótipo, a carga são caixas cinza com o limite das tâmaras e o do vidro.

Aceite: Dado uma carga na carroça, quando o tranco passa do limite dela, então volumes começam a cair, e o número na carroça e no chão sempre fecha com o que saiu.

## US-03: quatro postos
id: us-03
labels: feature, prototipo
pai: mvp
depende: us-02

Como jogador, quero cuidar de um posto fixo na viagem, para depender dos meus sócios.

Aceite: Dado de 1 a 4 pessoas, quando a viagem começa, então os quatro postos têm dono; quem tem mais de um troca só entre os seus; posto deixado fica como estava.

## US-04: parar e recolher
id: us-04
labels: feature, prototipo
pai: mvp
depende: us-02

Como jogador, quero descer e buscar o que caiu, para salvar o pagamento.

Aceite: Dado um volume no chão a até 60 metros, quando a carroça para e alguém o traz, então ele volta a contar; sem nada na carroça nem no chão para recolher, a viagem recomeça.

## US-05: jogar sozinho sem internet
id: us-05
labels: feature, prototipo
pai: mvp
depende: us-03, us-04

Como jogador, quero viajar sozinho e sem internet, para jogar em qualquer lugar.

No protótipo, a viagem abre direto, sem menu.

Aceite: Dado um computador sem internet, sem addon da Epic e sem credencial, quando começo uma viagem, então tenho um ajudante que carrega e consigo chegar ao fim.

## US-06: jogar com amigos pela internet
id: us-06
labels: feature, prototipo
pai: mvp
depende: rede-local, epic-cadastro

Como jogador, quero entrar na empresa de um amigo com um código, para viajar de casas diferentes.

No protótipo, criar e entrar na sala é por argumento de linha de comando, sem tela. A tela da sala vem na issue `interface`.

Aceite: Dado dois computadores em redes diferentes, quando um cria a sala e o outro digita o código, então a viagem começa sem mexer no roteador; com 100 ms de atraso, todos veem a mesma carga entregue; quando um convidado cai, então os postos dele passam para quem tem menos; quando quem hospeda sai, então todos veem o aviso em até 10 segundos.

## US-07: tâmaras, vidro e barris
id: us-07
labels: feature, fatia-vertical
pai: mvp
depende: us-02

Como jogador, quero levar cargas que se comportam diferente, para mudar meu jeito de atirar.

Aceite: Dado as três primeiras cargas no médio, quando uso em cada uma o jeito do GDD, então tudo chega; atirando forte sem parar, vidro e barris não chegam.

## US-08: areia que engole
id: us-08
labels: feature, fatia-vertical
pai: mvp
depende: us-04

Como jogador, quero reconhecer a areia que engole, para escolher onde parar.

Aceite: Dado uma mancha marcada, quando paro nela além do tempo da dificuldade, então a carroça afunda e sai com um tiro forte ou dois médios; sempre há chão firme a até 40 metros; volume caído nela continua recolhível.

## US-09: pagamento e oficina
id: us-09
labels: feature, fatia-vertical
pai: mvp
depende: us-07

Como jogador, quero receber pelo que chegou inteiro e comprar peças, para melhorar a carroça.

Aceite: Dado uma entrega, quando recebo, então o valor segue os volumes inteiros; refazer rota paga só a diferença; peça comprada vale na viagem seguinte; nenhuma compra é exigida para avançar.

## US-10: ajudantes
id: us-10
labels: feature, fatia-vertical
pai: mvp
depende: us-03, us-09

Como jogador, quero contratar quem automatize tarefas, para cuidar do que importa.

Aceite: Dado um ajudante comprado, quando o posto não tem pessoa, então ele faz só aquela tarefa; quando tem, o trabalho sai um quarto mais rápido; não existe ajudante de mira.

## US-11: três dificuldades
id: us-11
labels: feature, fatia-vertical
pai: mvp
depende: us-08

Como jogador, quero fácil, médio e difícil, para ajustar o desafio.

Aceite: Dado a escolha antes da viagem, quando mudo a dificuldade, então mudam só o tranco que a carga aguenta e os tempos dos desafios; o pagamento é igual.

## US-12: quatro sócios
id: us-12
labels: feature, fatia-vertical
pai: mvp
depende: telas

Como jogador, quero escolher um sócio, para me reconhecer na carroça.

Aceite: Dado qualquer sócio, quando escolho, então só a aparência muda; duas pessoas não usam o mesmo; os quatro se distinguem também em imagem cinza.

## US-13: empresa guardada
id: us-13
labels: feature, fatia-vertical
pai: mvp
depende: us-09

Como jogador, quero que rotas, dinheiro e compras fiquem guardados, para continuar depois.

Aceite: Dado uma entrega concluída, quando o jogo fecha no meio da gravação ou abre um arquivo de versão antiga, então o progresso anterior continua legível; arquivo de versão mais nova não é sobrescrito.

## US-14: opções e acessibilidade
id: us-14
labels: feature, fatia-vertical
pai: mvp
depende: telas

Como jogador, quero ajustar som, controles, texto e movimento, para jogar com conforto.

Aceite: Dado as opções, quando mudo algo e reabro o jogo, então a escolha continua valendo; tudo funciona só com teclado ou só com controle; reduzir movimento tira o tremor e o clarão do tiro.

## US-15: rotas de Alexandria a Baharia
id: us-15
labels: feature, fatia-vertical
pai: mvp
depende: us-07, us-08, arte

Como jogador, quero fazer as três primeiras rotas, para aprender atravessando.

Aceite: Dado cada rota no médio, quando atiro do jeito da carga, então chego em até 8 minutos, sozinho ou em grupo, sem lugar onde a carroça fique presa.

## US-16: cabras, gelo, piano, pipas e mudança
id: us-16
labels: feature, lancamento
pai: mvp
depende: us-07

Como jogador, quero cargas cada vez mais estranhas, para cada viagem ser outra.

Aceite: Dado as cinco cargas, quando uso em cada uma o jeito do GDD, então a carga chega; cabra foge com barulho, gelo derrete com o tempo, piano perde notas, pipa voa com velocidade e a mudança junta três regras.

## US-17: tempestade e armadilhas
id: us-17
labels: feature, lancamento
pai: mvp
depende: us-08

Como jogador, quero enfrentar tempestade e ruína, para a travessia ter perigo.

Aceite: Dado cada desafio, quando ele vem, então é avisado em som e imagem antes, no tempo da dificuldade; nenhum tira a carga toda de uma vez; monumento real nunca é danificado.

## US-18: rotas de Baharia a Abu Simbel
id: us-18
labels: feature, lancamento
pai: mvp
depende: us-15, us-16, us-17

Como jogador, quero completar as outras cinco rotas, para atravessar o Egito.

Aceite: Dado cada rota no médio, quando atiro do jeito da carga, então chego em até 11 minutos, sozinho ou em grupo; tempestade começa na rota 4, armadilha na 6, e a rota 8 tem os três desafios.

## US-19: história do Egito
id: us-19
labels: feature, lancamento
pai: mvp
depende: us-18, telas

Como jogador, quero ver a empresa ficar conhecida, para ter um motivo para aceitar a próxima entrega.

Aceite: Dado cada rota, quando ela começa e termina, então vejo uma cena de até 20 segundos, com texto; a cena pula na hora sozinho e, em grupo, quando todos aceitam; a última abre a promessa do próximo país.

## US-20: enfeites
id: us-20
labels: feature, lancamento
pai: mvp
depende: us-09, interface

Como jogador, quero enfeitar a carroça, para ela ter a cara da minha empresa.

Aceite: Dado um enfeite comprado, quando o coloco, então ele aparece para todos na sala e nenhuma regra muda.

## US-21: falar com a gente
id: us-21
labels: feature, lancamento
pai: mvp
depende: telas, formulario

Como quem joga, comprou ou instalou, quero pedir ajuda, avisar de erro ou mandar ideia, para o jogo melhorar.

Aceite: Dado o menu ou a pausa, quando escolho Fale com a gente, então o formulário abre no navegador com jogo e versão, e nada mais, no endereço; o contato é opcional e pede consentimento; sem navegador, a tela mostra o endereço para copiar.

## US-22: baixar e abrir
id: us-22
labels: feature, lancamento
pai: mvp
depende: us-05, us-06, us-10, us-11, us-12, us-13, us-14, us-19, us-20, us-21, audio, loja

Como jogador de Mac, Windows ou Linux, quero baixar e abrir sem ajuda, para jogar com qualquer amigo.

Aceite: Dado um computador limpo de cada sistema, quando sigo as instruções da página, então o jogo abre e entra na mesma sala que os outros dois.

## US-23: versão em inglês
id: us-23
labels: feature, depois-do-lancamento
pai: depois
depende: us-22

Como jogador de fora do Brasil, quero jogar em inglês, para entender a história.

Aceite: Dado a opção de idioma, quando escolho inglês, então todo o texto aparece em inglês, com o nome e o logo Impossible Freight.

## US-24: próximo país
id: us-24
labels: feature, depois-do-lancamento
pai: depois
depende: us-22

Como jogador, quero levar entregas em outro país, para enfrentar um desafio novo.

Aceite: Dado a atualização instalada, quando abro o jogo, então há rotas e um desafio próprios do país, e a empresa guardada continua igual.

## docs(loja): página, capa e imagens da loja
id: loja
labels: lancamento, design
pai: mvp
depende: us-18, us-20, arte

Capa com o logo sobre arte do jogo, imagem do tiro empurrando a carroça, texto da página, instruções para abrir, aviso de privacidade e declaração de uso de IA.

Aceite: página completa em rascunho, sem nada que lembre guerra, aprovada pelo Lucas antes de publicar.

Mídia e divulgação (GIFs, banner, trailer, miniatura, devlog e conferência) seguem `docs/PUBLISH.md` da pasta `draft-take` do estúdio, fora deste repositório.
