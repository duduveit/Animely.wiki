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

* A tecla BACKSPACE para apagar uma letra.

* A tecla ENTER para confirmar a palavra que será enviada.

* A tecla ESC para finalizar o jogo.

* O jogador pode clicar em "creditos" ou em "tutorial", utilizando o mouse, para receber informações dos criadores e de como jogar, respectivamente.

* Após um jogo acabar o jogador pode clicar em "reiniciar", utilizando o mouse, para iniciar uma nova rodada.
***

<h1 align="center"> Funcionamento do código </h1>

O jogo foi desenvolvido utilizando a plataforma Unity, com scripts C# e se aproveitando das ferramentas disponibilizadas pela própria plataforma para desenhar os botões e imprimi-los na tela.

O jogo possui dois scripts, o "KeyButtons.cs", que serve apenas para imprimir as letras já pressionadas e o "Manager.cs", este possui as funções para escrever a palavra (SetLetter), pedir uma dica (Dica), para "caminhar" pela palavra com as setas, escrever as letras pelo teclado (Update), para confirmar e analisar a palavra enviada (Enter) e para apagar uma letra (Backspace). Ademais, esse script também possui duas listas, a "WordList" e a "Categoria", ambas têm o mesmo tamanho. Ao iniciar o jogo, um número aleatório entre 0 e o último elemento da lista é escolhido e chamado de Index, este será usado para escolher a palavra secreta e sua respectiva categoria, por exemplo, WordList[Index] = "GOHAN", categoria[Index] = "Dragon Ball".

Sobre o sistema para ler a palavra digitada, suponhamos que a palavra escolhida seja "GOHAN", ela é transformada em um array de char de tamanho = 5, sendo array[0] = "G", array[1] = "O", array[2] = "H", array[3] = "A", array[4] = "N", também será criado um novo array para armazenar a palavra que será digitada pelo jogador, que chamaremos de "array2". Ao apertar Enter, o jogo verifica se todos os espaços do array2 estão preenchidos, caso contrário, nada acontece, caso todos estejam preenchidos, ele compara os dois arrays de acordo com seus índices. Caso a letra esteja na posição correta, ou seja, array[0] == array2[0], ela ficará verde, caso exista na palavra mas em outra posição, ela ficará amarela, caso não exista na palavra, ela ficará preta. O jogo termina quando todas as letras estiverem verdes.
***

<h1 align="center"> Demonstração do jogo </h1>



