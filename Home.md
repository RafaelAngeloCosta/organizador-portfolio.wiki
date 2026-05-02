# Organizador de Portfólios API

Bem-vindo à Wiki do projeto **Organizador de Portfólios API**.

Esta documentação foi organizada para concentrar os artefatos funcionais do projeto, com foco em backlog, regras de negócio e cobertura de testes da API.

## Estrutura da documentação

- [Épicos e User Stories](Épicos-e-User-Stories)
- [Casos de Teste](Casos-de-Teste)
- [Política de Testes](Política-de-Testes)
- [Requisitos Funcionais](Requisitos-Funcionais)
- [Requisitos não Funcionais](Requisitos-Não-Funcionais)

## Objetivo da API

Esta API foi criada para permitir que cada usuário:

- crie uma conta e faça login com autenticação JWT;
- cadastre e gerencie links de portfólios pessoais;
- acesse apenas os seus próprios registros;
- trabalhe com respostas padronizadas e regras de validação consistentes.

## Visão geral funcional

O sistema contempla:

- cadastro e autenticação de usuários;
- cadastro, listagem, consulta, atualização e exclusão de portfólios;
- isolamento de dados por usuário autenticado;
- documentação OpenAPI com Swagger;
- validações de negócio e mensagens padronizadas.

## Navegação rápida

Se você quiser entender os requisitos do projeto, comece por [Backlog e User Stories](Backlog-e-User-Stories).

Se quiser analisar o comportamento esperado da API em cenários positivos e negativos, vá para [Casos de Teste](Casos-de-Teste).
