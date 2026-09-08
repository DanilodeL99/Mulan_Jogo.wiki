# Mecânica de Vidas

## Descrição
Mulan possui um número limitado de vidas (ex.: 3) durante o combate contra Shan Yu.

## Funcionamento
- O jogador perde 1 vida sempre que é atingido por um golpe de Shan Yu que não foi desviado nem parado (parry) a tempo
- Um QTE malsucedido também pode custar uma vida, dependendo do momento do combate
- Ao usar um item de cura, é possível recuperar 1 vida (até o limite máximo)
- Ao perder todas as vidas, a cena jogável é interrompida, o jogo exibe a [[Cena de Créditos]] e, em seguida, retorna ao [[Cena Menu Inicial|Menu Inicial]] para o jogador reiniciar a tentativa

## Conceitos aplicados
- Orientação a Objetos: uma classe `HealthManager` (ou `LivesManager`) controla a contagem de vidas, dispara eventos quando o jogador é atingido e verifica a condição de derrota
- Colisões: a perda de vida é diretamente ligada à detecção de colisão entre o golpe do inimigo e o hitbox de Mulan