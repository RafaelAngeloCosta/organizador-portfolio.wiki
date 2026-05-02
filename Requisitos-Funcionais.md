# Requisitos Funcionais (RFs)

## RF01 - Autenticação para Acesso aos Portfólios
**Descrição:** O usuário deve estar autenticado para acessar os endpoints de portfólios.  
**Justificativa:** Garantir que apenas usuários autenticados tenham acesso aos dados.

---

## RF02 - Gerenciamento de Portfólios por Usuário
**Descrição:** Cada portfólio deve pertencer a um único usuário. O sistema deve permitir que o usuário visualize, edite e exclua apenas os seus próprios portfólios.  
**Justificativa:** Garantir a separação e proteção dos dados entre usuários.

---

## RF03 - Cadastro de Portfólio
**Descrição:** O sistema deve permitir o cadastro de portfólios com os campos obrigatórios `name`, `url`, `mainTechnology` e `status`.  
**Justificativa:** Garantir que os dados essenciais do portfólio sejam informados.

---

## RF04 - Atualização de Portfólio
**Descrição:** O sistema deve permitir a atualização de portfólios exigindo os campos obrigatórios `name`, `url`, `mainTechnology` e `status`.  
**Justificativa:** Manter a consistência dos dados ao atualizar informações.

---

## RF05 - Validação do Campo Status
**Descrição:** O sistema deve aceitar apenas os valores `Concluido` ou `Em Desenvolvimento` no campo `status`. Também deve aceitar `Concluído` como entrada e normalizar para `Concluido`.  
**Justificativa:** Garantir padronização dos estados dos portfólios.

---

## RF06 - Validação de URL
**Descrição:** O sistema deve validar que a URL informada seja válida e utilize os protocolos `http` ou `https`.  
**Justificativa:** Garantir que os links cadastrados sejam utilizáveis.

---

## RF07 - Unicidade de URL por Usuário
**Descrição:** O sistema não deve permitir que um mesmo usuário cadastre a mesma URL mais de uma vez.  
**Justificativa:** Evitar duplicidade de dados no portfólio do usuário.

---

## RF08 - Cadastro de Usuário
**Descrição:** O sistema deve permitir o cadastro de usuários exigindo os campos nome, e-mail e senha.  
**Justificativa:** Garantir a criação de contas com informações essenciais.

---

## RF09 - Validação de Senha
**Descrição:** O sistema deve validar que a senha possua no mínimo 6 caracteres no cadastro de usuário.  
**Justificativa:** Garantir um nível mínimo de segurança.

---

## RF10 - Unicidade de E-mail
**Descrição:** O sistema não deve permitir o cadastro de usuários com e-mails duplicados.  
**Justificativa:** Evitar conflitos de identificação entre usuários.

---

## RF11 - Validação de Formato de E-mail
**Descrição:** O sistema deve validar que o e-mail informado possua um formato válido.  
**Justificativa:** Garantir a qualidade dos dados e comunicação correta.