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

<h2 align="center"> Interface inicial </h2>

Exemplo da tela inicial do jogo com o nome do anime escrito no topo da tela. O quadrado cor-de-rosa indica a posição da próxima letra a ser inserida.

![image](https://github.com/duduveit/Animely/assets/83614505/08dac8c4-f312-46e1-b591-4783a2e9a4bd)
***

<h2 align="center"> Mexer seta para direita </h2>

Pressionada duas vezes a seta direita para inserir a letra na terceira posição.

![image](https://github.com/duduveit/Animely/assets/83614505/58e13daa-514e-4a09-af06-4bca03b43062)
***

<h2 align="center"> Mexer seta para esquerda </h2>

Pressionada uma vez a seta esquerda para inserir a letra na segunda posição.

![image](https://github.com/duduveit/Animely/assets/83614505/116ebbf0-f686-48bd-80c9-232d56d1e1af)
***

<h2 align="center"> Escrever letra em espaço escolhido </h2>

Escrita a letra "D" na segunda posição e avançado um espaço usando a seta direita.

![image](https://github.com/duduveit/Animely/assets/83614505/3bae3a65-d094-4b20-bc46-bf124bac0c2a)
***

<h2 align="center"> Tentar adivinhar palavra  </h2>

Escrito o nome "LUCAS", nota-se que há a letra "U" na palavra, mas ela não se encontra nessa posição, já o resto das letras não fazem parte da palavra.

![image](https://github.com/duduveit/Animely/assets/83614505/45770347-6fb8-48a2-a6f8-714365453646)
***

<h2 align="center"> Pedir dica </h2>

Pressionado o botão de dica, ele revela que a segunda letra é "O", a dica só pode ser usada uma vez por jogo.

![image](https://github.com/duduveit/Animely/assets/83614505/3fe1bdee-83a0-45d2-ab58-8f2da43a4982)
***

<h2 align="center"> Acertar palavra  </h2>

Após mais duas tentativas, a palavra foi descoberta, dessa forma, o jogo foi ganho. É possível sair do jogo utilizando a tecla ESC.

![image](https://github.com/duduveit/Animely/assets/83614505/104ac00d-413a-431b-a493-f595ee6f88d8)
***

<h2 align="center"> Perder jogo </h2>

Quando as tentativas se esgotam sem que a palavra tenha sido descoberta, o jogo é perdido. É possível sair do jogo utilizando a tecla ESC.

![image](https://github.com/duduveit/Animely/assets/83614505/50ed16e7-a54a-4a90-91fb-e36e047be383)
***

<h2 align="center"> Escrevendo palavra </h2>

É escrita uma palavra qualquer.

![image](https://github.com/duduveit/Animely/assets/83614505/5867a1c1-0290-4301-b8a1-e805d9a0cbaa)
***

<h2 align="center"> BACKSPACE </h2>

Ao pressionar a tecla BACKSPACE, a letra do espaço anterior ao selecionado é deletada, retornando uma posição.

![image](https://github.com/duduveit/Animely/assets/83614505/54c49d08-00f6-47f6-bf95-8fa9645fbef0)
***







