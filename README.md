# Lista2_alg — exercícios de Algoritmos I

Lista 2 de exercícios da faculdade: um diretório numerado por exercício, cada
um com seu `prog_N.c` (e o `.exe` compilado). São 13 programas, dos exercícios
19 ao 38 (os pares 19–24, 26, 28, 30, 32, 34, 36, 38).

## Temas

- **19** — quatro operações entre dois inteiros, com cuidado para divisão por zero;
- **20/21** — média simples de 3 notas e média ponderada com pesos;
- **22** — parte inteira, parte fracionária e arredondamento (`modf`, `round`);
- **23** — arquivo vazio (exercício nunca feito);
- **24** — tabuada;
- **26/28/32** — geometria: volume da esfera, tinta para um tanque cilíndrico
  (litros, latas de 5 L e custo) e áreas de triângulo, quadrado, círculo,
  trapézio e retângulo;
- **30/34** — salário em salários mínimos e aumento percentual;
- **36** — distância e combustível gasto numa viagem;
- **38** — maior de três números e comparações com operador ternário.

Todos são programas de console simples, com `scanf`, validação de entrada e
`system("pause")` no final.

## Como compilar/rodar

Console Windows (`windows.h`, `SetConsoleOutputCP(CP_UTF8)`); os exercícios
geométricos usam `math.h` (linkar com `-lm` fora do Windows):

```bash
gcc 19/prog_19.c -o 19/prog_19 && ./19/prog_19.exe
gcc 22/prog_22.c -o 22/prog_22 -lm
```