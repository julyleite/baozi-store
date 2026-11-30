# Baozi Store – API REST

Trabalho de Desenvolvimento Web Back-End (UNINTER). API REST com Java, Spring Boot,
Spring Data JPA e banco H2, no padrao MVC (packages model, repository e controller).

## Entidades
- Cliente: id, nome, clienteDesde (LocalDate)
- Produto: id, nome, preco (BigDecimal), estoque (Boolean)
- Pedido: id, clienteId, produtoId, quantidade

## Endpoints (JSON)
| Metodo | Rota |
|---|---|
| POST / GET | /api/clientes |
| GET / PUT / DELETE | /api/clientes/{id} |
| POST / GET | /api/produtos |
| GET / PUT / DELETE | /api/produtos/{id} |
| POST / GET | /api/pedidos |
| GET / PUT / DELETE | /api/pedidos/{id} |

Testes: importe `postman/baozi-store.postman_collection.json` no Postman e ajuste a variavel `baseUrl`.
