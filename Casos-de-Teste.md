# Casos de Teste da API

Esta página reúne, de forma completa, os cenários funcionais previstos para validação da API.

## User Story 2.1 - Cadastro de usuário

### [Caso de Teste] 2.1.1 Cadastro de usuário com dados válidos
**Título:** Deve cadastrar usuário com `name`, `email` e `password` válidos.

**Operação:** `POST /api/auth/register`

**Corpo da Requisição:**
```json
{
  "name": "Maria Silva",
  "email": "maria@email.com",
  "password": "123456"
}
```

**Status Code da Resposta:** `201`

**Corpo da Resposta:**
```json
{
  "success": true,
  "message": "Usuario cadastrado com sucesso.",
  "data": {
    "token": "<jwt>",
    "user": {
      "id": 1,
      "name": "Maria Silva",
      "email": "maria@email.com"
    }
  }
}
```

### [Caso de Teste] 2.1.2 Cadastro sem `name`
**Título:** Deve retornar erro ao cadastrar usuário sem `name`.

**Operação:** `POST /api/auth/register`

**Corpo da Requisição:**
```json
{
  "email": "maria@email.com",
  "password": "123456"
}
```

**Status Code da Resposta:** `400`

**Corpo da Resposta:**
```json
{
  "success": false,
  "message": "Dados invalidos",
  "error": {
    "code": "BUSINESS_ERROR",
    "details": "Nome, email e senha sao obrigatorios."
  }
}
```

### [Caso de Teste] 2.1.3 Cadastro sem `email`
**Título:** Deve retornar erro ao cadastrar usuário sem `email`.

**Operação:** `POST /api/auth/register`

**Corpo da Requisição:**
```json
{
  "name": "Maria Silva",
  "password": "123456"
}
```

**Status Code da Resposta:** `400`

**Corpo da Resposta:**
```json
{
  "success": false,
  "message": "Dados invalidos",
  "error": {
    "code": "BUSINESS_ERROR",
    "details": "Nome, email e senha sao obrigatorios."
  }
}
```

### [Caso de Teste] 2.1.4 Cadastro sem `password`
**Título:** Deve retornar erro ao cadastrar usuário sem `password`.

**Operação:** `POST /api/auth/register`

**Corpo da Requisição:**
```json
{
  "name": "Maria Silva",
  "email": "maria@email.com"
}
```

**Status Code da Resposta:** `400`

**Corpo da Resposta:**
```json
{
  "success": false,
  "message": "Dados invalidos",
  "error": {
    "code": "BUSINESS_ERROR",
    "details": "Nome, email e senha sao obrigatorios."
  }
}
```

### [Caso de Teste] 2.1.5 Cadastro com e-mail inválido
**Título:** Deve retornar erro ao cadastrar usuário com e-mail em formato inválido.

**Operação:** `POST /api/auth/register`

**Corpo da Requisição:**
```json
{
  "name": "Maria Silva",
  "email": "maria-email.com",
  "password": "123456"
}
```

**Status Code da Resposta:** `400`

**Corpo da Resposta:**
```json
{
  "success": false,
  "message": "Dados invalidos",
  "error": {
    "code": "BUSINESS_ERROR",
    "details": "O email informado e invalido."
  }
}
```

### [Caso de Teste] 2.1.6 Cadastro com senha menor que 6 caracteres
**Título:** Deve retornar erro ao cadastrar usuário com senha curta.

**Operação:** `POST /api/auth/register`

**Corpo da Requisição:**
```json
{
  "name": "Maria Silva",
  "email": "maria@email.com",
  "password": "12345"
}
```

**Status Code da Resposta:** `400`

**Corpo da Resposta:**
```json
{
  "success": false,
  "message": "Dados invalidos",
  "error": {
    "code": "BUSINESS_ERROR",
    "details": "A senha deve possuir ao menos 6 caracteres."
  }
}
```

### [Caso de Teste] 2.1.7 Cadastro com e-mail já existente
**Título:** Deve retornar conflito ao cadastrar usuário com e-mail já cadastrado.

**Operação:** `POST /api/auth/register`

**Corpo da Requisição:**
```json
{
  "name": "Maria Silva",
  "email": "maria@email.com",
  "password": "123456"
}
```

**Status Code da Resposta:** `409`

**Corpo da Resposta:**
```json
{
  "success": false,
  "message": "Email ja cadastrado",
  "error": {
    "code": "CONFLICT"
  }
}
```

### [Caso de Teste] 2.1.8 Cadastro com e-mail em caixa mista
**Título:** Deve normalizar o e-mail para minúsculas e manter a regra de unicidade.

**Operação:** `POST /api/auth/register`

**Corpo da Requisição:**
```json
{
  "name": "Maria Silva",
  "email": "Maria@Email.Com",
  "password": "123456"
}
```

**Status Code da Resposta:** `201`

**Corpo da Resposta:**
```json
{
  "success": true,
  "message": "Usuario cadastrado com sucesso.",
  "data": {
    "token": "<jwt>",
    "user": {
      "id": 1,
      "name": "Maria Silva",
      "email": "maria@email.com"
    }
  }
}
```

## User Story 2.2 - Login de usuário

### [Caso de Teste] 2.2.1 Login com credenciais válidas
**Título:** Deve autenticar usuário com `email` e `password` válidos.

**Operação:** `POST /api/auth/login`

**Corpo da Requisição:**
```json
{
  "email": "maria@email.com",
  "password": "123456"
}
```

**Status Code da Resposta:** `200`

**Corpo da Resposta:**
```json
{
  "success": true,
  "message": "Login realizado com sucesso.",
  "data": {
    "token": "<jwt>",
    "user": {
      "id": 1,
      "name": "Maria Silva",
      "email": "maria@email.com"
    }
  }
}
```

### [Caso de Teste] 2.2.2 Login sem `email`
**Título:** Deve retornar erro ao realizar login sem `email`.

**Operação:** `POST /api/auth/login`

**Corpo da Requisição:**
```json
{
  "password": "123456"
}
```

**Status Code da Resposta:** `400`

**Corpo da Resposta:**
```json
{
  "success": false,
  "message": "Dados invalidos",
  "error": {
    "code": "BUSINESS_ERROR",
    "details": "Email e senha sao obrigatorios."
  }
}
```

### [Caso de Teste] 2.2.3 Login sem `password`
**Título:** Deve retornar erro ao realizar login sem `password`.

**Operação:** `POST /api/auth/login`

**Corpo da Requisição:**
```json
{
  "email": "maria@email.com"
}
```

**Status Code da Resposta:** `400`

**Corpo da Resposta:**
```json
{
  "success": false,
  "message": "Dados invalidos",
  "error": {
    "code": "BUSINESS_ERROR",
    "details": "Email e senha sao obrigatorios."
  }
}
```

### [Caso de Teste] 2.2.4 Login com e-mail inválido
**Título:** Deve retornar erro ao realizar login com e-mail inválido.

**Operação:** `POST /api/auth/login`

**Corpo da Requisição:**
```json
{
  "email": "maria-email.com",
  "password": "123456"
}
```

**Status Code da Resposta:** `400`

**Corpo da Resposta:**
```json
{
  "success": false,
  "message": "Dados invalidos",
  "error": {
    "code": "BUSINESS_ERROR",
    "details": "O email informado e invalido."
  }
}
```

### [Caso de Teste] 2.2.5 Login com senha incorreta
**Título:** Deve retornar `401` ao realizar login com senha incorreta.

**Operação:** `POST /api/auth/login`

**Corpo da Requisição:**
```json
{
  "email": "maria@email.com",
  "password": "654321"
}
```

**Status Code da Resposta:** `401`

**Corpo da Resposta:**
```json
{
  "success": false,
  "message": "Credenciais invalidas",
  "error": {
    "code": "UNAUTHORIZED"
  }
}
```

### [Caso de Teste] 2.2.6 Login com e-mail não cadastrado
**Título:** Deve retornar `401` ao realizar login com e-mail não cadastrado.

**Operação:** `POST /api/auth/login`

**Corpo da Requisição:**
```json
{
  "email": "naoexiste@email.com",
  "password": "123456"
}
```

**Status Code da Resposta:** `401`

**Corpo da Resposta:**
```json
{
  "success": false,
  "message": "Credenciais invalidas",
  "error": {
    "code": "UNAUTHORIZED"
  }
}
```

### [Caso de Teste] 2.2.7 Login com e-mail em caixa diferente
**Título:** Deve autenticar usuário com e-mail em caixa diferente do cadastro.

**Operação:** `POST /api/auth/login`

**Corpo da Requisição:**
```json
{
  "email": "Maria@Email.Com",
  "password": "123456"
}
```

**Status Code da Resposta:** `200`

**Corpo da Resposta:**
```json
{
  "success": true,
  "message": "Login realizado com sucesso.",
  "data": {
    "token": "<jwt>",
    "user": {
      "id": 1,
      "name": "Maria Silva",
      "email": "maria@email.com"
    }
  }
}
```

## User Story 2.3 - Cadastro de portfólio

### [Caso de Teste] 2.3.1 Cadastro de portfólio com dados válidos
**Título:** Deve cadastrar portfólio com JWT válido e payload completo.

**Operação:** `POST /api/portfolios`

**Corpo da Requisição:**
```json
{
  "name": "Meu Portfolio React",
  "url": "https://meusite.dev/portfolio",
  "mainTechnology": "React",
  "status": "Concluido"
}
```

**Status Code da Resposta:** `201`

**Corpo da Resposta:**
```json
{
  "success": true,
  "message": "Portfolio cadastrado com sucesso.",
  "data": {
    "id": 1,
    "userId": 1,
    "name": "Meu Portfolio React",
    "url": "https://meusite.dev/portfolio",
    "mainTechnology": "React",
    "status": "Concluido",
    "createdAt": "<date-time>",
    "updatedAt": "<date-time>"
  }
}
```

### [Caso de Teste] 2.3.2 Cadastro de portfólio sem token
**Título:** Deve retornar `401` ao cadastrar portfólio sem autenticação.

**Operação:** `POST /api/portfolios`

**Corpo da Requisição:**
```json
{
  "name": "Meu Portfolio React",
  "url": "https://meusite.dev/portfolio",
  "mainTechnology": "React",
  "status": "Concluido"
}
```

**Status Code da Resposta:** `401`

**Corpo da Resposta:**
```json
{
  "success": false,
  "message": "Token ausente ou invalido",
  "error": {
    "code": "UNAUTHORIZED"
  }
}
```

### [Caso de Teste] 2.3.3 Cadastro de portfólio com token inválido
**Título:** Deve retornar `401` ao cadastrar portfólio com token inválido.

**Operação:** `POST /api/portfolios`

**Corpo da Requisição:**
```json
{
  "name": "Meu Portfolio React",
  "url": "https://meusite.dev/portfolio",
  "mainTechnology": "React",
  "status": "Concluido"
}
```

**Status Code da Resposta:** `401`

**Corpo da Resposta:**
```json
{
  "success": false,
  "message": "Token ausente ou invalido",
  "error": {
    "code": "UNAUTHORIZED"
  }
}
```

### [Caso de Teste] 2.3.4 Cadastro de portfólio sem `name`
**Título:** Deve retornar erro ao cadastrar portfólio sem `name`.

**Operação:** `POST /api/portfolios`

**Corpo da Requisição:**
```json
{
  "url": "https://meusite.dev/portfolio",
  "mainTechnology": "React",
  "status": "Concluido"
}
```

**Status Code da Resposta:** `400`

**Corpo da Resposta:**
```json
{
  "success": false,
  "message": "Dados invalidos",
  "error": {
    "code": "BUSINESS_ERROR",
    "details": "Nome do projeto, URL, tecnologia principal e status sao obrigatorios."
  }
}
```

### [Caso de Teste] 2.3.5 Cadastro de portfólio sem `url`
**Título:** Deve retornar erro ao cadastrar portfólio sem `url`.

**Operação:** `POST /api/portfolios`

**Corpo da Requisição:**
```json
{
  "name": "Meu Portfolio React",
  "mainTechnology": "React",
  "status": "Concluido"
}
```

**Status Code da Resposta:** `400`

**Corpo da Resposta:**
```json
{
  "success": false,
  "message": "Dados invalidos",
  "error": {
    "code": "BUSINESS_ERROR",
    "details": "Nome do projeto, URL, tecnologia principal e status sao obrigatorios."
  }
}
```

### [Caso de Teste] 2.3.6 Cadastro de portfólio sem `mainTechnology`
**Título:** Deve retornar erro ao cadastrar portfólio sem `mainTechnology`.

**Operação:** `POST /api/portfolios`

**Corpo da Requisição:**
```json
{
  "name": "Meu Portfolio React",
  "url": "https://meusite.dev/portfolio",
  "status": "Concluido"
}
```

**Status Code da Resposta:** `400`

**Corpo da Resposta:**
```json
{
  "success": false,
  "message": "Dados invalidos",
  "error": {
    "code": "BUSINESS_ERROR",
    "details": "Nome do projeto, URL, tecnologia principal e status sao obrigatorios."
  }
}
```

### [Caso de Teste] 2.3.7 Cadastro de portfólio sem `status`
**Título:** Deve retornar erro ao cadastrar portfólio sem `status`.

**Operação:** `POST /api/portfolios`

**Corpo da Requisição:**
```json
{
  "name": "Meu Portfolio React",
  "url": "https://meusite.dev/portfolio",
  "mainTechnology": "React"
}
```

**Status Code da Resposta:** `400`

**Corpo da Resposta:**
```json
{
  "success": false,
  "message": "Dados invalidos",
  "error": {
    "code": "BUSINESS_ERROR",
    "details": "Nome do projeto, URL, tecnologia principal e status sao obrigatorios."
  }
}
```

### [Caso de Teste] 2.3.8 Cadastro com URL inválida
**Título:** Deve retornar erro ao cadastrar portfólio com URL inválida.

**Operação:** `POST /api/portfolios`

**Corpo da Requisição:**
```json
{
  "name": "Meu Portfolio React",
  "url": "meusite",
  "mainTechnology": "React",
  "status": "Concluido"
}
```

**Status Code da Resposta:** `400`

**Corpo da Resposta:**
```json
{
  "success": false,
  "message": "Dados invalidos",
  "error": {
    "code": "BUSINESS_ERROR",
    "details": "A URL informada e invalida."
  }
}
```

### [Caso de Teste] 2.3.9 Cadastro com protocolo de URL inválido
**Título:** Deve retornar erro ao cadastrar portfólio com URL que não utiliza `http` ou `https`.

**Operação:** `POST /api/portfolios`

**Corpo da Requisição:**
```json
{
  "name": "Meu Portfolio React",
  "url": "ftp://meusite.dev/portfolio",
  "mainTechnology": "React",
  "status": "Concluido"
}
```

**Status Code da Resposta:** `400`

**Corpo da Resposta:**
```json
{
  "success": false,
  "message": "Dados invalidos",
  "error": {
    "code": "BUSINESS_ERROR",
    "details": "A URL informada e invalida."
  }
}
```

### [Caso de Teste] 2.3.10 Cadastro com status inválido
**Título:** Deve retornar erro ao cadastrar portfólio com `status` fora dos valores permitidos.

**Operação:** `POST /api/portfolios`

**Corpo da Requisição:**
```json
{
  "name": "Meu Portfolio React",
  "url": "https://meusite.dev/portfolio",
  "mainTechnology": "React",
  "status": "Pausado"
}
```

**Status Code da Resposta:** `400`

**Corpo da Resposta:**
```json
{
  "success": false,
  "message": "Dados invalidos",
  "error": {
    "code": "BUSINESS_ERROR",
    "details": "O status informado e invalido. Use 'Concluido' ou 'Em Desenvolvimento'."
  }
}
```

### [Caso de Teste] 2.3.11 Cadastro com status `Concluído` normalizado
**Título:** Deve aceitar `Concluído` e normalizar a resposta para `Concluido`.

**Operação:** `POST /api/portfolios`

**Corpo da Requisição:**
```json
{
  "name": "Meu Portfolio React",
  "url": "https://meusite.dev/portfolio",
  "mainTechnology": "React",
  "status": "Concluído"
}
```

**Status Code da Resposta:** `201`

**Corpo da Resposta:**
```json
{
  "success": true,
  "message": "Portfolio cadastrado com sucesso.",
  "data": {
    "id": 1,
    "userId": 1,
    "name": "Meu Portfolio React",
    "url": "https://meusite.dev/portfolio",
    "mainTechnology": "React",
    "status": "Concluido",
    "createdAt": "<date-time>",
    "updatedAt": "<date-time>"
  }
}
```

### [Caso de Teste] 2.3.12 Cadastro com URL duplicada para o mesmo usuário
**Título:** Deve retornar conflito ao cadastrar a mesma URL para o mesmo usuário.

**Operação:** `POST /api/portfolios`

**Corpo da Requisição:**
```json
{
  "name": "Outro Portfolio React",
  "url": "https://meusite.dev/portfolio",
  "mainTechnology": "React",
  "status": "Concluido"
}
```

**Status Code da Resposta:** `409`

**Corpo da Resposta:**
```json
{
  "success": false,
  "message": "URL ja cadastrada para o usuario",
  "error": {
    "code": "CONFLICT"
  }
}
```

### [Caso de Teste] 2.3.13 Cadastro da mesma URL para usuários diferentes
**Título:** Deve permitir cadastrar a mesma URL para usuários diferentes.

**Operação:** `POST /api/portfolios`

**Corpo da Requisição:**
```json
{
  "name": "Portfolio Compartilhado",
  "url": "https://meusite.dev/portfolio",
  "mainTechnology": "React",
  "status": "Concluido"
}
```

**Status Code da Resposta:** `201`

**Corpo da Resposta:**
```json
{
  "success": true,
  "message": "Portfolio cadastrado com sucesso.",
  "data": {
    "id": 2,
    "userId": 2,
    "name": "Portfolio Compartilhado",
    "url": "https://meusite.dev/portfolio",
    "mainTechnology": "React",
    "status": "Concluido",
    "createdAt": "<date-time>",
    "updatedAt": "<date-time>"
  }
}
```

### [Caso de Teste] 2.3.14 Cadastro com JSON inválido
**Título:** Deve retornar erro ao enviar JSON inválido no corpo da requisição.

**Operação:** `POST /api/portfolios`

**Corpo da Requisição (inválido):**
```json
{
  "name": "Meu Portfolio React",
  "url": "https://meusite.dev/portfolio",
  "mainTechnology": "React",
  "status": "Concluido",
}
```

**Status Code da Resposta:** `400`

**Corpo da Resposta:**
```json
{
  "success": false,
  "message": "Dados invalidos",
  "error": {
    "code": "INVALID_JSON",
    "details": "JSON invalido no corpo da requisicao."
  }
}
```

## User Story 2.4 - Listagem de portfólios do usuário

### [Caso de Teste] 2.4.1 Listagem com JWT válido
**Título:** Deve listar apenas os portfólios do usuário autenticado.

**Operação:** `GET /api/portfolios`

**Corpo da Requisição:** Não possui.

**Status Code da Resposta:** `200`

**Corpo da Resposta:**
```json
{
  "success": true,
  "message": "Portfolios listados com sucesso.",
  "data": [
    {
      "id": 1,
      "userId": 1,
      "name": "Meu Portfolio React",
      "url": "https://meusite.dev/portfolio",
      "mainTechnology": "React",
      "status": "Concluido",
      "createdAt": "<date-time>",
      "updatedAt": "<date-time>"
    }
  ]
}
```

### [Caso de Teste] 2.4.2 Listagem sem token
**Título:** Deve retornar `401` ao listar portfólios sem autenticação.

**Operação:** `GET /api/portfolios`

**Corpo da Requisição:** Não possui.

**Status Code da Resposta:** `401`

**Corpo da Resposta:**
```json
{
  "success": false,
  "message": "Token ausente ou invalido",
  "error": {
    "code": "UNAUTHORIZED"
  }
}
```

### [Caso de Teste] 2.4.3 Listagem com token inválido
**Título:** Deve retornar `401` ao listar portfólios com token inválido.

**Operação:** `GET /api/portfolios`

**Corpo da Requisição:** Não possui.

**Status Code da Resposta:** `401`

**Corpo da Resposta:**
```json
{
  "success": false,
  "message": "Token ausente ou invalido",
  "error": {
    "code": "UNAUTHORIZED"
  }
}
```

### [Caso de Teste] 2.4.4 Listagem isolada por usuário
**Título:** Não deve retornar portfólios cadastrados por outro usuário.

**Operação:** `GET /api/portfolios`

**Corpo da Requisição:** Não possui.

**Status Code da Resposta:** `200`

**Corpo da Resposta:**
```json
{
  "success": true,
  "message": "Portfolios listados com sucesso.",
  "data": [
    {
      "id": 1,
      "userId": 1,
      "name": "Meu Portfolio React",
      "url": "https://meusite.dev/portfolio",
      "mainTechnology": "React",
      "status": "Concluido",
      "createdAt": "<date-time>",
      "updatedAt": "<date-time>"
    }
  ]
}
```

### [Caso de Teste] 2.4.5 Listagem sem registros
**Título:** Deve retornar lista vazia quando o usuário não possuir portfólios cadastrados.

**Operação:** `GET /api/portfolios`

**Corpo da Requisição:** Não possui.

**Status Code da Resposta:** `200`

**Corpo da Resposta:**
```json
{
  "success": true,
  "message": "Portfolios listados com sucesso.",
  "data": []
}
```

## User Story 2.5 - Consulta de portfólio por ID

### [Caso de Teste] 2.5.1 Consulta de portfólio próprio por ID
**Título:** Deve consultar com sucesso um portfólio pertencente ao usuário autenticado.

**Operação:** `GET /api/portfolios/{id}`

**Corpo da Requisição:** Não possui.

**Status Code da Resposta:** `200`

**Corpo da Resposta:**
```json
{
  "success": true,
  "message": "Portfolio encontrado com sucesso.",
  "data": {
    "id": 1,
    "userId": 1,
    "name": "Meu Portfolio React",
    "url": "https://meusite.dev/portfolio",
    "mainTechnology": "React",
    "status": "Concluido",
    "createdAt": "<date-time>",
    "updatedAt": "<date-time>"
  }
}
```

### [Caso de Teste] 2.5.2 Consulta sem token
**Título:** Deve retornar `401` ao consultar portfólio sem autenticação.

**Operação:** `GET /api/portfolios/{id}`

**Corpo da Requisição:** Não possui.

**Status Code da Resposta:** `401`

**Corpo da Resposta:**
```json
{
  "success": false,
  "message": "Token ausente ou invalido",
  "error": {
    "code": "UNAUTHORIZED"
  }
}
```

### [Caso de Teste] 2.5.3 Consulta com token inválido
**Título:** Deve retornar `401` ao consultar portfólio com token inválido.

**Operação:** `GET /api/portfolios/{id}`

**Corpo da Requisição:** Não possui.

**Status Code da Resposta:** `401`

**Corpo da Resposta:**
```json
{
  "success": false,
  "message": "Token ausente ou invalido",
  "error": {
    "code": "UNAUTHORIZED"
  }
}
```

### [Caso de Teste] 2.5.4 Consulta de ID inexistente
**Título:** Deve retornar `404` ao consultar portfólio inexistente.

**Operação:** `GET /api/portfolios/{id}`

**Corpo da Requisição:** Não possui.

**Status Code da Resposta:** `404`

**Corpo da Resposta:**
```json
{
  "success": false,
  "message": "Portfolio nao encontrado",
  "error": {
    "code": "NOT_FOUND"
  }
}
```

### [Caso de Teste] 2.5.5 Consulta de portfólio de outro usuário
**Título:** Deve retornar `403` ao consultar portfólio que pertence a outro usuário.

**Operação:** `GET /api/portfolios/{id}`

**Corpo da Requisição:** Não possui.

**Status Code da Resposta:** `403`

**Corpo da Resposta:**
```json
{
  "success": false,
  "message": "Acesso negado",
  "error": {
    "code": "FORBIDDEN"
  }
}
```

## User Story 2.6 - Atualização de portfólio

### [Caso de Teste] 2.6.1 Atualização com dados válidos
**Título:** Deve atualizar portfólio próprio com payload válido.

**Operação:** `PUT /api/portfolios/{id}`

**Corpo da Requisição:**
```json
{
  "name": "Meu Portfolio React Atualizado",
  "url": "https://meusite.dev/portfolio-atualizado",
  "mainTechnology": "React",
  "status": "Em Desenvolvimento"
}
```

**Status Code da Resposta:** `200`

**Corpo da Resposta:**
```json
{
  "success": true,
  "message": "Portfolio atualizado com sucesso.",
  "data": {
    "id": 1,
    "userId": 1,
    "name": "Meu Portfolio React Atualizado",
    "url": "https://meusite.dev/portfolio-atualizado",
    "mainTechnology": "React",
    "status": "Em Desenvolvimento",
    "createdAt": "<date-time>",
    "updatedAt": "<date-time>"
  }
}
```

### [Caso de Teste] 2.6.2 Atualização sem token
**Título:** Deve retornar `401` ao atualizar portfólio sem autenticação.

**Operação:** `PUT /api/portfolios/{id}`

**Corpo da Requisição:**
```json
{
  "name": "Meu Portfolio React Atualizado",
  "url": "https://meusite.dev/portfolio-atualizado",
  "mainTechnology": "React",
  "status": "Em Desenvolvimento"
}
```

**Status Code da Resposta:** `401`

**Corpo da Resposta:**
```json
{
  "success": false,
  "message": "Token ausente ou invalido",
  "error": {
    "code": "UNAUTHORIZED"
  }
}
```

### [Caso de Teste] 2.6.3 Atualização com token inválido
**Título:** Deve retornar `401` ao atualizar portfólio com token inválido.

**Operação:** `PUT /api/portfolios/{id}`

**Corpo da Requisição:**
```json
{
  "name": "Meu Portfolio React Atualizado",
  "url": "https://meusite.dev/portfolio-atualizado",
  "mainTechnology": "React",
  "status": "Em Desenvolvimento"
}
```

**Status Code da Resposta:** `401`

**Corpo da Resposta:**
```json
{
  "success": false,
  "message": "Token ausente ou invalido",
  "error": {
    "code": "UNAUTHORIZED"
  }
}
```

### [Caso de Teste] 2.6.4 Atualização de ID inexistente
**Título:** Deve retornar `404` ao atualizar portfólio inexistente.

**Operação:** `PUT /api/portfolios/{id}`

**Corpo da Requisição:**
```json
{
  "name": "Meu Portfolio React Atualizado",
  "url": "https://meusite.dev/portfolio-atualizado",
  "mainTechnology": "React",
  "status": "Em Desenvolvimento"
}
```

**Status Code da Resposta:** `404`

**Corpo da Resposta:**
```json
{
  "success": false,
  "message": "Portfolio nao encontrado",
  "error": {
    "code": "NOT_FOUND"
  }
}
```

### [Caso de Teste] 2.6.5 Atualização de portfólio de outro usuário
**Título:** Deve retornar `403` ao atualizar portfólio que pertence a outro usuário.

**Operação:** `PUT /api/portfolios/{id}`

**Corpo da Requisição:**
```json
{
  "name": "Meu Portfolio React Atualizado",
  "url": "https://meusite.dev/portfolio-atualizado",
  "mainTechnology": "React",
  "status": "Em Desenvolvimento"
}
```

**Status Code da Resposta:** `403`

**Corpo da Resposta:**
```json
{
  "success": false,
  "message": "Acesso negado",
  "error": {
    "code": "FORBIDDEN"
  }
}
```

### [Caso de Teste] 2.6.6 Atualização sem `name`
**Título:** Deve retornar erro ao atualizar portfólio sem `name`.

**Operação:** `PUT /api/portfolios/{id}`

**Corpo da Requisição:**
```json
{
  "url": "https://meusite.dev/portfolio-atualizado",
  "mainTechnology": "React",
  "status": "Em Desenvolvimento"
}
```

**Status Code da Resposta:** `400`

**Corpo da Resposta:**
```json
{
  "success": false,
  "message": "Dados invalidos",
  "error": {
    "code": "BUSINESS_ERROR",
    "details": "Nome do projeto, URL, tecnologia principal e status sao obrigatorios."
  }
}
```

### [Caso de Teste] 2.6.7 Atualização sem `url`
**Título:** Deve retornar erro ao atualizar portfólio sem `url`.

**Operação:** `PUT /api/portfolios/{id}`

**Corpo da Requisição:**
```json
{
  "name": "Meu Portfolio React Atualizado",
  "mainTechnology": "React",
  "status": "Em Desenvolvimento"
}
```

**Status Code da Resposta:** `400`

**Corpo da Resposta:**
```json
{
  "success": false,
  "message": "Dados invalidos",
  "error": {
    "code": "BUSINESS_ERROR",
    "details": "Nome do projeto, URL, tecnologia principal e status sao obrigatorios."
  }
}
```

### [Caso de Teste] 2.6.8 Atualização sem `mainTechnology`
**Título:** Deve retornar erro ao atualizar portfólio sem `mainTechnology`.

**Operação:** `PUT /api/portfolios/{id}`

**Corpo da Requisição:**
```json
{
  "name": "Meu Portfolio React Atualizado",
  "url": "https://meusite.dev/portfolio-atualizado",
  "status": "Em Desenvolvimento"
}
```

**Status Code da Resposta:** `400`

**Corpo da Resposta:**
```json
{
  "success": false,
  "message": "Dados invalidos",
  "error": {
    "code": "BUSINESS_ERROR",
    "details": "Nome do projeto, URL, tecnologia principal e status sao obrigatorios."
  }
}
```

### [Caso de Teste] 2.6.9 Atualização sem `status`
**Título:** Deve retornar erro ao atualizar portfólio sem `status`.

**Operação:** `PUT /api/portfolios/{id}`

**Corpo da Requisição:**
```json
{
  "name": "Meu Portfolio React Atualizado",
  "url": "https://meusite.dev/portfolio-atualizado",
  "mainTechnology": "React"
}
```

**Status Code da Resposta:** `400`

**Corpo da Resposta:**
```json
{
  "success": false,
  "message": "Dados invalidos",
  "error": {
    "code": "BUSINESS_ERROR",
    "details": "Nome do projeto, URL, tecnologia principal e status sao obrigatorios."
  }
}
```

### [Caso de Teste] 2.6.10 Atualização com URL inválida
**Título:** Deve retornar erro ao atualizar portfólio com URL inválida.

**Operação:** `PUT /api/portfolios/{id}`

**Corpo da Requisição:**
```json
{
  "name": "Meu Portfolio React Atualizado",
  "url": "meusite",
  "mainTechnology": "React",
  "status": "Em Desenvolvimento"
}
```

**Status Code da Resposta:** `400`

**Corpo da Resposta:**
```json
{
  "success": false,
  "message": "Dados invalidos",
  "error": {
    "code": "BUSINESS_ERROR",
    "details": "A URL informada e invalida."
  }
}
```

### [Caso de Teste] 2.6.11 Atualização com protocolo de URL inválido
**Título:** Deve retornar erro ao atualizar portfólio com URL usando protocolo não permitido.

**Operação:** `PUT /api/portfolios/{id}`

**Corpo da Requisição:**
```json
{
  "name": "Meu Portfolio React Atualizado",
  "url": "ftp://meusite.dev/portfolio",
  "mainTechnology": "React",
  "status": "Em Desenvolvimento"
}
```

**Status Code da Resposta:** `400`

**Corpo da Resposta:**
```json
{
  "success": false,
  "message": "Dados invalidos",
  "error": {
    "code": "BUSINESS_ERROR",
    "details": "A URL informada e invalida."
  }
}
```

### [Caso de Teste] 2.6.12 Atualização com status inválido
**Título:** Deve retornar erro ao atualizar portfólio com `status` inválido.

**Operação:** `PUT /api/portfolios/{id}`

**Corpo da Requisição:**
```json
{
  "name": "Meu Portfolio React Atualizado",
  "url": "https://meusite.dev/portfolio-atualizado",
  "mainTechnology": "React",
  "status": "Pausado"
}
```

**Status Code da Resposta:** `400`

**Corpo da Resposta:**
```json
{
  "success": false,
  "message": "Dados invalidos",
  "error": {
    "code": "BUSINESS_ERROR",
    "details": "O status informado e invalido. Use 'Concluido' ou 'Em Desenvolvimento'."
  }
}
```

### [Caso de Teste] 2.6.13 Atualização com status `Concluído` normalizado
**Título:** Deve aceitar `Concluído` na atualização e normalizar a resposta para `Concluido`.

**Operação:** `PUT /api/portfolios/{id}`

**Corpo da Requisição:**
```json
{
  "name": "Meu Portfolio React Atualizado",
  "url": "https://meusite.dev/portfolio-atualizado",
  "mainTechnology": "React",
  "status": "Concluído"
}
```

**Status Code da Resposta:** `200`

**Corpo da Resposta:**
```json
{
  "success": true,
  "message": "Portfolio atualizado com sucesso.",
  "data": {
    "id": 1,
    "userId": 1,
    "name": "Meu Portfolio React Atualizado",
    "url": "https://meusite.dev/portfolio-atualizado",
    "mainTechnology": "React",
    "status": "Concluido",
    "createdAt": "<date-time>",
    "updatedAt": "<date-time>"
  }
}
```

### [Caso de Teste] 2.6.14 Atualização para URL já usada em outro portfólio do mesmo usuário
**Título:** Deve retornar conflito ao atualizar para uma URL já cadastrada em outro portfólio do mesmo usuário.

**Operação:** `PUT /api/portfolios/{id}`

**Corpo da Requisição:**
```json
{
  "name": "Meu Portfolio React Atualizado",
  "url": "https://meusite.dev/portfolio-existente",
  "mainTechnology": "React",
  "status": "Em Desenvolvimento"
}
```

**Status Code da Resposta:** `409`

**Corpo da Resposta:**
```json
{
  "success": false,
  "message": "URL ja cadastrada para o usuario",
  "error": {
    "code": "CONFLICT"
  }
}
```

### [Caso de Teste] 2.6.15 Atualização mantendo a mesma URL do registro
**Título:** Deve permitir atualizar o portfólio mantendo a própria URL já cadastrada.

**Operação:** `PUT /api/portfolios/{id}`

**Corpo da Requisição:**
```json
{
  "name": "Meu Portfolio React Atualizado",
  "url": "https://meusite.dev/portfolio",
  "mainTechnology": "React",
  "status": "Em Desenvolvimento"
}
```

**Status Code da Resposta:** `200`

**Corpo da Resposta:**
```json
{
  "success": true,
  "message": "Portfolio atualizado com sucesso.",
  "data": {
    "id": 1,
    "userId": 1,
    "name": "Meu Portfolio React Atualizado",
    "url": "https://meusite.dev/portfolio",
    "mainTechnology": "React",
    "status": "Em Desenvolvimento",
    "createdAt": "<date-time>",
    "updatedAt": "<date-time>"
  }
}
```

### [Caso de Teste] 2.6.16 Atualização com JSON inválido
**Título:** Deve retornar erro ao enviar JSON inválido na atualização.

**Operação:** `PUT /api/portfolios/{id}`

**Corpo da Requisição (inválido):**
```json
{
  "name": "Meu Portfolio React Atualizado",
  "url": "https://meusite.dev/portfolio-atualizado",
  "mainTechnology": "React",
  "status": "Em Desenvolvimento",
}
```

**Status Code da Resposta:** `400`

**Corpo da Resposta:**
```json
{
  "success": false,
  "message": "Dados invalidos",
  "error": {
    "code": "INVALID_JSON",
    "details": "JSON invalido no corpo da requisicao."
  }
}
```

## User Story 2.7 - Exclusão de portfólio

### [Caso de Teste] 2.7.1 Exclusão de portfólio próprio
**Título:** Deve excluir portfólio próprio com sucesso.

**Operação:** `DELETE /api/portfolios/{id}`

**Corpo da Requisição:** Não possui.

**Status Code da Resposta:** `200`

**Corpo da Resposta:**
```json
{
  "success": true,
  "message": "Portfolio removido com sucesso.",
  "data": null
}
```

### [Caso de Teste] 2.7.2 Exclusão sem token
**Título:** Deve retornar `401` ao excluir portfólio sem autenticação.

**Operação:** `DELETE /api/portfolios/{id}`

**Corpo da Requisição:** Não possui.

**Status Code da Resposta:** `401`

**Corpo da Resposta:**
```json
{
  "success": false,
  "message": "Token ausente ou invalido",
  "error": {
    "code": "UNAUTHORIZED"
  }
}
```

### [Caso de Teste] 2.7.3 Exclusão com token inválido
**Título:** Deve retornar `401` ao excluir portfólio com token inválido.

**Operação:** `DELETE /api/portfolios/{id}`

**Corpo da Requisição:** Não possui.

**Status Code da Resposta:** `401`

**Corpo da Resposta:**
```json
{
  "success": false,
  "message": "Token ausente ou invalido",
  "error": {
    "code": "UNAUTHORIZED"
  }
}
```

### [Caso de Teste] 2.7.4 Exclusão de ID inexistente
**Título:** Deve retornar `404` ao excluir portfólio inexistente.

**Operação:** `DELETE /api/portfolios/{id}`

**Corpo da Requisição:** Não possui.

**Status Code da Resposta:** `404`

**Corpo da Resposta:**
```json
{
  "success": false,
  "message": "Portfolio nao encontrado",
  "error": {
    "code": "NOT_FOUND"
  }
}
```

### [Caso de Teste] 2.7.5 Exclusão de portfólio de outro usuário
**Título:** Deve retornar `403` ao excluir portfólio que pertence a outro usuário.

**Operação:** `DELETE /api/portfolios/{id}`

**Corpo da Requisição:** Não possui.

**Status Code da Resposta:** `403`

**Corpo da Resposta:**
```json
{
  "success": false,
  "message": "Acesso negado",
  "error": {
    "code": "FORBIDDEN"
  }
}
```
