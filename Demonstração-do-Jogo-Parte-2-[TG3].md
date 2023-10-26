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

Como citado anteriormente em "Manager.cs", o jogo possui um array chamado WordList que atualmente tem 724 índices, indo de 0 até 723, c
***

<h1 align="center"> Digitar palavra </h1>

<h1 align="center"> Compara palavra escolhida com palavra digitada </h1>

<h1 align="center"> Apagar </h1>

<h1 align="center"> Dica </h1>

<h1 align="center"> Pop-ups </h1>

<h1 align="center"> Estatisticas </h1>

<h1 align="center"> Finalização do jogo e inicio de um novo jogo </h1>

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

