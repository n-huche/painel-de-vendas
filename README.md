# Painel de vendas no Excel

Painel de vendas de uma pequena loja de roupas, feito no Excel para a Web a partir de oito meses de vendas (janeiro a agosto): 803 pedidos e 1.196 itens.

> Os dados são **fictícios**, gerados para o projeto. Servem para demonstrar a técnica, não descrevem uma loja real.

![Painel de vendas](screenshots/painel.png)

## Perguntas e respostas

| Pergunta | Resposta |
| --- | --- |
| Quanto a loja faturou em cada mês? | R$ 107.311,00 no período. Maio foi o melhor mês (R$ 19.138,70, Dia das Mães) e agosto, o pior (R$ 9.693,60). |
| Quais produtos mais vendem? E quais quase não vendem? | A camiseta básica lidera em peças (134), mas calças é a categoria que mais fatura (R$ 24.109,00). Saia midi plissada (1 peça) e colete de tricô (2) quase não saem. |
| Quanto se gasta, em média, por compra? | Ticket médio de R$ 133,64, variando de R$ 122,12 (fevereiro) a R$ 143,96 (junho). |
| Como as clientes pagam? | Pix 45%, cartão de crédito 30%, cartão de débito 15% e dinheiro 10%. |

## Como foi feito

- Três tabelas do Excel (`Pedidos`, `Itens` e `Produtos`) relacionadas com fórmulas: `PROCX` para buscar dados de outra tabela e `SOMASES` para somar.
- Ticket médio calculado **por pedido**, e não por item. Por item, daria R$ 89,73, porque uma compra com vários produtos contaria várias vezes.
- Quatro tabelas dinâmicas com gráficos, segmentação por categoria no faturamento e por mês no ranking.
- Formatação condicional para destacar os produtos de baixa saída.

## Arquivos

| Arquivo | Conteúdo |
| --- | --- |
| [`data/vendas_inicial.xlsx`](data/vendas_inicial.xlsx) | Dados de partida, sem nenhuma análise |
| [`data/vendas_painel.xlsx`](data/vendas_painel.xlsx) | Pasta de trabalho final, com o painel |
| [`screenshots/`](screenshots/) | Capturas do painel e das tabelas |

## Limitações

- Sem custo dos produtos, o painel mostra faturamento, e não lucro.
- O preço é fixo no período, sem descontos nem trocas.
- Oito meses não fecham um ano, então a sazonalidade fica só sugerida.
