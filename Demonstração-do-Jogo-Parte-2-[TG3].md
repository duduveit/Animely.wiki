<h1 align="center"> Regras do Jogo </h1>

O Jogo "Animely" se assemelha a um jogo da forca, ao iniciar o jogo, será escolhido aleatoriamente o nome de um personagem, todos os nomes de 3 a 8 letras, também será mostrado na tela o nome do anime do qual o personagem faz parte. 

O jogador possui 6 tentativas para acertar esse nome, podendo digitar qualquer palavra com  3 a 8 letras para tal, mesmo que erre a palavra o jogo mostrará quais letras fazem parte ou não da palavra baseado no seguinte conjunto de cores:

* Verde, caso a letra esteja na posição correta.

* Amarelo, caso a letra faça parte da palavra, mas esteja na posição errada.
 
* Preto, caso a letra não faça parte da palavra.
***

<h1 align="center"> Controles </h1>

![animely1](https://github.com/duduveit/Animely/assets/83624858/98ff3457-3a39-4e56-86c1-083e17281ed9)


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

<h1 align="center"> Ao iniciar o jogo</h1>

![animely1](https://github.com/duduveit/Animely/assets/83624858/2b192ffd-e434-4bbf-a864-bb0eb7ed9ee7)

<h1 align="center"> Tela de créditos</h1>

![animely5](https://github.com/duduveit/Animely/assets/83624858/8b605215-0562-4146-8611-91c509ba7fa1)

<h1 align="center"> Tela de tutorial</h1>

![animely4](https://github.com/duduveit/Animely/assets/83624858/752ecc72-35a8-4ccb-a16d-d3c3f93a30d9)

<h1 align="center"> Fechar telas de pop-up</h1>

![animely1](https://github.com/duduveit/Animely/assets/83624858/cfa10a5a-c45e-4f8c-818f-4f968141f425)

<h1 align="center"> Mexer para a Esquerda </h1>

![Animely3](https://github.com/duduveit/Animely/assets/83624858/8637a150-24fd-498a-a787-3838692758aa)

<h1 align="center"> Mexer para a direita </h1>

![animely2](https://github.com/duduveit/Animely/assets/83624858/ca4603be-979c-4362-8fc6-94347afab068)

<h1 align="center"> Escrever palavra </h1>

![animely6](https://github.com/duduveit/Animely/assets/83624858/a7379250-0cfa-4fe5-93f7-835d750b49f3)

<h1 align="center"> Dica aleatória </h1>

![animely7](https://github.com/duduveit/Animely/assets/83624858/86402a5c-2ea2-4469-82a4-d036a96faecd)

<h1 align="center"> Enter</h1>

![animely8](https://github.com/duduveit/Animely/assets/83624858/b79cdfa9-feb8-453c-9703-30e499441f51)

<h1 align="center"> Acertar palavra + mostrar estatísticas </h1>

![animely9](https://github.com/duduveit/Animely/assets/83624858/75dbe5e7-d431-44be-b8bc-f2b1526a012a)


<h1 align="center"> Segunda Rodada após reiniciar </h1>

![animely11](https://github.com/duduveit/Animely/assets/83624858/0152057a-0b69-4d1a-a2c5-2249cfe405ed)

<h1 align="center"> Dica especifica </h1>

![animely12](https://github.com/duduveit/Animely/assets/83624858/3d484b87-5457-42cd-81b4-5416451ecd17)

<h1 align="center"> Acerto segunda rodada </h1>

![animely13](https://github.com/duduveit/Animely/assets/83624858/37101d1e-928c-42f2-8b79-b8064f9b82c0)

<h1 align="center"> Terceira rodada + errar palavra </h1>

![animely14](https://github.com/duduveit/Animely/assets/83624858/4853922e-37ff-42e4-a335-c817f19be3d7)

<h1 align="center"> Exemplo de errar palavra</h1>

![Capturar](https://github.com/duduveit/Animely/assets/83624858/5b98d28a-8ae6-4976-a350-4118f6453c0f)

<h1 align="center"> Quarta rodada + função selecionar aonde deve escrever </h1>

![animely16](https://github.com/duduveit/Animely/assets/83624858/0abe941f-d211-43a3-8366-2cd9d30d904a)

<h1 align="center"> Quarta Rodada + Apagar o espaço selecionado </h1>

![animely17](https://github.com/duduveit/Animely/assets/83624858/268b4a0a-488c-4869-a00c-2e17e841b499)

<h1 align="center"> Quarta rodada + acerto</h1>

![animely19](https://github.com/duduveit/Animely/assets/83624858/8bce6286-143b-4e25-98f6-c75401e351c8)

