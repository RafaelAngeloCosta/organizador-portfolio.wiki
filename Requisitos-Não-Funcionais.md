# Requisitos Não Funcionais (RNFs)

## RNF01 - SEGURANÇA

### RNF01.1 - Autenticação Obrigatória
**Descrição:** O sistema deve garantir que apenas usuários autenticados acessem os endpoints de portfólios.  
**Critério:** Requisições sem autenticação válida devem ser negadas.  
**Justificativa:** Garantir acesso restrito aos dados.

### RNF01.2 - Isolamento de Dados por Usuário
**Descrição:** O sistema deve garantir que cada usuário acesse apenas seus próprios portfólios.  
**Critério:** Tentativas de acesso, edição ou exclusão de portfólios de outros usuários devem ser bloqueadas.  
**Justificativa:** Proteger a privacidade e integridade dos dados.

---

## RNF02 - VALIDAÇÃO DE DADOS

### RNF02.1 - Campos Obrigatórios (Portfólio)
**Descrição:** O sistema deve validar a obrigatoriedade dos campos `name`, `url`, `mainTechnology` e `status`.  
**Critério:** Requisições com ausência de qualquer campo obrigatório devem ser rejeitadas.  
**Justificativa:** Garantir consistência dos dados cadastrados.

### RNF02.2 - Validação de Status
**Descrição:** O sistema deve aceitar apenas os valores `Concluido` ou `Em Desenvolvimento` para o campo `status`.  
**Critério:** Valores fora do padrão devem ser rejeitados.  
**Justificativa:** Padronizar o estado dos portfólios.

### RNF02.3 - Normalização de Status
**Descrição:** O sistema deve normalizar o valor `Concluído` para `Concluido`.  
**Critério:** Sempre retornar `Concluido` mesmo que a entrada contenha acentuação.  
**Justificativa:** Garantir padronização no retorno da API.

### RNF02.4 - Validação de URL
**Descrição:** O sistema deve validar que a URL informada seja válida e utilize os protocolos `http` ou `https`.  
**Critério:** URLs inválidas ou com outros protocolos devem ser rejeitadas.  
**Justificativa:** Garantir integridade e usabilidade dos links.

---

## RNF03 - INTEGRIDADE DE DADOS

### RNF03.1 - Unicidade de URL por Usuário
**Descrição:** O sistema deve garantir que um mesmo usuário não cadastre URLs duplicadas.  
**Critério:** Cadastro de URL já existente para o mesmo usuário deve ser bloqueado.  
**Justificativa:** Evitar redundância de dados.

### RNF03.2 - Unicidade de E-mail
**Descrição:** O sistema deve garantir que o e-mail do usuário seja único.  
**Critério:** Cadastro com e-mail já existente deve ser rejeitado.  
**Justificativa:** Evitar conflitos de identificação de usuários.

---

## RNF04 - CADASTRO DE USUÁRIO

### RNF04.1 - Campos Obrigatórios (Usuário)
**Descrição:** O sistema deve validar a obrigatoriedade dos campos nome, e-mail e senha no cadastro de usuário.  
**Critério:** Requisições com campos ausentes devem ser rejeitadas.  
**Justificativa:** Garantir dados mínimos para criação de conta.

### RNF04.2 - Validação de Senha
**Descrição:** O sistema deve validar que a senha possua no mínimo 6 caracteres.  
**Critério:** Senhas com menos de 6 caracteres devem ser rejeitadas.  
**Justificativa:** Garantir um nível mínimo de segurança.

### RNF04.3 - Validação de Formato de E-mail
**Descrição:** O sistema deve validar que o e-mail informado possua formato válido.  
**Critério:** E-mails em formato inválido devem ser rejeitados.  
**Justificativa:** Garantir qualidade e comunicação correta.