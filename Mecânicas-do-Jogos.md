# Mecânicas do Jogo

O jogo começa no menu inicial. Depois, o jogador acompanha um pequeno dialogo para entender a história e então começa a primeira parte jogável.

## Voo de Falkor

O jogador controla Falkor e precisa chegar até o castelo da Imperatriz Criança, desviando dos meteoros. Falkor terá 3 vidas, sempre que bater em um meteoro, perderá uma vida. Se perder as 3 vidas, os créditos serão exibidos e depois o jogador voltará para o menu.

## Atreyu no castelo

O jogador controla Atreyu. Ele precisa andar até a porta da Imperatriz Criança e interagir com ela para abrir ela.

Quando a porta for aberta, os créditos finais serão exibidos e, depois, o jogo voltará para o menu.

Controles
W, A, S e D: movimentação do personagem.
Mouse: movimentação da câmera.
Interação: utilizada para abrir a porta.
Conceitos utilizados

Interação: será feita pelo teclado e mouse para controlar os personagens e a câmera.

Colisões: serão usadas principalmente quando Falkor bater nos meteoros, fazendo o jogador perder uma vida.

Físicas: serão utilizadas no movimento dos meteoros.

Junções: serão utilizadas na porta da Imperatriz, permitindo que ela gire como uma porta normal.

Raycast: será usado para detectar quando o jogador estiver próximo do castelo ou da porta e permitir a interação.

Iluminação: será usada para iluminar os cenários e destacar lugares importantes, como o castelo e a porta.

Orientação a Objetos: será utilizada na organização dos scripts, separando funções como movimentação, vidas, meteoros e interação com a porta.