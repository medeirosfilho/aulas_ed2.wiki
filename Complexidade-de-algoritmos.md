## Algoritmos

Ao trabalhar com algoritmos, é comum que se encontre problemas ou gargalos de eficiência à medida que ele escala em tamanho ou complexidade. Entender a complexidade do algoritmo que se está criando ou aplicando é fundamental para planejar o trabalho com qualidade e estabilidade.

O primeiro passo para entender complexidade é ter uma noção clara do que é um algoritmo! Na ciência da computação, algoritmos são processos computacionais bem definidos que podem receber uma entrada, processá-la e produzir um ou mais valores como saída.

Como podemos perceber, existem diversos problemas que podem ser resolvidos utilizando algoritmos. Não existe uma "bala de prata" para resolvê-los de maneiras eficiente. Porém existem categorias nas quais os problemas e seus subproblemas podem ser classificados. Abstraindo o problema, podemos identificar a sua categoria e aplicar técnicas específicas conhecidas para resolvê-los da maneira mais eficiente.

Algumas das principais categorias/técnicas são:
- Greedy Algorithms
- Dynamic Programming
- Divide and conquer
- Backtracking
- Search and Sorting

Existem também Estrutura de Dados que são utilizados nessas e outras técnicas para ajudar na eficiência desses algoritmos. Como por exemplo: (Grafos, Árvores, Heaps, Tabelas Hash, Pilhas e Filas) **Você precisa saber utilizá-las!**

Um dos pricipais livros sobre a temática é o Algortimos, do Cormen et al.

![](https://i.zst.com.br/thumbs/12/e/2d/14195558.jpg)


### Eficiência dos algoritmos

Complexidade de Algoritmos analisa um algoritmo em "nível de idealização/definição"— isto é, ignorando qualquer implementação de linguagens específicas ou hardware. Nós queremos comparar algoritmos em termos do que eles são: Ideias de como algo é computado.

Comparar o tempo que algoritmos levam para executar em milissegundos não são parâmetros para dizer que um algoritmo é melhor que o outro.

É possível que códigos mal escritos em Golang rodem muito mais rápido (até certo ponto) do que o mesmo código escrito em C# ou Java.

Vamos analisar duas soluções para o famoso problema Two Sum, que verifica se existem 2 números cuja soma resulte na entrada específica (alvo) e retorna as posições dos números encontrados:

Segue o exemplo 1 na linguagem Go:
```
func twoSum(nums []int, target int) (index1, index2 int) {
	for index1, _ := range nums {
		for index2, _ := range nums {
			if nums[index1]+nums[index2] == target {
				return index1, index2
			}
		}
	}
	return -1, -1
}
```

E o exemplo 2 na linguagem Kotlin:
```
fun twoSum(nums: IntArray, target: Int): Pair<Int, Int> {
    val seen = hashMapOf<Int, Int>()

    nums.forEachIndexed { index, value ->
        if (seen.contains(target - value)) {
            return Pair(seen[target - value]!!, index)
        }
        seen.put(value, index)
    }

    return Pair(-1, -1)

}
```




Fontes: 
https://www.iugu.com/iugu4devs/blog/analise-complexidade-algoritmos