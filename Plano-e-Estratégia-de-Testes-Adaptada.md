# 🧩 Plano e Estratégia de Testes Adaptada  
**Baseado na ISO-29119-3**

---

## 1. Épico e Estimativa Geral de Esforço em Testes

| **Épico**                     | **Esforço** |
|-------------------------------|--------------|
| Gestão de Usuários e Perfis   | Médio        |
| Cadastro e Gestão de Clientes | Alto         |
| Catálogo de Produtos          | Alto         |
| Gestão de Pedidos             | Alto         |
| Fluxo do Alfaiate             | Médio        |

---

## 2. User Stories e Estimativa de Esforço em Testes

| **Código** | **Descrição**                        | **Esforço** |
|-------------|--------------------------------------|--------------|
| US01.01     | Cadastrar Usuário                   | Baixo        |
| US01.02     | Editar Usuário                      | Baixo        |
| US01.03     | Consultar Usuário                   | baixo        |
| US01.04     | Desativar Usuário                   | Baixo        |
| US01.05     | Autenticar Usuário                  | baixo        |
| US02.01     | Cadastrar Cliente                   | Alto         |
| US02.02     | Editar Cliente                      | Médio        |
| US02.03     | Consultar Cliente                   | Médio        |
| US03.01     | Cadastrar Produto                   | Alto         |
| US03.02     | Listar e Filtrar Produtos           | Alto         |
| US04.01     | Cadastrar Pedido                    | Alto         |
| US04.02     | Alterar Status do Pedido            | Alto         |
| US04.03     | Auditoria de Pedido                 | Médio        |
| US05.01     | Visualizar Pedidos do Alfaiate      | Médio        |
| US05.02     | Atualizar Status de Pedido (Alfaiate) | Médio      |

---

## 3. Condições de Teste e Camadas

### US01.01 - Cadastrar Usuários

| ID | Condição | Resultado Esperado | Camada |
|----|-----------|--------------------|---------|
| 1  | Validar que usuário com dados válidos é cadastrado | **201 - Usuário cadastrado** | API |
| 2  | Validar que usuário com dados inválidos não é cadastrado | **400 - Usuário não cadastrado** | API |

---

### US01.04 - Desativar Usuário

| ID | Condição | Resultado Esperado | Camada |
|----|-----------|--------------------|---------|
| 1  | Validar que usuário inativo não pode fazer login | **403 - Acesso negado** | API |
| 2  | Validar que usuários ativos podem fazer login | **200 - Login permitido** | API |

---

### US04.01 - Cadastrar Pedido

| ID | Condição | Resultado Esperado | Camada |
|----|-----------|--------------------|---------|
| 1  | Cadastrar pedido com usuário válido | **201 - Pedido cadastrado** | API |
| 2  | Cadastrar pedido com usuário inexistente | **404 - Usuário não encontrado** | API |
| 3  | Cadastrar pedido com produto inválido | **400 - Produto inválido** | API |

---

## 4. Missões de Teste Exploratório

- **Missão 1:** Explorar o fluxo de cadastro de usuários e produtos e autenticação de usuários, validando mensagens e respostas de status e autorização.
- **Missão 2:** Explorar o fluxo de criação de pedidos com diferentes produtos e usuários (ativos/inativos, atendentes, admin e alfaiate).

---

## 5. Testes Não-Funcionais

| Tipo | Teste | Resultado Esperado |
|------|--------|--------------------|
| **Segurança** | Deve utilizar tokens JWT para autenticação de usuários e controlar expiração do token | Retornar um token JWT quando usuários ativos autenticarem e impedir que usuários com tokens inválidos acessem recursos do sistema |
| **Performance** | As requisições devem ter resposta em até 700 ms | O tempo médio de resposta em condições normais de uso deve ser de até **700 ms** |

---

## 6. Automação de Testes

| ID | Condição | Resultado Esperado | Camada |
|----|-----------|--------------------|---------|
| 1  | Executar testes automatizados de cadastro de usuários e login de usuários | Todos os cenários devem passar com status esperado | API |
| 2  | Automatizar criação de pedidos válidos e inválidos | Retornar os códigos de status esperados conforme regra | API |

---

## 7. Mapeamento dos Dados de Teste

| Dado | Tipo | Responsável | Status |
|------|------|--------------|--------|
| Usuário ativo | Massa de teste | Weberth(QA)|Em criação  |
| Usuário inativo | Massa de teste | Weberth(QA)| Em criação |
| Pedido válido | Massa de teste | Weberth(QA) | ⏳ Em criação |
| Pedido inválido (produto inexistente) | Massa de teste | Weberth(QA) | ⏳ Em criação |

---

## 8. Defeitos Conhecidos

| ID | Defeito | Camada |
|----|----------|---------|
| | | API |
| | | API |
