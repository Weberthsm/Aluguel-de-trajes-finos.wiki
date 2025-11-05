---

### Caso de Teste 1.1 —  Cadastrar Usuário com dados válidos
**Prioridade:** Alta | **Rastreabilidade:** US01.01  

**Pré-condições:** —   Estar autenticado como Administrador  

**Passos:**  
- **Dado** que estou logado como Administrador  
- **Quando** envio `POST /users` com `username`, `email`, `role`,`password` e `active` válidos  
- **Então** o sistema deve cadastrar o usuário e retornar status 201 e os dados cadastrados, exceto o password.



**Pós-condição:** Usuário criado com sucesso  


---

### Caso de Teste 1.2 — Não permitir Cadastrar Usuário com  email já existente.
**Prioridade:** Alta | **Rastreabilidade:** US01.01  

**Pré-condições:** —   Estar autenticado como Administrador  

**Passos:**  
- **Dado** que estou logado como Administrador  
- **Quando** envio `POST /users` com `email` já existente e demais dados `username`, `role`,`password` e `active` válidos  
- **Então** o sistema deve retornar 400 ao tentar cadastrar usuário com username já existente.  

**Pós-condição:**  Não criar Usuário. emitir mensagem de alerta informando que o email já está cadastrado.  

| Resposta da API|
|-----------|
| 
<img width="1322" height="513" alt="image" src="https://github.com/user-attachments/assets/d8e5ba70-4816-4990-b4e3-1aab5dd7b4db" />

|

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


## Evidências de Execução: US01.01 - Cadastro de Usuário

| ID do Caso | Data | Versão / Sprint |  Resultado | Evidência |
|-------------|------|-----------------|------------|------------|------------|
| 1.1 | 05/10/2025 | Sprint 1 | ✅ Sucesso | <img width="1567" height="231" alt="image" src="https://github.com/user-attachments/assets/75c3beb6-ecb1-40a5-9a53-7e9cdeee9bec" /> |



