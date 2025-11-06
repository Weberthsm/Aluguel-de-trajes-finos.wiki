---

### Caso de Teste 1.1 —  Cadastrar Usuário com dados válidos
**Prioridade:** Alta | **Rastreabilidade:** US01.01  

**Pré-condições:** —   Estar autenticado como Administrador  

**Passos:**  
- **Dado** que estou logado como Administrador  
- **Quando** envio `POST /users` com `username`, `email`, `role`,`password` e `active` válidos  
- **Então** deve cadastrar o usuário e retornar status 201 e os dados cadastrados, exceto o password.



**Pós-condição:** Usuário criado com sucesso  


---

### Caso de Teste 1.2 — Não permitir Cadastrar Usuário com  email já existente.
**Prioridade:** Alta | **Rastreabilidade:** US01.01  

**Pré-condições:** —   Estar autenticado como Administrador  

**Passos:**  
- **Dado** que estou logado como Administrador  
- **Quando** envio `POST /users` com `email` já existente e demais dados `username`, `role`,`password` e `active` válidos  
- **Então** deve retornar 400 ao tentar cadastrar usuário com email já existente.  

**Pós-condição:**  Não criar Usuário. emitir mensagem de alerta informando que o email já está cadastrado.  


---

### Caso de Teste 1.3 — Não permitir cadastrar username já existente.
**Prioridade:** Alta | **Rastreabilidade:** US01.01  

**Pré-condições:** —   Estar autenticado como Administrador  

**Passos:**  
- **Dado** que estou logado como Administrador  
- **Quando** envio `POST /users` com `username`, já existente e demais dados `email`, `role`,`password` e `active` válidos  
- **Então** deve retornar 400 ao tentar cadastrar usuário com username já existente.

**Pós-condição:**  Não criar Usuário. emitir mensagem de alerta informando que o email já está cadastrado.  

---

### Caso de Teste 1.4 — Não enviar nenhum dos dados obrigatórios.
**Prioridade:** Alta | **Rastreabilidade:** US01.01  

**Pré-condições:** —   Estar autenticado como Administrador  

**Passos:**  
- **Dado** que estou logado como Administrador  
- **Quando** envio `POST /users` faltando todos os dados obrigatórios username`, `email`, `role`,`password` e `active` 
- **Então** deve retornar 400 ao tentar cadastrar usuário enviando body vazio.

**Pós-condição:**  Não criar Usuário. emitir mensagem de alerta informando obrigatoriedade dos campos.  
---

### Caso de Teste 1.5 — Perfil não autorizado tentando criar usuário.
**Prioridade:** Alta | **Rastreabilidade:** US01.01  

**Pré-condições:** —   Estar autenticado com usuário diferente de Administrador  

**Passos:**  
- **Dado** que estou logado como atendente
- **Quando** envio `POST /users` faltando todos os dados obrigatórios username`, `email`, `role`,`password` e `active` válidos
- **Então** deve retornar 403 ao tentar cadastrar usuário com perfil não autorizado.

**Pós-condição:**  Não criar Usuário. emitir mensagem de alerta informando que o acesso ao recurso foi negado.  

---


### Evidências de Execução: US01.01 - Cadastro de Usuário

| ID do Caso | Data       | Versão / Sprint | Resultado   | Evidência      |
|-------------|------------|----------------|--------------|----------------|
| 1.1         | 05/11/2025 | Sprint 5       | Sucesso   | <sub><img src="https://github.com/user-attachments/assets/75c3beb6-ecb1-40a5-9a53-7e9cdeee9bec" />  </sub> |
| 1.2         | 05/11/2025 | Sprint 1       | Sucesso   | <sub><img src="https://github.com/user-attachments/assets/d8e5ba70-4816-4990-b4e3-1aab5dd7b4db" />  </sub> |
| 1.3         | 05/11/2025 | Sprint 1       | ❌ Falha  | <sub><img src="https://github.com/user-attachments/assets/abf11915-3f8a-41cb-8a19-68833679dc6d" /> </sub> |
| 1.4         | 05/11/2025 | Sprint 1       | Sucesso | <sub> <img src="https://github.com/user-attachments/assets/e44e3209-ccf1-4d86-9886-c4abf692829d" /> </sub> |
| 1.5         | 05/11/2025 | Sprint 1       | Sucesso | <sub> <img src="https://github.com/user-attachments/assets/f2aaf013-e2f2-4f68-9e2a-3d843b095fb7" /> </sub> |






