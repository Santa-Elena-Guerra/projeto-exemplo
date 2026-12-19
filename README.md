# projeto-exemplo
Descrição do projeto

```mermaid
erDiagram
    CLIENTE ||--o{ PEDIDO : realiza
    PEDIDO ||--|{ ITEM_PEDIDO : contem
    PRODUTO ||--o{ ITEM_PEDIDO : "esta em"

    CLIENTE {
        int id PK
        string nome
        string email UK
    }
    PEDIDO {
        int id PK
        date data_pedido
        int cliente_id FK
    }
    PRODUTO {
        int id PK
        string nome
        float preco
    }
```
