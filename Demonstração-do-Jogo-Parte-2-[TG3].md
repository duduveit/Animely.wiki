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

[Atualização TG3] Foi adicionado novas telas de pop-up, para créditos e Tutorial, explicando respectivamente que futuramente serão editados com informações corretas, atualmente ambos os pop-ups são placeholder para depois colocarmos os créditos e como jogar o jogo respectivamente.

Além disso, com algumas modificações no "Manager.cs", agora ele consegue dizer quantas letras uma palavra possui e mudar o tamanho do vetor que vai conter os caracteres das letras, isso permitiu o codigo, suportar palavras de 1 a 8 letras(ainda que o minimo número de letras aceitaveis para esse jogo em especifico é 3 letras) ,ao inves do modelo anterior que somente podia ser palavras com 5, as letras que não serão usadas são desativadas e se tornam impossivel de interagir.

Tambem foi possivel criar uma função de estatiscas, essa função permite mostrar o seu desempenho ao longo de multiplas vezes que você jogou o "animely", mostrando o quantos jogos você jogou , em "Games Played", quantidade de acertos em "acertos", e sua quantidade de acertos consecutivos em "Win Streak", além de mostrar quantas tentativas você demorou para acertar, caso você tenha acertado, todas as funções são possiveis graças ao no script que foi adicionado o "Estatiscas.cs", que possui algumas variaveis que são "public static", justamente as varaiveis de Win Streak, Acertos, GamesPlayed e um array contendo em qual tentativa você acertou, essas varaiveis são alteradas quando o jogo detecta que o jogo chegou ao fim, seja por que você não tem mais tentativas, ou seja por que você acertou a palavra, para detectar que o jogo acabou usamos em void Update() do "Estatisticas.cs" uma função para detectar e atualizar o estado de Jogo(o Update() é uma função imbutida no unity que detecta os inputs e o estado atual do jogo por frame). Após detectar o fim do jogo, uma tela mostrando as estatisticas comentadas acima é exibido junto da palavra que foi selecionada.

Agora após você finalizar um jogo, o jogo termina sendo impossivel fazer qualquer coisa a não ser clicar em reiniciar, que vai aparacer no menu de estatitiscas.

A função de dica foi alterada anteriormente a dica concedia a você uma letra aleatoria, agora é impossivel cair alguma letra marcada como verde, ao seja, que você sabe a posição e qual letra é. Assim reduzindo frustação de pedir uma dica nas ultimas tentativas, somente para ser recebido não uma letra que você já conhecia sua posição, além disso só é possivel ter 1 dica por jogo. Apartir do momento que a função dica for acionada ela deixa o espaço selecionado aleatoriamente (dentre aqueles que você não descobriu), se torna impossivel de ser apagado ou editado, isso é feito para evitar de você acidentalmente apagar ou sobrescrever sua Dica.

A função Reiniciar, foi feita para você poder jogar o Jogo multiplas vezes, ela é exibida como um botão que só é interagivel ao termino de um jogo. essa função reinicia a scene chamada "teste", apagando todas as alterações feitas anteriormente, com exeção das estatiscas, que são variaveis do script "Estatisticas.cs". Assim basicamente fazendo o jogo recomeça, então o jogo escolhe uma nova palavra, seleciona quantas letras ele vai usar, devolve a sua dica. E o jogo recomeça.
***

<h1 align="center"> Demonstração do jogo </h1>



