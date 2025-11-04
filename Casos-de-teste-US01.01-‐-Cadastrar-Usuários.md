## 🧪 Casos de Teste — Cadastro de Usuário

---

### 🧩 Caso de Teste 1.1 — Cadastrar Usuário com dados válidos
**Prioridade:** Alta  
**Rastreabilidade:** US01.01  

**Pré-condições:**  
- Estar autenticado como **Administrador**

**Passos:**
1. **Dado** que estou logado como **Administrador**  
2. **Quando** envio `POST /users` com os campos `username`, `email`, `role`, `password` e `active` válidos  
3. **Então** o sistema cadastra o usuário e retorna os dados (exceto o `password`) e um **token JWT**

**Pós-condição:**  
✅ Usuário criado com sucesso

---

### 🧩 Caso de Teste 1.2 — Não permitir cadastrar Usuário com email já existente
**Prioridade:** Alta  
**Rastreabilidade:** US01.01  

**Pré-condições:**  
- Estar autenticado como **Administrador**

**Passos:**
1. **Dado** que estou logado como **Administrador**  
2. **Quando** envio `POST /users` com `email` já existente e demais campos `username`, `role`, `password` e `active` válidos  
3. **Então** o sistema deve retornar **status 400**

**Pós-condição:**  
❌ Usuário **não é criado**  
⚠️ Mensagem exibida: *“E-mail já cadastrado.”*

---

### 🧩 Caso de Teste 1.3 — Não permitir cadastrar username já existente
**Prioridade:** Alta  
**Rastreabilidade:** US01.01  

**Pré-condições:**  
- Estar autenticado como **Administrador**

**Passos:**
1. **Dado** que estou logado como **Administrador**  
2. **Quando** envio `POST /users` com `username` já existente e demais campos `email`, `role`, `password` e `active` válidos  
3. **Então** o sistema deve retornar **status 400**

**Pós-condição:**  
❌ Usuário **não é criado**  
⚠️ Mensagem exibida: *“Username já cadastrado.”*

---
