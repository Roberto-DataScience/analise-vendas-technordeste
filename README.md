# Análise de Vendas — TechNordeste

Análise das vendas do 1º semestre de 2026 de uma loja online de eletrônicos do Nordeste, feita com **SQL (SQLite)**.

> Os dados são fictícios, gerados para fins de estudo.

## 🎯 Contexto

A gestora da TechNordeste pediu um diagnóstico das vendas do semestre para planejar o 2º semestre:
como estamos indo, o que vende mais, o que dá lucro, onde estão os problemas e quem são os melhores clientes.

## 🗄️ Base de dados

| Tabela | Descrição |
|---|---|
| `clientes` | 60 clientes: cidade, estado, data de cadastro e canal de aquisição |
| `produtos` | 15 produtos: categoria, preço de tabela e custo |
| `pedidos` | 420 pedidos (jan–jun/2026): quantidade, preço pago e status |

**Regra de negócio:** faturamento, lucro e ticket médio consideram apenas pedidos com status `Entregue`.

## 📊 Principais achados

1. **Visão geral:** R$ 275.885,73 faturados em 385 pedidos entregues, com ticket médio de R$ 716,59. 8,33% dos pedidos não geraram receita (cancelados ou devolvidos).
2. 2. **Sazonalidade:** maio foi o melhor mês (91 pedidos e R$ 54.885,64), mas teve o **menor ticket médio** (R$ 603,14). A análise por categoria confirmou o motivo: no Dia das Mães, as vendas de Áudio mais que dobraram, enquanto Computadores tiveram o pior mês do semestre. Fevereiro foi o mês mais fraco.
3. **Faturar mais ≠ lucrar mais:** Computadores lideram o faturamento (R$ 106.622,95), mas têm a menor margem (17,33%). Periféricos faturam menos da metade e geram o **maior lucro** (R$ 24.144,15).
4. **Alerta de cancelamento:** o Headset Gamer tem **31,82%** de pedidos cancelados, quase 3 vezes o 2º colocado.
5. **Geografia:** a Bahia lidera o faturamento, mas Sergipe surpreende em 3º lugar com apenas 8 clientes, concentrado em poucos compradores.
6. **Canais:** o Google traz o maior faturamento (por volume de pedidos), enquanto o Instagram traz o maior ticket médio (R$ 827,30).
7. **Clientes inativos:** 8 dos 60 clientes cadastrados (13,3%) nunca fizeram um pedido.
8. **Concentração:** apenas 7 clientes VIP (13,5% dos compradores) respondem por **37,48%** do faturamento.
9. **Concentração no catálogo:** 5 dos 15 produtos (os computadores e monitores) geram 66,52% do faturamento.

## 💡 Recomendações

- Estimular a **venda casada** de periféricos e acessórios junto com computadores, para aumentar a margem.
- **Investigar os cancelamentos** do Headset Gamer (estoque, prazo de entrega, descrição ou preço).
- Criar um **programa de fidelidade** para os clientes VIP e ações para converter clientes Ocasionais.
- Fazer uma **campanha de reativação** (ex.: cupom de primeira compra) para os clientes que nunca compraram.
- Planejar estoque e campanhas para **maio**, o mês de maior volume.

## 🛠️ Técnicas de SQL utilizadas

`JOIN` · `GROUP BY` · funções de agregação · subconsultas · `NOT IN` · CTEs (`WITH`) · `CASE WHEN` · `SUM(CASE WHEN ...)` para contagens condicionais · `COUNT(DISTINCT ...)` · tratamento de divisão inteira

## 📁 Estrutura do projeto

```
├── dados/
│   └── criar_banco.sql    # cria e popula o banco
├── consultas/
│   └── analise.sql        # perguntas de negócio, consultas e achados
└── README.md
```

## ▶️ Como reproduzir

1. Abra o [SQLite Online](https://sqliteonline.com/) (ou qualquer cliente SQLite).
2. Execute o script `dados/criar_banco.sql`.
3. Execute as consultas de `consultas/analise.sql`.

## 👤 Autor

**Pedro Roberto Menezes da Silva**, estudante de Análise de Dados.
[GitHub](https://github.com/Roberto-DataScience)