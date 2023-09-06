**Arquitetura de software do projeto:** Arquitetura em três camadas MVC 

_Opção escolhida porque é a arquitetura que mais se encaixa na descrição do projeto, desde que, na mesma as camadas se preocupam com a divisão da estrutura modelo (Model), visão (View) e controlador (Controller), visando definir o funcionamento das interações das partes do sistema e da camada de apresentação._

_Na nossa aplicação o jogador usa o controlador para inserir as letras para formar as palavras do jogo, em seguida, os dados de entrada são processados pelo modelo e então atualizados, por fim, mostrados como saída para o jogador pela camada de visão. O processo fica nesse ciclo até o fim do jogo e recomeça assim que o jogador desejar jogar novamente._