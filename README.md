# apresentacao-bim1-2026a-deividtrindade777
apresentacao-bim1-2026a-deividtrindade777 created by GitHub Classroom

# Atividade Aula 7 - Paradigmas de Programação

## 🧠 Parte Teórica: Framework HUnit em Haskell

### O que é o HUnit?
O HUnit é uma biblioteca de testes unitários para a linguagem Haskell, inspirada na tradicional família xUnit (como o JUnit). Ele permite automatizar a verificação do código, garantindo que as funções puras do Haskell retornem exatamente o que foi planejado. A lógica base é construir asserções (*assertions*) que comparam o resultado esperado com o resultado obtido.

### Como funciona (Conceitos Principais)
A estrutura de testes no HUnit gira em torno de blocos principais:
* **Assertions (Asserções):** Funções que verificam condições. A mais comum é a `assertEqual`, que recebe uma string (nome do teste), o valor esperado e a chamada da função.
* **TestCase:** É a transformação de uma asserção em um teste executável pelo framework.
* **TestList:** Agrupa vários `TestCase` em uma lista (usando a sintaxe de colchetes do Haskell `[...]`), criando uma "suíte de testes".
* **runTestTT:** É a função executada no GHCi. Ela roda a `TestList` e imprime no terminal um resumo mostrando quantos testes rodaram e quantos falharam.

---

## 🚀 Processo de Realização e Aprendizados (Aula 7)

Durante a resolução dos exercícios desta aula, pude fazer paralelos com o que já conhecia e descobrir novas formas de pensar a lógica do código:

* **O que eu já sabia (Tuplas):** Já tinha um conhecimento prévio e prático sobre a estrutura de tuplas graças à minha experiência trabalhando com Python e o framework Django. A transição desse conceito para o Haskell foi bem tranquila.
* **Lambdas e Map:** Para ser sincero, entendi a lógica das lambdas "aos 45 do segundo tempo", mas fez todo o sentido. Elas tornam a escrita do código muito mais enxuta, principalmente quando combinadas com funções de alta ordem como o `map`.
* **Filter:** Sem dúvida, a função mais prática e fácil na minha opinião. Facilita muito aplicar uma condição sem precisar recorrer a laços de repetição ou blocos de `if/else`. A lógica fica realmente mais "pura" e declarativa.
* **Currying:** Me chamou bastante a atenção. Olhando rápido, parece que estamos chamando apenas uma função com vários parâmetros, mas descobri que, na verdade, a aplicação de cada argumento no currying retorna uma nova função. 
* **zipWith:** Eu não conhecia, mas achei uma ferramenta super funcional. O fato de ela receber duas listas e "truncar" a execução pelo tamanho da menor lista (ignorando os elementos extras da maior) previne erros e facilita muito o trabalho.
* **Funções de base (`square`):** Vi como funções simples que elevam números ao quadrado se integram perfeitamente com essas outras funções de alta ordem.

---

## 💻 Parte Prática: Exercícios e GHCi

Abaixo estão os 3 exercícios que considerei mais desafiadores na lista da Aula 7, junto com as demonstrações de erros durante o processo e a execução correta no GHCi.

### 1. Exercício: Soma com Filtro e Lambda
**Expressão:** `sum (filter (\x -> square x > 10 && square x < 30) [1, 2, 3, 4, 5, 6])`
* **Motivo da dificuldade:** Achei interessante porque mistura três coisas de uma vez: a agregação (`sum`), o filtro (`filter`) e uma função lambda aplicando duas condições lógicas simultâneas.
* **Tentativa com erro e Correção:** Ao tentar rodar a expressão direto, me deparei com o erro `Variable not in scope: square`. O GHCi não reconheceu a função porque ela não é nativa da linguagem. Para corrigir, declarei a função antes usando `let square x = x * x` e, em seguida, rodei o comando novamente, chegando ao resultado correto (9).

![Demonstração do Exercício 1](ex1_soma.gif)

### 2. Exercício: Último elemento com Filtro e squareAll
**Expressão:** `last (filter (>10) (squareAll [2, 3, 4]))`
* **Motivo da dificuldade:** Achei muito bom para consolidar o conceito de currying no `(>10)` sendo passado para o `filter`, além de mostrar como encadear o resultado de uma função direto na outra usando o `last` e o `map`.
* **Tentativa com erro e Correção:** Tive um erro de escopo igual ao do primeiro exercício: `Variable not in scope: squareAll`. Para o código rodar, precisei primeiro "ensinar" ao GHCi o que era o `squareAll` usando o `map` (fiz um `let squareAll = map (^2)`). Depois de aplicar isso, rodei a expressão original e ele filtrou e pegou o último elemento corretamente (16).

![Demonstração do Exercício 2](ex2_filter_map.gif)

### 3. Exercício: Filtro em Lista de Tuplas
**Expressão:** `filter (\(_,age) -> age > 60) [("Fulano", 32),("Beltrano", 64)]`
* **Motivo da dificuldade:** Queria testar a forma como o Haskell faz *pattern matching* (desestruturação) de tuplas direto nos parâmetros da função lambda.
* **Tentativa com erro e Correção:** Ao digitar a lambda esquecendo os parênteses em volta da tupla (escrevendo `\_,age -> ...`), o Haskell não entende a desestruturação e lança um *parse error*. A sintaxe exige estritamente os parênteses `\(_,age)` para separar o que é o elemento da tupla ignorado (`_`) e a variável que queremos usar (`age`). Corrigindo isso, o filtro retorna o Beltrano corretamente.

![Demonstração do Exercício 3](ex3_tuplas.gif)

---

## 📚 Fontes Consultadas
* **Documentação Oficial (Hackage):** [HUnit: A unit testing framework for Haskell](https://hackage.haskell.org/package/HUnit)
* **Guia de Usuário (Haskell Wiki):** [HUnit 1.0 User's Guide](https://wiki.haskell.org/HUnit_1.0_User%27s_Guide)