# Linguagem C

Exercícios em C resolvidos na disciplina **Programação de Computadores e Algoritmos** do curso de Engenharia da Computação da EST/UEA.

O repositório reúne as listas de exercícios do semestre, organizadas por assunto e na ordem em que o conteúdo foi visto: dos comandos básicos de entrada e saída até ponteiros e alocação dinâmica de memória. Cada pasta traz o PDF da lista original junto com as soluções.

![C](https://img.shields.io/badge/linguagem-C-00599C?logo=c&logoColor=white)
![Exercícios](https://img.shields.io/badge/exerc%C3%ADcios-113-blue)
![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-green)

## Conteúdo

| # | Assunto | Pasta | O que é praticado |
|---|---------|-------|-------------------|
| 1 | Comandos básicos | [`Comandos-basicos`](Comandos-basicos) | `printf`/`scanf`, tipos de dados, operadores aritméticos, biblioteca `math.h` |
| 2 | Estruturas de controle e repetição | [`Estruturas-de-controle-e-repeticao`](Estruturas-de-controle-e-repeticao) | `if`/`else`, `switch`, `for`, `while`, `do-while` |
| 3 | Modularização | [`Modularizacao`](Modularizacao) | Funções, parâmetros, retorno, recursão |
| 4 | Vetores e matrizes | [`Vetores-e-Matrizes`](Vetores-e-Matrizes) | Arrays uni e bidimensionais, ordenação, operações com matrizes |
| 5 | Strings | [`Strings`](Strings) | Manipulação de caracteres, `string.h`, integração de arrays e funções |
| 6 | Ponteiros | [`Ponteiros`](Ponteiros) | Aritmética de ponteiros, passagem por referência, `malloc`/`free` |

### Detalhamento das listas

<details>
<summary><b>1. Comandos básicos</b></summary>

- **`comandos-basicos/`**: soma de dois números, média, conversor, área do círculo, dobro da área do quadrado, operações aritméticas, peso ideal e cálculo de salário.
- **`biblioteca-math/`**: 16 exercícios com funções da `math.h`, entre eles troco mínimo em máquina de vendas, separação de mantissa e expoente (`frexp`) e separação das partes inteira e fracionária (`modf`).
- **`transformaLetra.c`**: converte uma letra minúscula em maiúscula usando a tabela ASCII.
</details>

<details>
<summary><b>2. Estruturas de controle e repetição</b></summary>

- **`estruturas-de-controle/`**: 10 exercícios de decisão.
- **`estruturas-de-repeticao/`**: 10 exercícios de laços, como números perfeitos, decaimento de material radioativo e busca de valores que satisfazem uma expressão.
- **`estruturas-de-controle-e-repeticao/`** (partes 1, 2 e 3): listas integradoras, incluindo primos gêmeos e números de Harshad.
</details>

<details>
<summary><b>3. Modularização</b></summary>

- **`Lista-de-modularizacao-1/`**: maior valor entre dois números, recomendação de tipo de parto, números perfeitos, fatorial e sequência de Fibonacci.
- **`lista-modularizacao-2/`**: contagem de dígitos em um número, verificações entre inteiros e conversão entre binário e decimal.
</details>

<details>
<summary><b>4. Vetores e matrizes</b></summary>

- **`Vetores/`**: sequência invertida, filtro de pares, fatorial dos elementos, análise de dado viciado, produto escalar e ordenação por *Selection Sort*.
- **`Matrizes/`**: soma de matrizes (3×5 e n×n), multiplicação por escalar, busca de valor, diagonais, quadrado mágico, custo de itinerários e multiplicação de matrizes.
</details>

<details>
<summary><b>5. Strings</b></summary>

- **`Lista-Strings/`**: funções de manipulação de strings, separação de data no formato `DD/MM/AAAA`, menu de operações, Cifra de César e verificação de palíndromo.
- **`Lista-Array-Modularizacao-Strings/`**: lista integradora com análise de palavras em textos, sistema de votação eletrônica e validador de palíndromos.
</details>

<details>
<summary><b>6. Ponteiros</b></summary>

- **`Lista-de-Ponteiros-1/`**: percorrer vetores por endereço, busca com retorno de ponteiro, função `troca`, soma de arrays e contagem de caracteres em strings.
- **`Ponteiros-2/`**: média e desvio padrão de uma turma com vetor alocado dinamicamente.
- **`Ponteiros-3/`**: alocação dinâmica de vetores e matrizes, maior e menor valor e soma de matrizes M×N.
</details>

## Estrutura do repositório

```
Linguagem-C/
├── Comandos-basicos/
│   ├── biblioteca-math/
│   └── comandos-basicos/
├── Estruturas-de-controle-e-repeticao/
│   ├── estruturas-de-controle/
│   ├── estruturas-de-repeticao/
│   ├── estruturas-de-controle-e-repeticao/
│   ├── estruturas-de-controle-e-repeticao-2/
│   └── estruturas-de-controle-e-repeticao-3/
├── Modularizacao/
│   ├── Lista-de-modularizacao-1/
│   └── lista-modularizacao-2/
├── Vetores-e-Matrizes/
│   ├── Vetores/
│   └── Matrizes/
├── Strings/
│   ├── Lista-Strings/
│   └── Lista-Array-Modularizacao-Strings/
└── Ponteiros/
    ├── Lista-de-Ponteiros-1/
    ├── Ponteiros-2/
    └── Ponteiros-3/
```

Os arquivos seguem o padrão `qN.c`, em que `N` é o número da questão na lista. O enunciado está no PDF da mesma pasta e, na maioria dos arquivos, também aparece como comentário no início do código.

## Como compilar e executar

É preciso ter um compilador C instalado, como o [GCC](https://gcc.gnu.org/).

```bash
# clonar o repositório
git clone https://github.com/grazielaralph/Linguagem-C.git
cd Linguagem-C

# compilar um exercício (o -lm é necessário para os que usam math.h)
gcc "Vetores-e-Matrizes/Vetores/q1.c" -o programa -lm

# executar
./programa        # Linux/macOS
programa.exe      # Windows
```

> Alguns nomes de arquivo têm parênteses, como `q1(13).c`. Coloque o caminho entre aspas para que o terminal não interprete os parênteses.

### No VS Code

O repositório já inclui uma configuração em `.vscode/tasks.json`. Com a extensão C/C++ instalada, abra o arquivo `.c` desejado e use **Ctrl+Shift+B** para compilar o arquivo ativo.

## Tecnologias

- Linguagem C
- GCC
- Visual Studio Code

## Autora

**Graziela da Costa Ralph**, graduanda em Engenharia da Computação na Escola Superior de Tecnologia da Universidade do Estado do Amazonas (EST/UEA).

[![GitHub](https://img.shields.io/badge/GitHub-grazielaralph-181717?logo=github)](https://github.com/grazielaralph)

## Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.
