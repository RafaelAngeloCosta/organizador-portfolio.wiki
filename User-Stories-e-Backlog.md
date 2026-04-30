# Backlog e User Stories

## Épico

### Construção da API de Organizador de Portfólios

**Descrição:**  
Construir uma API REST para organização de portfólios pessoais, permitindo que o usuário se cadastre, autentique-se com segurança e gerencie os seus próprios links de portfólio, com validações de negócio, documentação Swagger e padronização de respostas.

**Objetivo de negócio:**  
Disponibilizar uma API simples e confiável para que cada usuário possa manter seus portfólios centralizados, com acesso protegido por JWT e isolamento de dados por usuário.

## User Stories

### 1. Cadastro de usuário

**Descrição:**  
Como visitante, quero cadastrar minha conta com nome, e-mail e senha, para poder acessar a plataforma e gerenciar meus portfólios.

**Critérios de aceite:**
1. O sistema deve permitir cadastro com `name`, `email` e `password`.
2. Todos os campos devem ser obrigatórios.
3. O e-mail deve possuir formato válido.
4. A senha deve possuir no mínimo 6 caracteres.
5. O sistema não deve permitir e-mail já cadastrado.
6. Em caso de sucesso, a API deve retornar os dados do usuário e um token JWT.

### 2. Login de usuário

**Descrição:**  
Como usuário cadastrado, quero realizar login com e-mail e senha, para acessar minhas funcionalidades autenticadas.

**Critérios de aceite:**
1. O sistema deve autenticar com `email` e `password`.
2. Os campos devem ser obrigatórios.
3. Em caso de credenciais inválidas, a API deve retornar `401`.
4. Em caso de sucesso, a API deve retornar token JWT e dados do usuário.

### 3. Cadastro de portfólio

**Descrição:**  
Como usuário autenticado, quero cadastrar um link de portfólio com suas informações principais, para organizar meus projetos.

**Critérios de aceite:**
1. O endpoint deve exigir autenticação via JWT.
2. Os campos `name`, `url`, `mainTechnology` e `status` devem ser obrigatórios.
3. A `url` deve ser válida e utilizar `http` ou `https`.
4. O `status` deve aceitar apenas `Concluido` ou `Em Desenvolvimento`.
5. A entrada `Concluído` deve ser normalizada para `Concluido`.
6. Um mesmo usuário não pode cadastrar a mesma URL duas vezes.
7. Em caso de sucesso, a API deve retornar o portfólio criado com `id`, `userId`, `createdAt` e `updatedAt`.

### 4. Listagem de portfólios do usuário

**Descrição:**  
Como usuário autenticado, quero listar meus portfólios cadastrados, para visualizar tudo o que já registrei.

**Critérios de aceite:**
1. O endpoint deve exigir autenticação via JWT.
2. A API deve retornar apenas os portfólios do usuário autenticado.
3. A resposta deve seguir o padrão de sucesso definido pela API.

### 5. Consulta de portfólio por ID

**Descrição:**  
Como usuário autenticado, quero consultar um portfólio específico pelo ID, para visualizar seus detalhes.

**Critérios de aceite:**
1. O endpoint deve exigir autenticação via JWT.
2. O sistema deve buscar o portfólio pelo `id`.
3. O usuário só pode acessar portfólios que pertencem a ele.
4. Caso o portfólio não exista, a API deve retornar `404`.
5. Caso o portfólio pertença a outro usuário, a API deve retornar `403`.

### 6. Atualização de portfólio

**Descrição:**  
Como usuário autenticado, quero editar um portfólio já cadastrado, para manter minhas informações atualizadas.

**Critérios de aceite:**
1. O endpoint deve exigir autenticação via JWT.
2. O usuário só pode atualizar portfólios próprios.
3. Devem ser validadas as mesmas regras do cadastro.
4. A API não deve permitir duplicidade de URL para o mesmo usuário.
5. Em caso de sucesso, a resposta deve retornar o registro atualizado.
6. Caso o portfólio não exista, a API deve retornar `404`.
7. Caso o portfólio pertença a outro usuário, a API deve retornar `403`.

### 7. Exclusão de portfólio

**Descrição:**  
Como usuário autenticado, quero remover um portfólio cadastrado, para excluir registros que não são mais necessários.

**Critérios de aceite:**
1. O endpoint deve exigir autenticação via JWT.
2. O usuário só pode excluir portfólios próprios.
3. Em caso de sucesso, a API deve retornar mensagem de remoção com `data: null`.
4. Caso o portfólio não exista, a API deve retornar `404`.
5. Caso o portfólio pertença a outro usuário, a API deve retornar `403`.

## Regras transversais

1. As respostas devem seguir um padrão único de sucesso e erro.
2. As mensagens de erro devem respeitar os códigos já definidos: `400`, `401`, `403`, `404` e `409`.
3. Quando necessário, a API deve retornar detalhes em `error.details`.
4. Os campos `id` e `userId` devem ser numéricos e sequenciais, iniciando em `1`.
5. O corpo das requisições deve aceitar apenas JSON válido.
6. Os dados são mantidos em memória, portanto não há persistência após o reinício da aplicação.

## Sugestão de organização no backlog

1. Story 1: Cadastro de usuário
2. Story 2: Login de usuário
3. Story 3: Cadastro de portfólio
4. Story 4: Listagem de portfólios
5. Story 5: Consulta de portfólio por ID
6. Story 6: Atualização de portfólio
7. Story 7: Exclusão de portfólio
