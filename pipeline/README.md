# Pipeline de ingestão

Configuração usada no pipeline do Fabric.

**Parâmetro** `tabelas` (matriz):

```json
["Address","Customer","CustomerAddress","Product","ProductCategory","ProductDescription","ProductModel","ProductModelProductDescription","SalesOrderDetail","SalesOrderHeader"]
```

| Etapa | Configuração |
|---|---|
| ForEach | Itens: `@pipeline().parameters.tabelas` |
| Copiar dados, origem | Azure SQL Database, esquema `SalesLT`, tabela `@item()` |
| Copiar dados, destino | Lakehouse `bronze`, `Files/raw`, arquivo `@concat(item(), '.csv')`, texto delimitado com cabeçalho |
| Notebooks | `nb_raw_para_bronze`, `nb_bronze_para_silver`, `nb_silver_para_gold`, cada um depois do sucesso do anterior |
