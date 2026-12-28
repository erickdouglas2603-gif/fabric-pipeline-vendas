# Pipeline de dados fim a fim no Microsoft Fabric

Leva os dados de vendas da AdventureWorksLT de um banco transacional no Azure SQL até um modelo estrela pronto para análise no Power BI.

```mermaid
flowchart LR
    A[(Azure SQL<br/>AdventureWorksLT)] -->|ForEach + Copiar dados| B[raw<br/>10 CSVs]
    B --> C[Bronze<br/>10 tabelas Delta]
    C --> D[Silver<br/>6 tabelas]
    D --> E[Gold<br/>modelo estrela]
    E --> F[Modelo semântico<br/>Direct Lake]
    F --> G[Power BI]
```

## Relatório

![Relatório de vendas no Power BI com total de vendas, pedidos, ticket médio, vendas por mês, categorias e clientes](imagens/relatorio.png)

Medidas do modelo semântico:

```dax
Total Vendas = SUM(factsales[LineTotal])
Qtd Pedidos = DISTINCTCOUNT(factsales[SalesOrderID])
Ticket Medio = DIVIDE([Total Vendas], [Qtd Pedidos])
```

A variação mensal não tem significado de negócio, porque as datas são simuladas.

## Execução

Execução completa em cerca de 8 minutos e meio, em uma capacidade F2:

![Pipeline executado com êxito: ForEach e os três notebooks em sequência](imagens/pipeline.png)

## Camadas

| Camada | O que acontece |
|---|---|
| Raw | Um pipeline parametrizado copia 10 tabelas do esquema `SalesLT` para CSV |
| Bronze | Cada CSV vira uma tabela Delta, com data de ingestão e arquivo de origem |
| Silver | Ficam as 6 tabelas do assunto vendas, só com as colunas usadas na análise |
| Gold | `factSales` (uma linha por item de pedido), `dimCustomer`, `dimProduct` e `dimDate` |

Modelo estrela no modelo semântico, com a fato no lado "muitos" dos três relacionamentos:

![Modelo estrela: factsales ligada a dimcustomer, dimproduct e dimdate](imagens/modelo.png)

## Qualidade de dados

Os notebooks terminam com uma conferência que imprime `OK` ou `ERRO`:

- **Silver:** mesma quantidade de linhas da bronze em cada tabela
- **Gold:** mesmas linhas e mesmo total de vendas da silver
- **Gold:** todo item de venda tem cliente e produto, e toda data existe na `dimDate`

As conferências avisam, mas não interrompem a carga.

## Decisões

- **Uma linha por cliente na `dimCustomer`.** Há clientes com mais de um endereço. Juntar todos repetiria o cliente e duplicaria vendas na fato, então fica o endereço principal ("Main Office").
- **Clientes sem endereço continuam na dimensão**, por isso o `left join`.
- **Vendas somadas por `LineTotal`.** `SubTotal` e `TotalDue` são do pedido inteiro e se repetem em cada item.
- **Direct Lake.** O Power BI lê as tabelas Delta direto do OneLake, sem importar uma cópia.

## Como executar

1. Crie um Azure SQL Database com os dados de exemplo (AdventureWorksLT).
2. No Fabric, crie os Lakehouses `bronze`, `silver` e `gold`, com esquemas habilitados.
3. Monte o pipeline conforme [pipeline/README.md](pipeline/README.md).
4. Importe os notebooks da pasta `notebooks` e adicione em cada um os Lakehouses indicados na primeira célula.
5. Execute o pipeline.

## Limitações

- As datas dos pedidos são **simuladas**: a base de exemplo tem uma única data, então a silver sorteia datas para permitir análise no tempo.
- A carga é completa a cada execução, não incremental.

## Créditos

Projeto prático da pós-graduação em Engenharia de Dados e Inteligência Artificial (Anhanguera), adaptado do material da disciplina do professor Sidney Cirqueira.
