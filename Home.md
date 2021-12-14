**As ideias sobre jogo Dungeons and Dragons**

Primeiro passo definir informação básica do protagonista.

![](https://i.imgur.com/31w64er.png)

Definir se deve ser aprovado na alfândega, definir função weapon shop, definir função de store, definir função do esqueleto e definir função do bruxa.

![](https://i.imgur.com/HpsEtYX.png)

Segundo passo 



**As ideias sobre jogo 2048**

  A operação principal é deslizar para cima, para baixo, para a esquerda e para a direita, e os números são armazenados apenas em um vetor bidimensional 2 x 2.  A parte pública da categoria de jogo inclui principalmente deslizar, imprimir, julgar se o jogo acabou e obter a função do operador, enquanto a parte privada é principalmente a função de deslizamento para cima, para baixo, esquerda e direita e a função de julgamento. Além disso, um vetor 2 x 2 padrão é declarado (podemos passar a função resize é modificada).
![](https://i.imgur.com/xtc1Nd0.png)

  Na verdade, é uma travessia de um bivetor (dois for ciclo). A parte um pouco mais complicada é a saída de “|” “_”.

**Implementação de função slide na parte pública.**

![](https://i.imgur.com/7ZiTqZS.png)
![](https://i.imgur.com/hqWBygd.png)

  Na verdade, é uma estrutura de switch simples, a partida de entrada do usuário digitar, transferir diferentes funções, deslizar a case e tem uma estrutura do while, a razão é que as quatro funções deslizantes da parte privada podem deslizar apenas uma vez no quadro, por exemplo, 4-0-0-0, deslizar para a direita só aparece 0-4-0-0, então usar do-while para transferir a função de deslizar para a direita várias vezes.

A realização de função judgeOver

  A ideia é simplesmente atravessar, aparece 2048, o jogo acabou, e aí está 0, o jogo não acabou.  Mas há outra situação em que o tabuleiro está cheio, mas ainda pode deslizar. Nesse caso, crie um tabuleiro de cópia e deslize-o para cima e para baixo. Se houver um espaço vazio, o jogo não acaba.


**Implementação de função deslizante privada**

![](https://i.imgur.com/Z5ecM1w.png)

  Aqui é muito simples, são duas travessias, um movimento e uma fusão.

Pesquisa feito por Simão Zhu: Conditional Statements,Introduction to Variables e logical operators, desenvolvimento feito por Pedro Xu: Ideia, desenvolvimento, depuração feito por Simão Zhu.


