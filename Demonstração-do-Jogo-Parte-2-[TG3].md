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

<h1 align="center"> Introdução + Encontrar Palavra </h1>

O jogo foi desenvolvido utilizando a plataforma Unity, com scripts C# e se aproveitando das ferramentas disponibilizadas pela própria plataforma para desenhar os botões e imprimi-los na tela.
***

O jogo possui três scripts, o "KeyButtons.cs", que serve apenas para imprimir as letras já pressionadas e o "Manager.cs", este possui as funções para escrever a palavra (SetLetter), pedir uma dica (Dica), para "caminhar" pela palavra com as setas, escrever as letras pelo teclado (Update), para confirmar e analisar a palavra enviada (Enter), para apagar uma letra (Backspace) e para dar o pop-ups do tutorial, créditos e mostrar resultados , e por fim o "Estatisticas.cs", que serve como reservatório das vezes que você ganhou ou perdeu no jogo, e quantas tentativas você demorou para atingir. Ademais, esse script também possui duas listas, a "WordList" e a "Categoria", ambas têm o mesmo tamanho. Ao iniciar o jogo, um número aleatório entre 0 e o último elemento da lista é escolhido e chamado de Index, este será usado para escolher a palavra secreta e sua respectiva categoria, por exemplo, WordList[Index] = "GOHAN", categoria[Index] = "Dragon Ball".
***

<h1 align="center"> Detectar palavra escolhida </h1>

Como citado anteriormente em "Manager.cs", o jogo possui um array chamado WordList que atualmente tem 724 índices, indo de 0 até 723, o WordList possui nomes de personagens que variam de 3 a 8 letras, ao iniciar a cena "Teste", uma função aleatória escolhe um numero entre 0 e 723, e salva como "index", esse "index", vai ser usado para pegar um elemento especifico em WordList, e esse mesmo índice pega a sua categoria respectiva, categoria é um outro array que possui 724 elementos, esses elementos estão relacionados com a WordList, por exemplo se WordList[0]=GOKU, então categoria[0] vai ser igual dragonball, serie animada de que o goku faz parte. 
Após ter determinada a palavra utilizando-se da WordList e descobrir a serie a partir do Categoria, um Texto chamado "DisplayText", é editado para ficar igual ao categoria[index] e aparece na tela, e depois o código analisa e descobre qual é o tamanho da palavra e salva como uma variável, e baseado nesta variável o código restringe quantas letras você vai ter acesso em relação ao tamanho da palavra, Por Exemplo: o jogo possui o máximo de 8 letras, se a palavra escolhida tiver 5 letras, então as 3 ultimas letras serão inutilizadas.
***

<h1 align="center"> Digitar palavra </h1>

As Tentativas estão organizadas em basicamente uma matriz de 8x6, aonde as colunas são as letras e são controladas pelo "LetterIndex", e as linhas são controladas pelo "WordIndex", ambos começam em 0, e conforme você escreve uma letra o LetterIndex aumenta, se você apagar uma letra o LetterIndex diminui, conforme você tenta acertar a palavra o WordIndex aumenta ate chegar em 6, se WordIndex chegar em 6 significa que você não possui mais tentativas.

No "Manager.cs", tem um Update(), que detecta o estado atual do código por frame, diferentes das outras função que serão apenas chamadas quando requisitadas, o Update é chamado por frame, no Update, possui todas as interações com o teclado do jogo, bem como no Update, também possui a função que pinta de rosa a próxima letra a ser escrita no pelo usuário, Essa parte do Código pinta baseado em m[LetterIndex][WordIndex].

No Update do "Manager.cs", possui os comandos de andar para direita e para esquerda utilizando as setinhas, fazendo isso você seleciona qual espaço você vai escrever, andar para direita acrescenta 1 no LetterIndex e ao se mexer para esquerda subtrai 1 do LetterIndex.

Ao digitar uma letra no teclado ou clicar na tela com o botão referente ao teclado, a função "SetLetter" é chamada, essa função escreve no seu LetterIndex atual e letra digitada, o LetterIndex é acrescentado 1, a letra é digitada baseado em m[LetterIndex][WordIndex], se apertar BACKSPACE, o espaço atual é trocado da letra escrita na matriz para "", ou seja vazio, e o LetterIndex retrocede 1 casa.


<h1 align="center"> Compara palavra escolhida com palavra digitada </h1>

Ao apertar enter, return ou clicar no botão Enter na tela com o mouse, a função Enter no "Manager.cs" é ativada, essa função primeiramente vai verificar se a palavra é valida, uma palavra é valida se ela possuir um número de letras igual do Word.lenght (tamanho da palavra escolhida), caso contrario não acontece nada.

Caso a palavra seja valida, ele compara elemento por elemento do array[WordIndex], ou seja sua ultima palavra escrita, Por Exemplo: se array[0]="A", e ChosenWord[0]="A", significa que são iguais, e a letra é pintada de verde.

Caso contrario ele faz outra varredura para ver se achar e Letra em qualquer lugar da ChosenWord, Por Exemplo: array[0]="A" , ChosenWord[4]="A", significa que existe a letra na palavra mas não esta no lugar certo, então a letra é pintada de amarelo.

Se não, se encaixar nem no primeiro caso ou no segundo,a letra não existe na palavra, e é pintada de preto.

O Enter também identifica se você acertou todas as letras ou se você não possui mais chances, finalizando o jogo, e propositalmente interrompendo a maioria das ações.
***

<h1 align="center"> Dica </h1>

A função Dica é ativada no "Manager.cs", quando o botão dela é clicado na tela com mouse. A Dica escolhe uma letra aleatória dentro as letras não descobertas e insere na sua tentativa atual, e adiciona uma variável chamada Unavailable, basicamente o Unavailable, é um espaço que LetterIndex em nenhum dos casos pode acessar, para evitar de você acidentalmente apagar sua dica ou escrever por cima.

Basicamente o funcionamento da dica é simples, ela escolhe uma posição aleatória, dentro das disponíveis, escreve a letra correta e pinta de verde. 

Se Unavailable for ativado, indica que a Dica foi usada como é apenas uma dica por jogo, ao clicar no botão de Dica pela segunda vez nada acontece.
***

<h1 align="center"> Pop-ups </h1>

Os Pop-ups dos créditos e do tutorial são duas imagens na tela, na qual geralmente ficam inativas, essas imagens são procuradas no inicio do código, e são inativados usando a função do unity Objeto.SetActive(false),basicamente fazendo como se o objeto em questão não existisse, essas Imagens estão por cima do jogo, assim quando um pop-up aparece é impossível jogar o jogo, é impossível ambos os pop-ups estarem presentes na tela ao mesmo tempo, se um for ativo o outro automaticamente fica inativo.

Eles alteram os estados de Inativos e Ativados, a partir de dois botões no canto superior direito, no qual estão escritos "TUTORIAL" e "CREDITO", ao apertar um destes botões com o mouse, ele primeiro desativo o outro Pop-up, e na sequencia ativa o seu, para remover na tela basta clicar no mesmo botão novamente, se feito isso, voltará para a tela normal do jogo.
***

<h1 align="center"> Estatísticas </h1>

Também foi possível criar uma função de estáticas, essa função permite mostrar o seu desempenho ao longo de multiplas vezes que você jogou o "animely", mostrando o quantos jogos você jogou , em "Games Played", quantidade de acertos em "acertos", e sua quantidade de acertos consecutivos em "Win Streak", além de mostrar quantas tentativas você demorou para acertar, caso você tenha acertado, todas as funções são possiveis graças ao no script que foi adicionado o "Estatiscas.cs", que possui algumas variáveis que são "public static", justamente as variáveis de Win Streak, Acertos, GamesPlayed e um array contendo em qual tentativa você acertou, essas variáveis são alteradas quando o jogo detecta que o jogo chegou ao fim, seja por que você não tem mais tentativas, ou seja por que você acertou a palavra, para detectar que o jogo acabou usamos em void Update() do "Estatisticas.cs" uma função para detectar e atualizar o estado de Jogo(o Update() é uma função embutida no unity que detecta os inputs e o estado atual do jogo por frame). Após detectar o fim do jogo, uma tela mostrando as estatísticas comentadas acima é exibido junto da palavra que foi selecionada.
***

<h1 align="center"> Inicio de um novo jogo </h1>

A função Reiniciar, foi feita para você poder jogar o Jogo múltiplas vezes, ela é exibida como um botão que só é acessavel ao termino de um jogo. essa função reinicia a scene chamada "teste", apagando todas as alterações feitas anteriormente, com exceção das estáticas, que são variáveis do script "Estatisticas.cs". Assim basicamente fazendo o jogo recomeça, então o jogo escolhe uma nova palavra, seleciona quantas letras ele vai usar, devolve a sua dica. E o jogo recomeça.
***

<h1 align="center"> Demonstração do jogo </h1>

<h1 align="center"> Ao iniciar o jogo</h1>

Ao iniciar um jogo, a aplicação da load na cena "Teste" e em todos os seus elementos.
***

![animely1](https://github.com/duduveit/Animely/assets/83624858/2b192ffd-e434-4bbf-a864-bb0eb7ed9ee7)

<h1 align="center"> Tela de créditos</h1>

Ao clicar no botão "CREDITOS", a imagem dos créditos, que ao iniciar o código é fica desativado, é ativado.
***

![animely5](https://github.com/duduveit/Animely/assets/83624858/8b605215-0562-4146-8611-91c509ba7fa1)

<h1 align="center"> Tela de tutorial</h1>

Ao clicar no botão "TUTORIAL", a imagem dos tutorial, que ao iniciar o código é fica desativado, é ativado.
E neste caso, como o Pop-up créditos estava ativo, ele é desativado.
***

![animely4](https://github.com/duduveit/Animely/assets/83624858/752ecc72-35a8-4ccb-a16d-d3c3f93a30d9)

<h1 align="center"> Fechar telas de pop-up</h1>

Ao clicar novamente em "TUTORIAL", a janela do Tutorial é desativada. 
***

![animely1](https://github.com/duduveit/Animely/assets/83624858/cfa10a5a-c45e-4f8c-818f-4f968141f425)

<h1 align="center"> Mexer para a direita </h1>

Ao apertar a tecla "Seta para direita", ativa um if em Update, que incrementa o índice em 1, neste caso foi apertado duas vezes, terminando na 3 posição, ou seja o índice atual é igual a 2.
*** 
![Animely3](https://github.com/duduveit/Animely/assets/83624858/8637a150-24fd-498a-a787-3838692758aa)

<h1 align="center"> Mexer para a esquerda </h1>

Ao apertar a tecla "Seta para esquerda", ativa um if em Update, que decrementa o índice em 1, neste caso foi apertado uma vez, terminando na 2 posição, ou seja o índice atual é igual a 1.
***

![animely2](https://github.com/duduveit/Animely/assets/83624858/ca4603be-979c-4362-8fc6-94347afab068)

<h1 align="center"> Escrever palavra </h1>

Ao apertar uma letra no teclado, a função SetLetter(), é ativada, escrevendo a letra do digitada no seu índice atual e incrementa o índice em 1.
***

![animely6](https://github.com/duduveit/Animely/assets/83624858/a7379250-0cfa-4fe5-93f7-835d750b49f3)

<h1 align="center"> Dica aleatória </h1>

Ao clicar no botão de DICA, uma letra aleatória é escrita no vetor, essa letra é pintada de verde.
Neste caso é completamente aleatória já que nenhuma letra foi descoberta.
***

![animely7](https://github.com/duduveit/Animely/assets/83624858/86402a5c-2ea2-4469-82a4-d036a96faecd)

<h1 align="center"> Enter</h1>

Ao apertar a tecla Enter, a função Enter é ativada que compara o array digitado, pelo array da palavra escolhida.
Além de pintar as teclas e verifica se você acertou ou não a palavra.
***

![animely8](https://github.com/duduveit/Animely/assets/83624858/b79cdfa9-feb8-453c-9703-30e499441f51)

<h1 align="center"> Acertar palavra + mostrar estatísticas </h1>

Ao apertar Enter, e acertar a palavra a função enter, indica que o jogo acabou e incrementa os resultado, nas respectivas variáveis, em "Estatiscas.cs", se o jogo foi uma vitória, aumenta a quantidade de jogos jogados, acertos e sequencia de vitorias em 1, e soma 1 em um vetor com 7 elementos (adicionar um elemento no 0, dava overflow),aonde 6 destes elementos são uma representação da tentativas. Se você não possui mais tentativas você perdeu no jogo, assim Jogos jogados aumenta em 1, acertos fica igual, e a sequencia de vitorias vira 0.

Após os resultados serem atualizados em Estatísticas, a imagem do pop-up "Estatisticas", é ativado pelo "Manager.cs", junto com a ativação dos Resultados, através da função MonstrarResultados(), e o botão reiniciar para iniciar um novo jogo é habilitado.
***

![animely9](https://github.com/duduveit/Animely/assets/83624858/75dbe5e7-d431-44be-b8bc-f2b1526a012a)

<h1 align="center"> Segunda Rodada após reiniciar </h1>

Após apertar em REINICIAR, a cena "Teste", reiniciando a maioria das variáveis e funções do código exceto as de Estatísticas, permitindo você jogar novamente.
***

![animely11](https://github.com/duduveit/Animely/assets/83624858/0152057a-0b69-4d1a-a2c5-2249cfe405ed)

<h1 align="center"> Dica especifica </h1>

Já que só possui uma letra não descoberta, ao clicar em Dica apenas 1 letra pode ser ativada na dica, que no caso é a letra na terceira posição.
***

![animely12](https://github.com/duduveit/Animely/assets/83624858/3d484b87-5457-42cd-81b4-5416451ecd17)

<h1 align="center"> Acerto segunda rodada </h1>

Após apertar enter e acertar a palavra, as estatísticas são atualizadas.
Esse teste comprova que as estatísticas são salvas durante o Scene.Load("Teste")
***

![animely13](https://github.com/duduveit/Animely/assets/83624858/37101d1e-928c-42f2-8b79-b8064f9b82c0)

<h1 align="center"> Terceira rodada + errar palavra </h1>

Ao errar a Palavra, as estatísticas são atualizadas, apesar de que neste caso é diferente, já o usuário perdeu essa rodada. 
***

![animely14](https://github.com/duduveit/Animely/assets/83624858/4853922e-37ff-42e4-a335-c817f19be3d7)

<h1 align="center"> Exemplo de errar palavra</h1>

Essa tela demonstra como ficaria uma tela de erro (essa tela não é a mesma tela dos teste mostrado acima, já que essa imagem especifica foi perdida). 
***

![animely5ds](https://github.com/duduveit/Animely/assets/83624858/494274d4-a1d8-4e2b-8661-60bf36215ae8)

<h1 align="center"> Quarta rodada + função selecionar aonde deve escrever </h1>

Ao andar para Direita ou Esquerda utilizando as setas, é possível escolher exatamente aonde você deseja escrever.
***

![animely16](https://github.com/duduveit/Animely/assets/83624858/0abe941f-d211-43a3-8366-2cd9d30d904a)

<h1 align="center"> Quarta Rodada + Apagar o espaço selecionado </h1>

Assim como é possível você escrever em qualquer índice, você pode apagar em qualquer índice.
***

![animely17](https://github.com/duduveit/Animely/assets/83624858/268b4a0a-488c-4869-a00c-2e17e841b499)

<h1 align="center"> Quarta rodada + acerto</h1>

Na Quarta rodada ocorreu um acerto, então a Win Streak Atual pode ser recomeçada.
***

![animely19](https://github.com/duduveit/Animely/assets/83624858/8bce6286-143b-4e25-98f6-c75401e351c8)

