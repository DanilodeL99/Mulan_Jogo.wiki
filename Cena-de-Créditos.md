# Cena de Créditos

### Esboço da Tela
`image`
> *Espaço reservado para o esboço da cena de créditos (se houver)*

## Descrição
Tela final do jogo, exibida em dois contextos possíveis:

1. Derrota — o jogador perdeu todas as vidas durante o combate; os créditos surgem logo após uma breve tela de `Game Over`, antes de retornar ao menu
2. Vitória — o jogador derrota Shan Yu e assiste à cutscene final: com a ajuda do dragão Mushu, Mulan prende Shan Yu no telhado com a própria espada dele, permitindo que um foguete de fogos de artifício seja disparado contra o vilão, derrotando-o. Em seguida, os créditos são exibidos

## Conteúdo dos Créditos
- Nome do jogo e do filme original que o inspirou
- Nomes da dupla responsável pelo desenvolvimento
- Créditos de assets/recursos utilizados (sons, modelos, fontes, etc., quando aplicável)

## Conceitos aplicados
- Orientação a Objetos: reaproveitamento da classe `GameStateManager` para controlar a transição Créditos → Menu Inicial
- Iluminação: na cutscene de vitória, o efeito de luz dos fogos de artifício reforça visualmente o desfecho antes da tela de créditos