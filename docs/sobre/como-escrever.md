# Como escrever as notas

Página de referência com os componentes mais úteis. Podes apagá-la quando já não precisares.

## Caixas de destaque

!!! tip "Dica"
    Ideia a reter.

!!! warning "Armadilha"
    Algo que costuma confundir.

??? question "Pergunta de autoavaliação (clica para abrir)"
    Escreve aqui a resposta, por palavras tuas.

## Código em SQL e Python lado a lado

=== "SQL"

    ```sql
    SELECT * FROM catalogo.schema.tabela LIMIT 10;
    ```

=== "PySpark"

    ```python
    spark.table("catalogo.schema.tabela").limit(10).display()
    ```

## Diagramas

```mermaid
flowchart LR
  A[Bronze] --> B[Silver] --> C[Gold]
```

## Tabelas comparativas

| | Opção A | Opção B |
|---|---|---|
| Quando usar | … | … |
