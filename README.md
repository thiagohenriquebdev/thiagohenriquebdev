# 💈 Gestor de Barbearia — API REST

API REST para gerenciar a **fila de atendimento** de uma barbearia: clientes entram na fila por ordem de chegada, são chamados para o atendimento, podem consumir produtos e, ao final, o atendimento é finalizado com a forma de pagamento.

O projeto é organizado em **camadas inspiradas em DDD** (`domain`, `application`, `infrastructure`): as regras de negócio ficam no domínio, sem dependência de framework, e o Spring, o JPA e o MySQL ficam na infraestrutura.

![Java](https://img.shields.io/badge/Java_25-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_4-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Spring Data JPA](https://img.shields.io/badge/Spring_Data_JPA-6DB33F?style=for-the-badge&logo=spring&logoColor=white)
![Hibernate](https://img.shields.io/badge/Hibernate-59666C?style=for-the-badge&logo=hibernate&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)

> 🚧 **Em desenvolvimento** — veja os [próximos passos](#-próximos-passos).

---

## 📌 Funcionalidades

- **Fila por ordem de chegada:** ao cadastrar o cliente, ele entra automaticamente na fila.
- **Chamar o próximo:** o primeiro da fila passa para `ATENDIMENTO_EM_ANDAMENTO`, com o horário de início registrado.
- **Consultar o atendimento atual** e os **cancelados**, **cancelar** quem ainda está na fila e **excluir** atendimentos.
- **Adicionar produtos ao atendimento** com baixa de estoque validada no domínio.
- **Finalizar o atendimento** informando a forma de pagamento (`DINHEIRO`, `CARTAO` ou `PIX`): o valor total é somado a partir dos itens consumidos, e o pagamento é registrado como `PAGO`.
- **Resposta do atendimento com os itens**, o subtotal de cada produto e o valor total.
- **CRUD completo** de produtos e categorias, e cadastro, consulta e alteração de clientes.
- **Tratamento global de exceções** com `@RestControllerAdvice`, convertendo cada tipo de erro no status HTTP adequado e devolvendo sempre o mesmo JSON de erro (`dataHora`, `status`, `erro`, `mensagem`, `caminho`).

---

## 🧱 Arquitetura

```
HTTP Request → Controller → Use Case → Domain → Repository → MySQL
               (web)        (application) (regras)  (interface no domínio,
                                                     implementação JPA)
```

```
src/main/java/com/barbearia
├── domain                  # Regras de negócio — sem Spring, sem JPA
│   ├── model               # Atendimento, Cliente, Produto, Categoria, Pagamento
│   ├── enums               # StatusAtendimento, StatusPagamento, FormaPagamento
│   ├── exception           # DomainException
│   └── repository          # Interfaces de repositório
├── application             # Orquestração dos casos de uso
│   ├── usecase             # Um caso de uso por classe (ChamarProximo, FinalizarAtendimento...)
│   ├── dto                 # Records de request e response
│   └── exception           # ApplicationException
└── infrastructure          # Detalhes técnicos
    ├── entity              # Entidades JPA
    ├── mapper              # Conversão domínio ↔ entidade
    ├── repository          # Implementações dos repositórios com Spring Data JPA
    ├── exception           # InfrastructureException
    └── web
        ├── http            # Controllers REST
        └── exception       # GlobalExceptionHandler
```

**Decisões principais**

- O **modelo de domínio é separado das entidades JPA**. Os mappers convertem um no outro, então as regras não dependem do banco.
- Os **itens do atendimento** (`ItemAtendimento`) têm identidade própria e são mapeados como `@OneToMany` com `cascade` e `orphanRemoval` a partir do `Atendimento`.
- As **transições de estado ficam na própria entidade**. Exemplo: `Atendimento.iniciarAtendimento()` só aceita clientes com status `AGUARDANDO_FILA`, e `Produto.baixarEstoque()` impede estoque negativo.
- Cada camada tem a **sua própria exceção**, e o handler global decide o status HTTP.

---

## 🔗 Endpoints

### Clientes e fila — `/cliente`, `/atendimento`

| Método | Rota | Descrição |
|---|---|---|
| `POST` | `/cliente` | Cadastra o cliente e o coloca na fila |
| `GET` | `/cliente` | Lista os clientes |
| `GET` | `/cliente/{id}` | Busca um cliente |
| `PUT` | `/cliente/{id}` | Altera o nome do cliente |
| `GET` | `/atendimento` | Lista os atendimentos |
| `GET` | `/atendimento/atual` | Retorna o cliente em atendimento |
| `GET` | `/atendimento/cancelados` | Lista os atendimentos cancelados |
| `PUT` | `/atendimento/chamar-proximo` | Chama o próximo da fila |
| `PUT` | `/atendimento/{id}/adiciona-produto` | Adiciona um produto ao atendimento e baixa o estoque |
| `PUT` | `/atendimento/{id}/cancelar` | Cancela um atendimento que ainda está na fila |
| `DELETE` | `/atendimento/{id}` | Exclui um atendimento |

### Finalização — `/atendimento/finalizar`

| Método | Rota | Descrição |
|---|---|---|
| `POST` | `/atendimento/finalizar` | Finaliza o atendimento em andamento, soma o valor dos itens e registra o pagamento (`201 Created`) |

### Produtos — `/produto`

| Método | Rota | Descrição |
|---|---|---|
| `GET` | `/produto` | Lista os produtos |
| `GET` | `/produto/{id}` | Busca um produto |
| `POST` | `/produto` | Cadastra um produto |
| `PUT` | `/produto/{id}` | Altera um produto |
| `DELETE` | `/produto/{id}` | Exclui um produto |

### Categorias — `/categoria`

| Método | Rota | Descrição |
|---|---|---|
| `GET` | `/categoria` | Lista as categorias |
| `GET` | `/categoria/{id}` | Busca uma categoria |
| `POST` | `/categoria` | Cadastra uma categoria |
| `PUT` | `/categoria/{id}` | Altera uma categoria |
| `DELETE` | `/categoria/{id}` | Exclui uma categoria |

---

## 📨 Exemplos

**Cadastrar cliente (entra na fila)** — `POST /cliente`

```json
{ "nome": "João" }
```

**Cadastrar produto** — `POST /produto`

```json
{
  "nome": "Pomada modeladora",
  "valor": 35.0,
  "quantidade": 10,
  "categoriaId": "3f2a9c1e-5b7d-4e8a-9c21-7d4e5f6a8b90"
}
```

**Adicionar produto ao atendimento** — `PUT /atendimento/{id}/adiciona-produto`

```json
{ "produtoId": "8b1d2c3e-4f5a-6b7c-8d9e-0f1a2b3c4d5e", "quantidade": 1 }
```

**Chamar o próximo** — `PUT /atendimento/chamar-proximo` → `200 OK`

```json
{
  "id": "c7e1f0a2-3b4c-4d5e-8f9a-0b1c2d3e4f5a",
  "nomeCliente": "João",
  "dataChegada": "12/12/2026 14:02:11",
  "inicioAtendimento": "12/12/2026 14:20:45",
  "terminioAtendimento": null,
  "status": "ATENDIMENTO_EM_ANDAMENTO",
  "itens": [],
  "valorTotal": 0.0
}
```

**Consultar o atendimento com os itens** — `GET /atendimento/atual` → `200 OK`

```json
{
  "id": "c7e1f0a2-3b4c-4d5e-8f9a-0b1c2d3e4f5a",
  "nomeCliente": "João",
  "dataChegada": "12/12/2026 14:02:11",
  "inicioAtendimento": "12/12/2026 14:20:45",
  "terminioAtendimento": null,
  "status": "ATENDIMENTO_EM_ANDAMENTO",
  "itens": [
    {
      "produtoId": "8b1d2c3e-4f5a-6b7c-8d9e-0f1a2b3c4d5e",
      "quantidade": 2,
      "valorUnitario": 35.0,
      "subTotal": 70.0
    }
  ],
  "valorTotal": 70.0
}
```

**Finalizar com pagamento** — `POST /atendimento/finalizar`

```json
{ "formaPagamento": "PIX" }
```

Resposta → `201 Created`

```json
{
  "atendimento": "c7e1f0a2-3b4c-4d5e-8f9a-0b1c2d3e4f5a",
  "nomeCliente": "João",
  "dataChegada": "12/12/2026 14:02:11",
  "inicioAtendimento": "12/12/2026 14:20:45",
  "terminioAtendimento": "12/12/2026 14:51:03",
  "statusPagamento": "PAGO",
  "formaPagamento": "PIX",
  "valorTotal": 70.0
}
```

> Os IDs e horários acima são apenas exemplos.

---

## ⚠️ Tratamento de erros

| Exceção | Status | Quando acontece |
|---|---|---|
| `DomainException` | `400 Bad Request` | Regra de negócio violada (ex.: chamar quem não está na fila, estoque insuficiente) |
| `ApplicationException` | `404 Not Found` | Recurso não encontrado (ex.: produto ou atendimento inexistente) |
| `InfrastructureException` | `404 Not Found` | Falha ao localizar o registro no banco |
| `DataIntegrityViolationException` | `409 Conflict` | Conflito no banco (ex.: excluir uma categoria que tem produtos) |
| `Exception` | `500 Internal Server Error` | Erro inesperado (retorna uma mensagem genérica) |

Todos os erros voltam no **mesmo formato JSON** (`ErroResponse`), montado por um único método do `GlobalExceptionHandler`:

```json
{
  "dataHora": "16/12/2026 11:53:44",
  "status": 400,
  "erro": "Bad Request",
  "mensagem": "So e Possivel Chamar Cliente que esta na Fila!",
  "caminho": "/atendimento/chamar-proximo"
}
```

Nos erros `409` e `500`, a mensagem é genérica, para não expor detalhes internos do banco ou do servidor.

---

## ▶️ Como rodar

**Pré-requisitos:** Java 25 e MySQL rodando na porta `3307` com um banco chamado `barbearia`.

```bash
# 1. Clone o repositório
git clone https://github.com/thiagohenriquebdev/BarbeariaAPI-Arquitetura-DDD-.git
cd BarbeariaAPI-Arquitetura-DDD-

# 2. Ajuste usuário e senha do MySQL em src/main/resources/application.properties

# 3. Rode a aplicação
./mvnw spring-boot:run        # Linux/Mac
mvnw.cmd spring-boot:run      # Windows
```

A API sobe em `http://localhost:8080`. As tabelas são criadas automaticamente (`ddl-auto=update`). Para testar, use o Postman ou o Insomnia com os exemplos acima.

---

## 🗺️ Próximos passos

- [x] Mapear o relacionamento `Atendimento` → `ItemAtendimento` (`@OneToMany` / `@ManyToOne`)
- [x] Gravar os itens do atendimento ao salvar
- [x] Somar o valor total dos itens na finalização com pagamento
- [ ] Bean Validation nos requests (`@Valid`, `@NotBlank`, `@Positive`)
- [x] Respostas de erro em JSON padronizado (`ErroResponse`)
- [ ] `201 Created` nos demais endpoints de cadastro (a finalização já responde `201`)
- [ ] Testes unitários com JUnit 5 e Mockito
- [ ] `docker-compose` com o MySQL

---

## 👨‍💻 Autor

**Thiago Henrique** — estudante de Ciência da Computação (UNIP), focado em Back-end Java.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/thiagohenriquedev)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/thiagohenriquebdev)
