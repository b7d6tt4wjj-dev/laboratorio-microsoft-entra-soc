# Laboratório Prático — Microsoft Entra ID

## 1. Objetivo

Realizar atividades práticas de gerenciamento de identidades e controle de acesso utilizando o Microsoft Entra ID, simulando tarefas comuns de administração de segurança em um ambiente corporativo.

## 2. Ambiente utilizado

- Plataforma: Microsoft Entra ID
- Licença: Microsoft Entra ID Free
- Console: Centro de Administração do Microsoft Entra
- Tipo de laboratório: ambiente de testes

## 3. Atividades executadas

### 3.1 Criação de usuário
- Criação manual do usuário de laboratório SOC.
- Configuração do nome de exibição.
- Definição de senha inicial.
- Habilitação da conta.
- Configuração do tipo de usuário como Membro.

### 3.2 Gerenciamento de grupos
- Localização do grupo SOC-Laboratorio.
- Inclusão do novo usuário no grupo.
- Verificação da associação entre usuário e grupo.

### 3.3 Gerenciamento de funções e permissões
- Consulta das funções disponíveis no Microsoft Entra.
- Atribuição da função Leitores de Diretório (Directory Readers).
- Verificação da função na página de funções atribuídas do usuário.

### 3.4 Auditoria de identidade
Consulta dos Logs de Auditoria para identificar operações realizadas no ambiente.

Eventos observados:
- Add user — criação de usuário.
- Update password — atualização de senha.
- Status Success — operação concluída com sucesso.

## 4. Conceitos técnicos praticados

- IAM (Identity and Access Management): gerenciamento de identidades e acessos.
- RBAC (Role-Based Access Control): controle de acesso baseado em funções.
- Least Privilege: princípio do menor privilégio.
- Audit Logs: registros de auditoria.
- User Management: gerenciamento de usuários.
- Group Management: gerenciamento de grupos.

## 5. Resultado obtido

Foi criado um usuário de laboratório, associado a um grupo e configurado com a função Leitores de Diretório.

A atribuição foi confirmada na página de funções atribuídas do usuário.

Também foram consultados registros de auditoria referentes à criação e à atualização de senha.

## 6. Ponto de melhoria

A tentativa de criação de usuários por importação em massa via CSV não foi concluída. O processo apresentou operações pendentes com status WaitingForFileInput.

Essa atividade permanece como pendência para investigação e correção em uma próxima etapa.

## 7. Aprendizado profissional

O laboratório permitiu praticar tarefas relacionadas à administração de identidades, controle de permissões e investigação de alterações em diretórios.

Essas competências são relevantes para atividades de IAM, suporte de segurança e operações de SOC.

## 8. Evidências

Adicionar capturas de tela demonstrando:
- Usuário criado.
- Usuário associado ao grupo.
- Função Leitores de Diretório atribuída.
- Registros de auditoria.

**Observação de segurança:** não publicar senhas, tokens, identificadores do locatário ou informações pessoais do ambiente.
Este laboratório foi realizado em ambiente de testes. Por segurança, não são publicados senhas, tokens de acesso, identificadores do locatário (Tenant ID), endereços de e-mail pessoais ou outras informações que possam expor dados do ambiente.
