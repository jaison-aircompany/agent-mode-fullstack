# API de Produtos

API REST de produtos construída com Node.js e Express. Fornece um endpoint para listagem de produtos mockados.

## Stack

- **Runtime**: Node.js
- **Framework**: Express 5
- **CORS**: habilitado para todos os hosts

## Estrutura do projeto

```
app/backend/
├── src/
│   ├── data/
│   │   └── products.js   # produtos mockados
│   ├── routes/
│   │   └── products.js   # rota GET /products
│   ├── app.js            # configuração do Express e CORS
│   └── server.js         # entry point
├── package.json
└── .gitignore
```

## Endpoint

### `GET /products`

Retorna a lista de todos os produtos.

**Exemplo de resposta:**

```json
[
  { "id": 1, "name": "Notebook Pro", "price": 4999.99 },
  { "id": 2, "name": "Mouse Sem Fio", "price": 149.90 }
]
```

## Como rodar

**Pré-requisitos:** Node.js instalado.

```bash
cd app/backend
npm install
npm start
```

O servidor sobe na porta `3000` por padrão. Para usar outra porta, defina a variável de ambiente `PORT`:

```bash
PORT=8080 npm start
```

## Licença

[MIT](https://gh.io/mit)
