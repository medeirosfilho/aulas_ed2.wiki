## Árvore 2 3

Como implementar uma tabela de símbolos em uma BST de modo que a árvore permaneça aproximadamente balanceada  (ou seja, tenha altura próxima de lg N, sendo N o número de nós)  qualquer que seja a sequência de buscas e inserções aplicada à árvore?  

Resposta: através da árvovre 2-3 e rubro-negra 

Em ciência da computação , uma árvore 2–3 é uma estrutura de dados em árvore, onde cada nó com filhos ( nó interno ) tem dois filhos (2 nós) e um elemento de dados ou três filhos (3 nós) e dois elementos de dados. Uma árvore 2–3 é uma árvore B de ordem 3. Os nós do lado de fora da árvore ( nós folha) não têm filhos e têm um ou dois elementos de dados. Árvore 2–3 árvores foram inventadas por John Hopcroft em 1970.

### Definições

* Dizemos que um nó interno é de 2 nós se tiver um elemento de dados e dois filhos.
* Dizemos que um nó interno é de 3 nós se tiver dois elementos de dados e três filhos.
* Um nó de 4 , com três elementos de dados, pode ser criado temporariamente durante a manipulação da árvore, mas nunca é armazenado persistentemente na árvore.

Dizemos que T é uma árvore 2–3 se e somente se uma das seguintes afirmações é válida:

T está vazio. Em outras palavras, T não possui nenhum nó.
T é um nó de 2 com elemento de dados a . Se T tem filho esquerdo p e filho direito q , então
p e q são 2–3 árvores da mesma altura ;
a é maior que cada elemento em p ; e
a é menor que cada elemento de dados em q .
T é um nó de 3 com elementos de dados a e b , onde a < b . Se T tem filho esquerdo p , filho do meio q e filho direito r , então
p , q , e r são 2–3 árvores de altura igual;
a é maior que cada elemento de dados em p e menor que cada elemento de dados em q ; e
b é maior que cada elemento de dados em q e menor que cada elemento de dados em r .






