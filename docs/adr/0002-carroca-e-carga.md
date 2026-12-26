# ADR 0002: Carroça e carga

- Status: aceita, aprovada em 2026-12-26 (Lucas)
- Data: 2026-12-26

## Contexto
Até quatro pessoas mexem na mesma carroça, e cada tiro muda a posição dela e de até 10 volumes. O pagamento depende de quantos chegam inteiros, então todos precisam ver a mesma conta. A física da engine não garante resultado igual em computadores diferentes. Cada carga pede um jeito de atirar, e isso precisa ser testado sem abrir o jogo.

## Decisão
1. A carroça é conta de `core/`, em passo fixo, sobre o chão exportado da rota.
2. A carga em cima dela é uma lista de volumes com um valor de tranco, não corpos soltos. O balanço que se vê é só visual.
3. Quando cai, o volume vira objeto no chão, em um ponto calculado por `core/`.
4. Todo volume tem número e um lugar por vez: carroça, chão, mão ou perdido.
5. Quem hospeda decide tiro, carroça, carga e desafios. O convidado envia pedido.
6. Quem mira vê a própria mira e o clarão sem esperar a rede. O empurrão chega com a confirmação.

## Alternativas consideradas
- **Carga com física da engine:** queda mais bonita e imprevisível, mas pesada na rede e difícil de testar.
- **Cada um calcula a carroça:** esconde o atraso, mas dois computadores podem discordar do que caiu.

## Como confirmar
Protótipo cinza com quatro instâncias, a 100 ms, em cinco viagens seguidas com queda e recolhimento. Aprovado quando nenhum volume some ou se duplica, a entrega final é igual em todos, a carroça não salta mais de 0,5 m e o empurrão aparece até 250 ms depois do clique do convidado. Se só o tempo do empurrão falhar, quem mira passa a ver uma previsão do empurrão, corrigida por quem hospeda; carga e pagamento continuam com quem hospeda. A troca pede aprovação do Lucas.

## Consequências
- **Positivas:** viagem inteira testável sem cena; pouca coisa trafega; entrar no meio e testar usam o mesmo estado.
- **Negativas:** a queda precisa de animação caprichada para parecer solta; a carroça nunca capota de verdade.
