<!DOCTYPE html>
<html>

<body>
<h1 align="center"> Regras do Jogo </h1>
O Jogo "Animely", se assemelha a um jogo da forca, ao iniciar um jogo um nome de personagem aleatório será escolhido, todos os nomes escolhidos tem 5 letras,além disso para ajudar o jogador e mostrado no pode da tela de qual anime o personagem faz parte. Você possui 6 tentativas para acertar esse nome, representada pelas as linhas, você pode digitar qualquer palavra com 5 letras e tentar adivinhar isso vai consumir uma chance, mesmo se errar a palavra o jogo mostrará quais letras fazem parte ou não da palavra, juntamente com sua posição:
de acordo com as seguintes cores que são usadas para demonstrar as diferentes letras que fazem parte ou não da palavra a ser adivinhada:
Preto, indica que a letra não faz parte da palavra.
Amarelo, indica que a letra faz parte da palavra, mas está no lugar errado.
Azul, Indica que a letra faz parte da palavra e está no lugar certo.
Por jogo você pode pedir uma dica, que mostrará uma letra que faz parte da palavra e está no lugar certo.
 


<h1 align="center"> Controles </h1>
Para pressionar os botões que iram digitar as letras, o jogador pode clicar com o mouse ou pode pressionar as teclas correspondentes no teclado, ou seja, se pressionar a tecla "A" no teclado, o botão "A" será pressionado no jogo.
Para pedir dica o jogador deve clicar no botão de "DICA" na tela, utilizando o mouse.
O jogador pode escolher qual letra da palavra ele pode inserir utilizando as setas para esquerda e direita para retornar ou avançar na entre as letras da palavra.
Além disso o jogo permite utilizar a tecla "backspace" , para apagar uma letra escrita por engano, as teclas "return" e "enter", para você confirmar a palavra que será enviada, e a tecla "escape" para finalizar o jogo.

<h1 align="center">Funcionamento do código</h1>
O Jogo foi desenvolvido com o unity, utilizando de scripts em c#, e aproveitando de ferramentas disponibilizadas do unity, principalmente para desenhar e pintar a tela, o programa dos botões, além do fato que toda a lista de palavras possiveis está declarada como o a lista " Word List".
o jogo tem dois scripts sendo o principal deles o "Manager.cs", que possui as funções: para escrever a palavra (SetLetter), pedir dica (Dica),"caminhar" pela palavra com as setas(são duas funções dentro de update), de poder escrever as letras pelo teclado (basicamente o Update inteiro), para confirmar a palavra e analizar a palavra enviada (Enter), para apagar uma Letra(Backspace).
E o "KeyButtons.cs", que é bem simples e só serve para pintar as letras já pressionadas de acordo com o jogo, para facilitar na visualização do problema.
No "Manager.cs", também possuem duas lista a "WordList" e a "categoria", ambas tem o mesmo tamanho, ao jogo começar um número aleatório entre 0 e o ultimo elemento da lista é escolhido e chamado de Index, em sequencia o Index é usado para pegar a palavra e sua respectiva categoria, por exemplo WordList[Index]="GOHAN" , categoria[Index]="Dragon Ball", e isso da o inicio ao jogo.
já o sistema para ler a palavra digitada é simples, a palavra escolhida no caso "GOHAN", é transformada em um array de char de tamanho =5, aonde array[0]='G',array[1]='O',array[2]='H',array[3]='A',array[4]='N', e um novo array, que chamaremos de "array2" é criado contendo a sua palavra digitada, ao apertar Enter o jogo verifica se todos os espaços do array2 estão preenchidos, senão nada acontece, caso todos os espaços do array2 estejam preenchidos, ele compara os dois arrays de acordo com seus índices, por exemplo: Você escreveu 'GOANL".
ele primeiramente verifica quais palavras você acertou, então: array[0]==array2[0], se verdade pinta azul, depois ele verifica se existe na palavra, mas em outra posição, se verdade pinta de amarelo, caso nenhum dos casos pinta de preto.
Se todos estirem corretos o jogo acaba.
Os Scripts usados descritos acima podem ser encontrado na aba Codes deste repositório do github.

<h1 align="center"> Demonstração do Jogo </h1>
<h1 align="center"> Interface Inicial </h1>
Essa imagem mostra um exemplo de como o jogo se inicia, você ainda possui todas as chances, tem um quadrado pintado de rosa, para indicar aonde vai surgir a próxima letra que você digitar, com o nome do anime escrito no topo da tela.

![Animely1](https://github.com/duduveit/Animely/assets/83624858/d2be5360-4b9c-43d9-abf7-4326c8a002e0)


<h1 align="center">Mexer seta a direita</h1>
Aqui apertamos duas vezes a seta para direita para escrever na letra na terceira posição.

![Animely2](https://github.com/duduveit/Animely/assets/83624858/411d0a87-aa23-4c55-b51a-7aa6f18e3c3c)

<h1 align="center">Mexer seta a esquerda</h1>
Aqui apertamos uma vez a seta para esquerda retornando uma posição e ficando da segunda posição

![animely3](https://github.com/duduveit/Animely/assets/83624858/463c6f52-ed73-4382-8dd5-69a37f41f1b9)

<h1 align="center">Escrever letra em espaço escolhido</h1>
Aqui escrevemos a letra desejada na segunda posição e avançamos um espaço usando a seta para a direita.

![animely4](https://github.com/duduveit/Animely/assets/83624858/d65de6b5-aba8-451d-a2cd-367ccbccfd90)

<h1 align="center">Tentar Adivinhar a Palavra</h1>
Aqui escrevemos um nome aleatório, no caso "LUCAS", o que demonstrou q tem um 'U' na palavra, mas não se encontra nesta posição, já o resto das letras não tem na palavra.

![animely5](https://github.com/duduveit/Animely/assets/83624858/635a5087-4e36-4354-864b-e7b502a3d699)

<h1 align="center">Pedir Dica</h1>
Após mais uma tentativa para acertar o lugar da letra 'U', resolvemos pedir uma dica, clicando no botão dica, o que revelou que a segunda letra é 'O', a dica só pode ser usada uma vez por jogo.

![animely6](https://github.com/duduveit/Animely/assets/83624858/3305648d-b80a-4ef5-a540-371fe990c7c5)

<h1 align="center">Acertar Palavra</h1>
Após mais duas tentativas, conseguimos acertar o nome, fazendo o jogo acabar e nossa única opção é sair do jogo utilizando o "esc" do teclado.

![animely7](https://github.com/duduveit/Animely/assets/83624858/95246acb-99fd-4d02-ba92-7fd61a2059af)

<h1 align="center">Iniciar Novo Jogo</h1>
Aqui iniciamos um novo jogo, pedimos uma dica, mas iremos perder de proposito para mostrar o que ocorre.

![animely8](https://github.com/duduveit/Animely/assets/83624858/990ae05a-dc01-4cea-9a94-c40d8e2f6d10)

<h1 align="center">Perder o jogo</h1>
Quanto suas chances acabam o jogo finaliza e você só pode sair do jogo com a tecla "esc",

![animely9](https://github.com/duduveit/Animely/assets/83624858/b599c5d8-e0d1-48b2-a584-32712ac5fc79)

<h1 align="center">Escrevendo Palavra</h1>
Aqui escrevemos uma palavra qualquer para mostrar a função backspace.

![animely10](https://github.com/duduveit/Animely/assets/83624858/2dadfa54-2b9b-40da-8708-294ebf75acdd)

<h1 align="center">Backspace</h1>
Após clicar na tecla "backspace",a letra do espaço anterior ao selecionado é deletado, e você retorna uma posição.

![animely11](https://github.com/duduveit/Animely/assets/83624858/796e7e82-d062-4802-9107-c4de8e7f1c4a)

<h1 align="center">Lista de Palavras</h1>


<table border="4", style="width:100%", align="center">
    <tr>
        <th>indice</th>
        <th>Nome</th>
        <th>Anime</th>
    </tr>
    <tr>
        <td>Eduardo Veit Ferrão</td>
        <td>32150180</td>
        <td>32150180@mackenzista.com.br</td>
    </tr>
    <tr>
        <td>Leonardo Biagiotti Beloti</td>
        <td>32160062</td>
        <td>lb.beloti@gmail.com</td>
    </tr>
    <tr>
        <td>Lucas Damasceno da Cunha Lima</td>
        <td>32132611</td>
        <td>32132611@mackenzista.com.br</td>
    </tr>
<tr>
        <td>Lucas Iudi Corregliano Gallinari</td>
        <td>32138628</td>
        <td>32138628@mackenzista.com.br</td>
    </tr>
<tr>
        <td>Yiou Wu</td>
        <td>32123213</td>
        <td>32123213@mackenzista.com.br</td>
    </tr>
</table>

</ul>



