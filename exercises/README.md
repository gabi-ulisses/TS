**Exercícios**
_Linguagem TypeScript_

Leia o tutorial TypeScript for JavaScript Programmers
(https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes.html). Depois, realize os
exercícios.

**Preparação do ambiente**

Execute os comandos a seguir.

```
$ mkdir exercicios
$ cd exercicios
$ npm install typescript --save-dev
$ npm install ts-node --save-dev
$ npx tsc --init
```
Dentro desta pasta _exercicios_ , salve cada exercício em um arquivo separado com nomes como
_exercicio1a.ts_ , _exercicio3b.ts_ etc.

Para executar seu programa, faça:

$ npx ts-node _seu-programa.ts_

**Entrega**

Quando terminar, crie um arquivo ZIP contendo a pasta _exercicios_ e entregue-o pelo Moodle.

Lembre-se de remover a pasta _node_modules_ antes de criar o arquivo ZIP. Essa pasta não é
necessária reduzirá muito o tamanho do arquivo.

**Exercício 1**

A linguagem TypeScript infere o tipo de uma variável a partir do valor atribuído a ela. Veja este
exemplo:

_let preco = 3500;
let produto = "Notebook";
let disponivel = true;_

Neste caso, temos três variáveis: uma contém um número inteiro, uma contém um texto e uma
contém um valor booleano.

a) Salve esse trecho de código em um arquivo chamado _exercicio1.ts_. Em seguida, tente reatribuir
cada variável com um valor de tipo diferente e observe os erros gerados pelo compilador.


b) Converta o código para TypeScript, adicionando anotações de tipo explícitas em todas as
variáveis. Tente alterar os valores novamente e observer os erros gerados pelo compilador.

**Exercício 2**

Declare uma interface _Produto_ com os campos _nome_ ( _string_ ), _preco_ ( _number_ ) e _emEstoque_
( _boolean_ ).

a) Crie um objeto que satisfaça essa interface e exiba seus dados no console.

b) Tente criar um objeto do tipo _Produto_ omitindo um dos campos obrigatórios ou adicionando um
campo inexistente na interface. Observe e explique o erro relatado pelo compilador.

c) Crie uma classe _ItemCarrinho_ que implemente a interface _Produto_. O construtor deve receber os
três campos como parâmetros. Instancie um objeto e exiba seus dados.

**Exercício 3**

a) Escreva uma função _calcularDesconto_ que receba um preço ( _number_ ) e um percentual de
desconto ( _number_ ) e retorne o valor final com desconto ( _number_ ). Anote os tipos dos parâmetros e
do retorno.

b) Escreva uma função _apresentar_ que receba um objeto do tipo _Produto_ (interface do exercício
anterior) e retorne _void_ , exibindo no console uma frase formatada com os dados do produto.

**Exercício 4**

Ao realizar este exercício, consulte:
https://www.typescriptlang.org/docs/handbook/2/everyday-types.html

a) Escreva uma função _exibirId_ que aceite um parâmetro _id_ do tipo _number | string_ e exiba no
_console_ a mensagem _`Recebido ID: ${id}`_. Tente chamar a função algumas vezes, passando como
parâmetro os valores 2, _"abc"_ , _true_ e _null_. Faça uma chamada, execute o arquivo e depois tente
outra. Uma de cada vez.

b) Declare um tipo _StatusPedido_ como _union_ de literais: _"pendente"_ , _"aprovado"_ , _"cancelado"_.
Escreva uma função _processarPedido_ que receba um parâmetro desse tipo e exiba uma mensagem
correspondente a cada _status_. Tente chamar a função com um valor fora do tipo e observe o erro.

**Exercício 5**

A linguagem TypeScript usa tipagem estrutural: dois tipos são compatíveis se tiverem a mesma
forma ( _shape_ ), independentemente dos nomes.

a) Declare a interface _Ponto_ com campos _x: number_ e _y: number_. Escreva uma função
_distanciaOrigem_ que receba um _Ponto_ e retorne a distância ao ponto _(0, 0)_. Chame a função


passando um objeto literal com os campos x e y — sem declarar explicitamente que ele é do tipo
_Ponto_ — e verifique que o código compila normalmente.

b) Crie um objeto com os campos _x, y_ e _label_ ( _string_ extra). Passe-o para _distanciaOrigem_ e
explique por que o TypeScript aceita esse objeto mesmo tendo um campo a mais.

c) Crie um objeto com apenas o campo _x_. Tente passá-lo para _distanciaOrigem_ e explique o erro.


