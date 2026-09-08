# Cena Jogável

### Esboço do HUD / Cena de Combate
<img width="500" height="300" alt="Image" src="https://github.com/user-attachments/assets/83b0dc39-7cdf-4a89-a0c1-ce3164c4a128" />

## Local
O confronto acontece no **telhado do Palácio Imperial**, na Cidade Imperial — um cenário estreito e inclinado, à noite, iluminado por tochas e, no clímax, pelos fogos de artifício do Ano Novo Chinês.

## Descrição da Cena
O jogador controla Mulan em um combate direto contra Shan Yu no topo do telhado. A luta é dividida em fases de leitura de padrões de ataque do chefe, exigindo desvios e paradas (parry) no tempo certo, intercaladas com janelas de contra-ataque.

## Mecânicas

### Movimentação
- Deslocamento pelo telhado com **W, A, S, D**
- **Sem pulo** — o jogador não pode saltar, apenas se esquivar lateralmente/para trás, reforçando a tensão do espaço apertado do telhado

### Combate
- Dodge (esquiva): tecla dedicada, com um breve *i-frame* (janela de invencibilidade) durante a animação
- Parry: tecla dedicada, precisa ser pressionada em uma janela curta de tempo pouco antes do golpe de Shan Yu acertar Mulan; um parry bem-sucedido interrompe o combo do inimigo e abre uma janela de contra-ataque
- **Ataques básicos**: golpes com a espada de Mulan

### Itens
- Itens consumíveis (ex.: um frasco de cura) que podem ser usados durante a luta, em quantidade limitada

### Quick Time Event (QTE)
- Em momentos-chave do combate (ex.: quando Shan Yu tenta um golpe finalizador ou agarra Mulan), surge um QTE na tela — o jogador precisa pressionar a tecla indicada a tempo para escapar do golpe ou executar uma ação de contexto

### Interações com o cenário
- Pontos específicos do telhado (ex.: o momento em que Mulan se aproxima de Mushu, ou quando alcança o foguete de fogos de artifício) funcionam como **gatilhos de interação**: ao entrar na área e pressionar a tecla de interação, dispara-se uma cutscene

### (Opcional) Arco e Flecha
- Caso haja tempo de implementação, Mulan poderá usar o arco de Li Shang (presente na cena original do filme) para atirar em pontos específicos à distância, adicionando uma mecânica de mira e física de projétil

## HUD
- Barra/ícones de vidas (ver [[Mecânica de Vidas]])
- Indicador de itens disponíveis
- Prompt de QTE (tecla a pressionar) quando ativado
- Indicador visual de "janela de parry" (ex.: o inimigo pisca ou emite um brilho antes do golpe)

## Conceitos aplicados nesta cena
- **Interação via teclado/mouse**: movimentação (WASD), dodge, parry, ataque, uso de item e QTEs, todos mapeados a teclas
- **Colisões**: detecção de acerto entre a espada de Mulan e o Shan Yu (e vice-versa), além dos limites do telhado para impedir que os personagens "caiam" fora da área jogável
- **Físicas**: reação física a golpes (leve *knockback* ao acertar ou ser acertado), e a trajetória do projétil do arco e flecha (se implementado)
- **Junções (Joints)**: usadas, por exemplo, numa telha do telhado que se solta e balança/cai quando atingida durante a luta, ou numa corda/mecanismo que prende o foguete de fogos de artifício antes do disparo final
- **Raycast**: utilizado para detectar a direção do golpe de Shan Yu em relação a Mulan (definindo se o parry foi executado no ângulo correto) e para a mira do arco e flecha (opcional)
- **Iluminação**: tochas com luz pontual (Point Light) espalhadas pelo telhado, luar (Directional Light) e, no fim da cena, o brilho e as cores dos fogos de artifício iluminando dinamicamente o ambiente
- **Orientação a Objetos**: classes como `PlayerController`, `EnemyController` (Shan Yu), `CombatSystem` (controla janelas de parry/dodge), `ItemBase` (classe base para os itens usáveis) e `InteractionTrigger` (para os gatilhos de cutscene)