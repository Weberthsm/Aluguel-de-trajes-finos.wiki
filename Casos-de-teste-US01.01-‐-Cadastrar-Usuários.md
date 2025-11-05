---

### Caso de Teste 1.1 —  Cadastrar Usuário com dados válidos
**Prioridade:** Alta | **Rastreabilidade:** US01.01  

**Pré-condições:** —   Estar autenticado como Administrador  

**Passos:**  
- **Dado** que estou logado como Administrador  
- **Quando** envio `POST /users` com `username`, `email`, `role`,`password` e `active` válidos  
- **Então** o sistema deve cadastrar o usuário e retornar status 201 e os dados cadastrados, exceto o password.



**Pós-condição:** Usuário criado com sucesso  

| Resposta da API|
|-----------|
| ![alt](url) |




---

### Caso de Teste 1.2 — Não permitir Cadastrar Usuário com  email já existente.
**Prioridade:** Alta | **Rastreabilidade:** US01.01  

**Pré-condições:** —   Estar autenticado como Administrador  

**Passos:**  
- **Dado** que estou logado como Administrador  
- **Quando** envio `POST /users` com `email` já existente e demais dados `username`, `role`,`password` e `active` válidos  
- **Então** o sistema retorna status 400.  

**Pós-condição:**  Não criar Usuário. emitir mensagem de alerta informando que o email já está cadastrado.  

---

### Caso de Teste 1.3 — Não permitir cadastrar username já existente.
**Prioridade:** Alta | **Rastreabilidade:** US01.01  

**Pré-condições:** —   Estar autenticado como Administrador  

**Passos:**  
- **Dado** que estou logado como Administrador  
- **Quando** envio `POST /users` com `username`, já existente e demais dados `email`, `role`,`password` e `active` válidos  
- **Então** o sistema retorna status 400.  

**Pós-condição:**  Não criar Usuário. emitir mensagem de alerta informando que o email já está cadastrado.  

---
