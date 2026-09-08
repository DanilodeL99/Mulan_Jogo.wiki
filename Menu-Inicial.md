# Cena — Menu Inicial

### Esboço da Tela
<img width="500" height="300" alt="Image" src="https://github.com/user-attachments/assets/9f8f6849-6c06-454d-adbd-2634f52aa5de" />


## Descrição
Tela inicial do jogo, com o título e a arte de fundo remetendo ao Palácio Imperial à noite (cenário da batalha final). Serve como ponto de entrada e reinício do jogo — é para essa tela que o jogador retorna após a cena de créditos, seja por derrota ou por finalizar o jogo.

## Contextualização da história
Como o jogo adapta apenas a cena final do filme, o menu inicial conta com uma opção "História" (ou um texto/slide automático antes de iniciar a partida) que resume rapidamente o que aconteceu até ali: Mulan se disfarçou de soldado, provou seu valor no exército, derrotou os Huns na montanha e agora, ao descobrir que Shan Yu sobreviveu e invadiu a Cidade Imperial, precisa detê-lo no telhado do Palácio.

## Opções do Menu
- Jogar — inicia diretamente a cena jogável (Batalha Final)
- Sair — encerra a aplicação

## Widgets/Elementos de UI
- Botões interativos (Jogar, História, Sair)
- Imagem de fundo estática
- Texto do título

## Conceitos aplicados nesta cena
- Interação via mouse/teclado: seleção dos botões do menu por clique do mouse ou navegação por teclado (setas + Enter)
- Orientação a Objetos: uma classe `GameStateManager` controla a troca entre as cenas (Menu → Jogo → Créditos → Menu), sendo reutilizada em todas as cenas do jogo