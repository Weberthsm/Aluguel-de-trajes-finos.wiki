 Cadastrar Usuários

### Caso de Teste 1.1 — Registrar usuário com dados válidos
**Prioridade:** Alta | **Rastreabilidade:** US01.01

**Pré-condições:** —   Estar autenticado como Administrador

**Passos:**  
- **Dado** que estou logado como Administrador  
- **Quando** envio `POST /users` com `username`, `email`, `role`,`password` e `active` válidos  
- **Então** o sistema cadastra o usuário e retorna os dados, exceto o password, e um token JWT  

**Pós-condição:** Usuário criado com sucesso  
