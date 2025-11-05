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
| 
<img width="1567" height="231" alt="image" src="https://github.com/user-attachments/assets/75c3beb6-ecb1-40a5-9a53-7e9cdeee9bec" />
|




---

### Caso de Teste 1.2 — Não permitir Cadastrar Usuário com  email já existente.
**Prioridade:** Alta | **Rastreabilidade:** US01.01  

**Pré-condições:** —   Estar autenticado como Administrador  

**Passos:**  
- **Dado** que estou logado como Administrador  
- **Quando** envio `POST /users` com `email` já existente e demais dados `username`, `role`,`password` e `active` válidos  
- **Então** o sistema deve retornar 400 ao tentar cadastrar usuário com username já existente.  

**Pós-condição:**  Não criar Usuário. emitir mensagem de alerta informando que o email já está cadastrado.  

| Requisição na API|
|-----------|
| 
<img width="1072" height="288" alt="image" src="https://github.com/user-attachments/assets/b75232f3-00de-4b19-a8b9-715b67fb3bbe" />

|


| Resposta da API|
|-----------|
| 
<img width="1588" height="166" alt="image" src="https://github.com/user-attachments/assets/daee9635-4a72-453a-8cbb-2ebad8f9828f" />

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
