# Casos de Teste

Esta página consolida os cenários previstos para validação funcional da API.

O arquivo completo de referência local está em [CASOS_TESTES.md](/C:/ProjetosM20#3/organizador-portfolio/CASOS_TESTES.md).

## Cobertura por funcionalidade

### Cadastro de usuário

- sucesso com dados válidos;
- validação de ausência de `name`, `email` e `password`;
- validação de e-mail inválido;
- validação de senha com menos de 6 caracteres;
- validação de e-mail duplicado;
- normalização de e-mail em caixa mista.

### Login de usuário

- sucesso com credenciais válidas;
- validação de ausência de `email` e `password`;
- validação de e-mail inválido;
- falha com senha incorreta;
- falha com e-mail não cadastrado;
- autenticação com e-mail em caixa diferente.

### Cadastro de portfólio

- sucesso com JWT válido e payload completo;
- falha sem token ou com token inválido;
- validação de campos obrigatórios;
- validação de URL inválida;
- validação de protocolo diferente de `http` e `https`;
- validação de status inválido;
- normalização de `Concluído` para `Concluido`;
- bloqueio de URL duplicada para o mesmo usuário;
- permissão da mesma URL para usuários diferentes;
- validação de JSON inválido.

### Listagem de portfólios

- listagem com JWT válido;
- falha sem token ou com token inválido;
- isolamento de registros por usuário;
- retorno de lista vazia quando não houver dados.

### Consulta de portfólio por ID

- sucesso ao consultar portfólio próprio;
- falha sem token ou com token inválido;
- retorno `404` para ID inexistente;
- retorno `403` ao tentar acessar portfólio de outro usuário.

### Atualização de portfólio

- sucesso com dados válidos;
- falha sem token ou com token inválido;
- retorno `404` para ID inexistente;
- retorno `403` para portfólio de outro usuário;
- validação de campos obrigatórios;
- validação de URL inválida;
- validação de protocolo inválido;
- validação de status inválido;
- normalização de `Concluído` para `Concluido`;
- bloqueio de URL já usada por outro portfólio do mesmo usuário;
- permissão para manter a mesma URL do próprio registro;
- validação de JSON inválido.

### Exclusão de portfólio

- sucesso ao excluir portfólio próprio;
- falha sem token ou com token inválido;
- retorno `404` para ID inexistente;
- retorno `403` ao tentar excluir portfólio de outro usuário.

## Referência detalhada

Para a descrição completa de entradas, saídas e códigos esperados por cenário, consulte o documento local [CASOS_TESTES.md](/C:/ProjetosM20#3/organizador-portfolio/CASOS_TESTES.md).
