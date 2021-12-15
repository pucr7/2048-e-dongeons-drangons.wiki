Aqui mostra o início do jogo

![](https://i.imgur.com/XQbWqY8.png)


**As ideias sobre jogo Dungeons and Dragons**

Definir informação básica do protagonista.

![](https://i.imgur.com/31w64er.png)

Definir se deve ser aprovado na alfândega, definir função weapon shop, definir função de store, definir função do esqueleto e definir função do bruxa.

![](https://i.imgur.com/HpsEtYX.png)

Usa int main(), dentro do int main() usa símbolo de saída cout para mostrar o texto.

![](https://i.imgur.com/qWFoIwV.png)

Aqui cria int VILLAGE para definir itens de seleção.

![](https://i.imgur.com/N7H9SHC.png)

Neste imagem representa código dos itens de seleção, que aqui usa while e dentro do while usa if para julgar as ações.

![](https://i.imgur.com/vFSM3n4.png)

Neste caso usa switch que uma instrução switch permite testar quando uma variável é igual a vários valores. Cada valor é chamado de caso, e a variável sendo testada será verificada para cada caso de switch.

![](https://i.imgur.com/AuTb9Cg.png)

Aqui usa outra vez switch, dentro disto esta calcular se tem dinheiro suficiente comprar coisas.

![](https://i.imgur.com/X8DMVTX.png)

Depois de entrar no weaponshop, quando introduzir número 7 vai voltar main()função principal.

![](https://i.imgur.com/jKJoK6x.png)

As Configurações do void store() e do weaponshop() são igual, pode se referir a leitura.

void store:

![](https://i.imgur.com/H27go3F.png)

void weaponshop:

![](https://i.imgur.com/AKCIzxT.png)

Aqui esta primeiro funções de batalha, usar ponteiros para tratar, para evitar corrupção de memória.

![](https://i.imgur.com/Aaqrs7f.png)

Neta imagem mostra fórmula de cálculo de ataque, matar = poder de ataque * 2 poder de defesa, os jogadores podem escolher atacar e escapar de cada rodada.

![](https://i.imgur.com/WSEmznW.png)

Aqui a imagem mostra segunda funções de batalha que configurações é igual do primeiro batalha.

![](https://i.imgur.com/BTRxkO8.png)
 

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

![](https://i.imgur.com/gsGNENh.png)

  Aqui é muito simples, são duas travessias, um movimento e uma fusão.

Pesquisa feito por Simão Zhu: Conditional Statements,Introduction to Variables e logical operators, desenvolvimento feito por Pedro Xu: Ideia, desenvolvimento, depuração feito por Simão Zhu.


