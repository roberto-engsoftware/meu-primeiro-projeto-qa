# Casos de Teste - OrangeHRM Demo

## CT-001 - Login com credenciais válidas
**Objetivo:** verificar se o usuário consegue acessar o sistema com dados corretos.

**Pré-condição:** estar na tela de login do OrangeHRM Demo.

**Dados de teste:**
- Usuário: Admin
- Senha: admin123

**Passos:**
1. Acessar a tela de login
2. Informar o usuário Admin
3. Informar a senha admin123
4. Clicar no botão de login

**Resultado esperado:** o usuário deve ser autenticado e redirecionado para a área interna do sistema.

---

## CT-002 - Login com senha incorreta
**Objetivo:** verificar se o sistema impede acesso com senha errada.

**Pré-condição:** estar na tela de login do OrangeHRM Demo.

**Passos:**
1. Acessar a tela de login
2. Informar o usuário Admin
3. Informar uma senha incorreta
4. Clicar no botão de login

**Resultado esperado:** o sistema deve bloquear o acesso e exibir mensagem de erro.

---

## CT-003 - Login com campos vazios
**Objetivo:** verificar o comportamento do sistema quando o usuário tenta fazer login sem preencher os campos.

**Pré-condição:** nenhuma.

**Passos:**
1. Acessar a tela de login
2. Deixar o campo de usuário vazio
3. Deixar o campo de senha vazio
4. Clicar no botão de login

**Resultado esperado:** o sistema deve informar que os campos são obrigatórios.

---

## CT-004 - Login com usuário inválido
**Objetivo:** verificar se o sistema bloqueia acesso com usuário inexistente.

**Pré-condição:** estar na tela de login do OrangeHRM Demo.

**Passos:**
1. Acessar a tela de login
2. Informar um usuário inválido
3. Informar qualquer senha
4. Clicar no botão de login

**Resultado esperado:** o sistema deve bloquear o acesso e exibir mensagem de erro.

---

## CT-005 - Logout após login
**Objetivo:** verificar se o usuário consegue encerrar a sessão corretamente.

**Pré-condição:** usuário autenticado no sistema.

**Passos:**
1. Realizar login com credenciais válidas
2. Localizar a opção de perfil ou menu do usuário
3. Clicar na opção de logout

**Resultado esperado:** o sistema deve encerrar a sessão e redirecionar o usuário para a tela de login.