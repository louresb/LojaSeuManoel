# Loja do Seu Manoel

[![Build Status](https://github.com/louresb/LojaSeuManoel/actions/workflows/build-and-test.yml/badge.svg)](https://github.com/louresb/LojaSeuManoel/actions/workflows/build-and-test.yml)
![Status](https://img.shields.io/badge/status-concluded-brightgreen)

A .NET technical challenge that proposes creating an API to automate order packing in an online store. The application receives orders with products and their dimensions, and returns which boxes should be used and how the products should be distributed among them, aiming to optimize space.

---

## 📝 Problem Description

The API receives a list of orders through JSON. Each order contains products with height, width, and length. For each order, the packing logic determines the best combination of available boxes, aiming to minimize the number of boxes used.

### Available boxes:

- Box 1: 30 x 40 x 80 cm  
- Box 2: 80 x 50 x 40 cm  
- Box 3: 50 x 80 x 60 cm

---

## 🛠️ Technologies Used

- ASP.NET Core 8
- SQL Server
- Entity Framework Core
- AutoMapper
- xUnit
- Docker & Docker Compose
- Swagger

---

## 🐋 Running with Docker

### Prerequisites

- Docker
- Docker Compose

### Steps

```bash
git clone https://github.com/louresb/LojaSeuManoel.git
cd LojaSeuManoel
docker-compose up --build
```

Open Swagger at:

```
http://localhost:5001/swagger
```

> **Note:** authentication is hardcoded only to allow quick testing during the technical assessment.

---

## 📌 Examples

### Input example (POST /api/pedidos/empacotar)

```json
[
  {
    "produtos": [
      { "nome": "Jogo A", "altura": 20, "largura": 30, "comprimento": 10 },
      { "nome": "Jogo B", "altura": 40, "largura": 20, "comprimento": 10 }
    ]
  }
]
```

### Output example

```json
[
  {
    "pedidoId": "guid-do-pedido",
    "caixas": [
      {
        "tipo": "Caixa1",
        "produtos": ["Jogo A", "Jogo B"]
      }
    ]
  }
]
```

### Exception example

```json
{
  "title": "Nenhuma caixa disponível comporta o produto Jogo C.",
  "status": 400
}
```

---

## Development Considerations

- Structure separated into layers (`Api`, `Application`, `Domain`, `Infrastructure`, `Tests`)
- Secure API authentication with JWT
- Unit test coverage (xUnit)

---
