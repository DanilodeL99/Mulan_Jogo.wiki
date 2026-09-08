# Conceitos do Desenvolvimento do Jogo

Resumo de como cada conceito exigido pela atividade será aplicado no jogo.

## Interação via teclado e/ou mouse
Toda a movimentação (WASD), dodge, parry, ataque, uso de item e QTEs são mapeados para o teclado. O mouse é usado na navegação dos botões do menu inicial (podendo também servir para mira, caso o arco e flecha seja implementado).

## Colisões
Usadas para: detectar acertos entre a espada de Mulan e Shan Yu (e vice-versa); limitar a área jogável do telhado; detectar quando o jogador entra em uma zona de interação/gatilho de cutscene.

## Físicas
Aplicadas no knockback* leve ao acertar/receber golpes, na queda de telhas soltas do cenário durante o combate e, caso implementado, na trajetória do projétil do arco e flecha.

## Junções (Joints)
Utilizadas em elementos do cenário, como uma telha do telhado presa por uma junção que se solta ao ser atingida, ou no mecanismo que prende o foguete de fogos de artifício até o momento do disparo na cutscene final.

## Raycast
Usado para verificar a direção/ângulo de um golpe recebido (validando se o parry foi executado corretamente) e, opcionalmente, para a mira do arco e flecha e para detectar interações com o cenário (ex.: “olhar” para o Mushu para disparar o diálogo).

## Iluminação
O cenário noturno do telhado do Palácio Imperial é iluminado por tochas (luz pontual) e luar (luz direcional). No clímax, o brilho e a coloração dos fogos de artifício mudam dinamicamente a iluminação da cena, reforçando o momento da vitória.

## Orientação a Objetos
O jogo é estruturado em classes reutilizáveis, como:
- `GameStateManager` — controla a transição entre Menu, Jogo e Créditos
- `PlayerController` — movimentação e ações de Mulan
- `EnemyController` — comportamento e padrões de ataque de Shan Yu
- `CombatSystem` — gerencia as janelas de dodge/parry e os contra-ataques
- `HealthManager` — controla as vidas do jogador
- `ItemBase` (classe base) — usada por diferentes tipos de item consumível
- `InteractionTrigger` — gerencia os pontos de interação que disparam cutscenes