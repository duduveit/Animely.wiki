<h1 align="center"> Regras do Jogo </h1>

O Jogo "Animely" se assemelha a um jogo da forca, ao iniciar o jogo, será escolhido aleatoriamente o nome de um personagem, todos os nomes de 3 a 8 letras, também será mostrado na tela o nome do anime do qual o personagem faz parte. 

O jogador possui 6 tentativas para acertar esse nome, podendo digitar qualquer palavra com  3 a 8 letras para tal, mesmo que erre a palavra o jogo mostrará quais letras fazem parte ou não da palavra baseado no seguinte conjunto de cores:

* Verde, caso a letra esteja na posição correta.

* Amarelo, caso a letra faça parte da palavra, mas esteja na posição errada.
 
* Preto, caso a letra não faça parte da palavra.
***

<h1 align="center"> Controles </h1>

* Para digitar as letras, o jogador pode clicar com o mouse na tela ou pode pressionar as teclas correspondentes no teclado.

* Para pedir uma dica, o jogador deve clicar no botão de "DICA" na tela, utilizando o mouse.

* O jogador pode escolher a posição da letra que será inserida na palavra utilizando as setas esquerda e direita do teclado.

* O jogador pode clicar em "créditos" ou em "tutorial", utilizando o mouse, para receber informações dos criadores e de como jogar, respectivamente.

* Após um jogo acabar o jogador pode clicar em "reiniciar", utilizando o mouse, para iniciar uma nova rodada.

* A tecla BACKSPACE para apagar uma letra.

* A tecla ENTER para confirmar a palavra que será enviada.

* A tecla ESC para finalizar o jogo.
***

<h1 align="center"> Funcionamento do código </h1>

<h2 align="center"> Introdução </h2>

O jogo foi desenvolvido utilizando a plataforma Unity, com scripts C# e se aproveitando das ferramentas disponibilizadas pela própria plataforma para desenhar os botões e imprimi-los na tela.

O jogo possui três scripts, o "KeyButtons.cs", que serve apenas para imprimir as letras já pressionadas, o "Manager.cs", que possui as funções para escrever a palavra (SetLetter), pedir uma dica (Dica), para "caminhar" pela palavra com as setas, escrever as letras pelo teclado (Update), para confirmar e analisar a palavra enviada (Enter), para apagar uma letra (Backspace) e para exibir as telas de tutorial, créditos e mostrar os resultados, por fim o "Estatisticas.cs", que mantém registro das vitórias e derrotas no jogo e quantas tentativas foram necessárias para ganhar. 

***

<h2 align="center"> Escolher palavra </h2>

Existem duas listas, a "WordList", que contém os nomes dos personagens, e a "Categoria", quem contém os animes doas quais os personagens fazem parte, ambas têm o mesmo tamanho de 724 posições. Ao iniciar o jogo, um número aleatório entre 0 e 723 é escolhido e chamado de Index, este será usado para escolher a palavra secreta e sua respectiva categoria, por exemplo, WordList[Index] = "GOKU" e categoria[Index] = "Dragon Ball".

Após a palavra secreta e sua categoria serem determinadas, será exibido na tela o nome do anime e analisado qual é o tamanho da palavra escolhida, que será salva como uma variável para a construção da interface do jogo.
***

<h2 align="center"> Digitar palavra </h2>

As tentativas são organizadas em uma matriz 8x6, aonde as colunas são as letras (controladas pelo "LetterIndex") e as linhas são as tentativas (controladas pelo "WordIndex"), ambas começam em 0. Conforme as letras são escritas e apagadas, o LetterIndex aumenta e diminui respectivamente, quando uma tentativa é submetida, o WordIndex aumenta até chegar em 6, caso chegue em 6 significa que você não possui mais tentativas e perdeu o jogo.

A função Update( ) detecta o estado atual do código por frame, sendo chamada a cada frame. Ademais, controla as iterações do teclado com o jogo e colore de rosa o espaço da próxima letra a ser digitada. Para controlar a posição da letra a ser inserida com as setas do teclado, a seta direita adiciona 1 no LetterIndex e a seta esquerda subtrai 1 do mesmo. Ao digitar uma letra no teclado ou pressionar uma tecla de comando (Por exemplo BACKSPACE para apagar uma letra), a função "SetLetter" é chamada, essa função escreve no LetterIndex atual a letra digitada e pula para o próximo LetterIndex, caso pressione BACKSPACE, a letra no espaço atual é substituída na matriz por um caractere vazio (" "), e o LetterIndex retrocede 1 espaço.
***

<h2 align="center"> Compara palavra escolhida com palavra digitada </h2>

Ao pressionar ENTER, a função Enter( ) é chamada, ela verifica se a palavra é válida, ou seja, se possui um número de letras igual do Word.lenght (tamanho da palavra escolhida), caso contrário não acontece nada.

Caso a palavra seja válida, é comparada letra por letra, por exemplo, se array[0] = "A" e ChosenWord[0] = "A", significa que são iguais, logo, a letra é pintada de verde. Caso as letras não batam, é feita outra varredura para tentar encontrar aquela letra em outro lugar da ChosenWord, por exemplo, array[0] = "A" e ChosenWord[4] = "A", significa que a letra existe na palavra mas não está no lugar certo, logo, a letra é pintada de amarelo. Se não se encaixar nem no primeiro nem no segundo caso, a letra não existe na palavra, sendo pintada de preto.
***

<h2 align="center"> Dica </h2>

A Dica escolhe uma posição aleatória dentre as letras não descobertas e insere a letra correta na sua tentativa atual, adicionando uma variável chamada Unavailable, sendo esse um espaço que LetterIndex em nenhum dos casos pode acessar, para evitar que o jogador acidentalmente apague sua dica ou escreva por cima.
***

<h2 align="center"> Créditos e Tutorial </h2>

As telas dos créditos e do tutorial são duas imagens na tela. Elas alteram entre os estados de Ativo e Inativo a partir de dois botões no canto superior direito, no qual estão escritos "TUTORIAL" e "CREDITO". Ao apertar um destes botões com o mouse, será mostrada a opção correspondente, para remover da tela basta clicar no mesmo botão novamente.
***

<h2 align="center"> Estatísticas </h2>

As Estatísticas mostram o seu desempenho ao longo de múltiplas partidas jogadas, mostrando quantos jogos foram jogados (Games Played), quantos jogos foram ganhos (Acertos), a quantidade de jogos ganhos consecutivamente (Win Streak) e quantas tentativas foram necessárias para acertar a palavra, caso você tenha acertado. 

Todas essas funções fazem parte do script "Estatiscas.cs", as variáveis de Win Streak, Acertos, Games Played e um array contendo em qual tentativa a palavra foi descoberta são atualizadas quando o jogo chega ao fim, seja pelo jogador não ter mais tentativas ou por ter acertado a palavra, e é exibida a tela mostrando as estatísticas junto da palavra que foi selecionada.
***

<h2 align="center"> Início de um novo jogo </h2>

A função reiniciar( ) permite jogar o jogo múltiplas vezes, ela é exibida como um botão ao término de um jogo. Essa função apaga todas as alterações feitas anteriormente, com exceção das estatísticas, começando assim um novo jogo.
***

<h1 align="center"> Demonstração do jogo </h1>

<h2 align="center"> Tela inicial </h2>

Texto
***

<h2 align="center"> Sample2 </h2>

Texto
***

<h2 align="center"> Sample3 </h2>

Texto
***

<h2 align="center"> Sample4 </h2>

Texto
***

<h2 align="center"> Sample5 </h2>

Texto
***

<h2 align="center"> Sample6 </h2>

Texto
***

<h2 align="center"> Sample7 </h2>

Texto
***

<h2 align="center"> Sample8 </h2>

Texto
***

<h2 align="center"> Sample9 </h2>

Texto
***

<h2 align="center"> Sample10 </h2>

Texto
***

<h2 align="center"> Sample11 </h2>

Texto
***

<h2 align="center"> Sample12 </h2>

Texto
***

<h2 align="center"> Sample13 </h2>

Texto
***

<h2 align="center"> Sample14 </h2>

Texto
***

<h2 align="center"> Sample15 </h2>

Texto
***

<h2 align="center"> Sample16 </h2>

Texto
***