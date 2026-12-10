# Variação de Preços — Algoritmo em Pseudocódigo

Algoritmo que processa **3 produtos** (Café, Arroz e Feijão), lê o preço de setembro e de outubro de cada um, calcula a **variação percentual** e classifica a situação.

Experiência Prática 1 de **Algoritmo e Pensamento Computacional** (1º semestre de ADS, UNICID, 2026).

## Regra de negócio

Para cada produto:

```
variacao = ((precoOutubro - precoSetembro) / precoSetembro) * 100
```

Classificação:

| Variação | Situação |
|---|---|
| maior que 15% | AUMENTO ABUSIVO |
| maior que 0% | AUMENTO |
| menor que 0% | QUEDA |
| igual a 0% | ESTÁVEL |

O relatório final exibe, para cada produto: nome, preço anterior, preço atual, percentual de variação e classificação.

## Variáveis

- `nomeProduto` (Caractere) — ex.: Café, Arroz, Feijão
- `precoSetembro` (Real) — preço com casas decimais
- `precoOutubro` (Real)
- `variacao` (Real) — percentual calculado
- `situacao` (Caractere) — "AUMENTO ABUSIVO", "AUMENTO", "QUEDA" ou "ESTÁVEL"
- `i` (Inteiro) — contador do laço de 1 a 3

## Por que esses tipos?

- **Real** para preços e variação: valores monetários têm centavos; usar inteiro truncaria os centavos e geraria cálculos errados.
- **Caractere** para nome e classificação: são textos.
- **Inteiro** para o contador do laço.

## Pseudocódigo (resumo)

```
para i de 1 até 3 faça
    escreva("Digite o nome do produto: ")
    leia(nomeProduto)
    escreva("Digite o preço em setembro (R$): ")
    leia(precoSetembro)
    escreva("Digite o preço em outubro (R$): ")
    leia(precoOutubro)

    variacao <- ((precoOutubro - precoSetembro) / precoSetembro) * 100

    se variacao > 15 então
        situacao <- "AUMENTO ABUSIVO"
    senão se variacao > 0 então
        situacao <- "AUMENTO"
    senão se variacao < 0 então
        situacao <- "QUEDA"
    senão
        situacao <- "ESTÁVEL"
    fimse

    escreva("--- RELATÓRIO DE VARIAÇÃO DE PREÇO ---")
    escreva("Produto: ", nomeProduto)
    escreva("Preço Anterior (Setembro): R$ ", precoSetembro)
    escreva("Preço Atual (Outubro): R$ ", precoOutubro)
    escreva("Variação (%): ", variacao, "%")
    escreva("Situação: ", situacao)
fimpara
```

## O que eu aprendi

- Transformar um problema do dia a dia em passos lógicos (algoritmo)
- Declarar variáveis com os tipos corretos para cada dado
- Usar laços de repetição e estruturas condicionais sem ambiguidade
- Representar algoritmos também em fluxograma — próximo passo: praticar mais sintaxe de programação e ferramentas como draw.io / diagrams.net
