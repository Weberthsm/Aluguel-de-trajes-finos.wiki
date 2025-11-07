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
| US01.02     | Listar Usuário                      | Baixo        |
| US01.03     | Editar Usuário                      | Baixo        |
| US01.04     | Desativar Usuário                   | baixo        |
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
| 1  |  Validar que administradores podem cadastrar usuários com dados válidos   | **201 - Usuário é cadastrado e deve exibir mensagem de confirmação do cadastro** | API |
| 2  | Validar que usuário com dados inválidos não é cadastrado | **400 - Usuário não é cadastrado e deve informar que os dados estão inválidos** | API |
| 3  | Email deve ser único| **400 - Usuário não é cadastrado e deve informar que e-mail já está em uso** | API |
| 4  | Email deve ter formato válido| **400 - Usuário não cadastrado e deve informar que o formato do e-mail está inválido** | API |
| 5  | Nome do usuário deve ser único | **400 -  Usuário não é cadastrado e deve informar que nome de usuário já está em uso** | API |
| 6 | Validar que perfis diferente de administradores não podem cadastrar usuários| **403 - acesso negado e deve informar que o aceso não foi autorizado** | API |


---

### US01.02 - Listar Usuários

| ID | Condição | Resultado Esperado | Camada |
|----|-----------|--------------------|---------|
| 1  | Validar que listou usuários com respectivos dados para o administrador| **200 - deve listar os dados solicitados** | API |
| 2  | Validar que usuários diferentes de administradores não podem listar usuários| **403 - deve ter o acesso negado e informar que o aceso não foi autorizado** | API |

---

### US01.02 - Editar Usuário

| ID | Condição | Resultado Esperado | Camada |
|----|-----------|--------------------|---------|
| 1  | Validar que usuários diferentes de administradores não podem editar usuários| **403 - deve ter o acesso negado e informar que o aceso não foi autorizado** | API |
| 2  | Validar que e-mail e username continuam únicos, dados desejados foram atualizados e o histórico de auditoria gravados após salvar alterações| **200 - deve informar que os dados foram atualizados** | API |

---

### US01.04 - Desativar Usuário

| ID | Condição | Resultado Esperado | Camada |
|----|-----------|--------------------|---------|
| 1  | Validar que usuário inativo não faz login  | **403 - Acesso negado e não deve receber token** | API |
| 2  | Validar que usuários ativos podem fazer login | **200 - Login permitido e deve receber token jwt** | API |

---

### US01.04 - Autenticar Usuário

| ID | Condição | Resultado Esperado | Camada |
|----|-----------|--------------------|---------|
| 1  | Login com dados obrigatórios ausentes ou inválidos| **400 - Não recebe token e deve orientar o usuário informar os dados necessários** | API |
| 2  | Login com  token expirado| **401 - Não recebe tokem e deve indicar  que o token está expirado ** | API |
| 2  | Login com usuário inexistente | **401 - Não recebe tokem e deve indicar que as credenciais são inválidas** | API |

---

### US02.01 - Cadastrar Cliente

| ID | Condição | Resultado Esperado | Camada |
|----|-----------|--------------------|---------|
| 1  | Validar que usuários diferentes de administradores e atendentes **não** podem cadastrar clientes| **403 - acesso negado e informar que o aceso não foi autorizado** | API |
| 2  | Validar que administradores e atendentes podem cadastrar clientes| **201 - deve informar que cliente foi cadastrado ** | API |
| 3  | Validar que não permite criar cliente com dados obrigatórios ausentes ou inválidos| **400 - cliente não cadastrado e deve informar que os dados estão inválidos apresentando quais são os dados obrigatórios** | API |
| 4  | Validar que não permite criar cliente com cpf ou CNPJ inválidos| **400 - cliente não cadastrado e deve informar que o CPF ou CNPJ é inválido** | API |
| 5  | Validar que não permite criar cliente com cadastro duplicado considerando cpf ou CNPJ | **400 - cliente não cadastrado e deve informar que CPF ou CNPJ já está em uso** | API |
| 6  | Validar Campo “número” deve aceitar apenas números inteiros | **400 - cliente não cadastrado e deve informar que deve preencher o número** | API |
| 7  | Validar que campo “número” deve aceitar “S/N” apenas quando especificar que o endereço é sem número. | **400 - cliente não é cadastrado quando não marcar a flag indicando que não tem número** | API |
| 8  | Validar que é possível adicionar múltiplos telefones | **O sistema deve cadastrar quantos números de telefones desejar** | API |
| 9  | Validar que CEP está seguindo o padrão XXXXX-XXX.(Gravação ou exibição?)| **400 - cliente não cadastrado caso não esteja dentro do padrão desejado** | API |
| 10  | Validar que Clientes podem ser marcados como ativos/inativos| ** O sistema deve permitir cadastrar clientes ativos e inativos** | API |

---

### US04.01 - Cadastrar produto

| ID | Condição | Resultado Esperado | Camada |
|----|-----------|--------------------|---------|
| 1  | Validar que usuários diferentes de administradores **não** podem cadastrar produtos| **403 - acesso negado e informar que o acesso não foi autorizado** | API |
| 2  | Validar que usuários administradores **podem cadastrar produtos** ao informar dados válidos|**201 - deve retornar todos os dados fornecidos e informar que produto foi cadastrado**  | API |
| 3  | Validar que Não deve cadastrar produtos duplicados, com nome, categoria e subcategoria iguais|**400 ou 409 - deve informar que o produto já está cadastrado**  | API |
| 3  | Validar que sistema é flexível e permite atributos variáveis do produto onde um um produto pode ter diferentes características entre si. Ex: Tamanho, Cor, Tecido, Modelo, Corte, Marca|**deve cadastrar e retornar o produto e seus respectivos atributos informados de acordo com cada produto**  | API |


### US04.01 - Cadastrar Pedido

| ID | Condição | Resultado Esperado | Camada |
|----|-----------|--------------------|---------|
| 1  | validar que o número do pedido é gerado automaticamente | **deve gerar automaticamente o número do pedido ao salvá-lo **  | API |
| 2  | Cadastrar pedido com usuário e todos os dados do pedido, obrigatórios e não obrigatórios válidos | **201 - deve informar que pedido foi cadastrado**  | API |
| 3  | Validar que **não** permite cadastrar pedido com produto inválido | **400 - indicar que produto específico não existe** | API |
| 4  | Validar que O pedido pode receber um valor maior que zero e não ser obrigado a definir como quitado. | **400 - indicar que produto específico não existe** | API |
| 5  | Validar que O pedido pode ser criado sem obrigar definir um valor pago. | **deve cadastrar o pedido mesmo sem definir uma valor pago** | API |
| 6  | Validar que O pedido pode ser criado e definido como quitado desde que informe um valor pago maior que zero| **consegir definir como quitado** | API |
| 7 | Validar que Um cliente inativo não pode ser vinculado em um pedido| **não permitir cadastrar um pedido para um cliente inativo** | API |


---

## 4. Missões de Teste Exploratório


**Explore** o cadastro de pedidos<br>
**Com** Heurísticas de Sabedoria em Testes baseadas no material da Test Obsessed, Test Heuristics Cheat Sheet Heuristics & Frameworks, com ideias de Elisabeth Hendrickson, James Lyndsay, and Dale Emery 
**Para** descobrir se o software lida bem com situações onde o usuário tenta ações contrárias a regra de negócios


---

## 5. Testes Não Funcionais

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
| Usuário ativo | Massa de teste | Weberth(QA)|Criado  |
| Usuário inativo | Massa de teste | Weberth(QA)| Criado |
| Pedido válido | Massa de teste | Weberth(QA) | Criado |
| Pedido inválido (produto inexistente) | Massa de teste | Weberth(QA) | Criado  |

---

## 8. Defeitos Conhecidos

| ID   | Defeito                                      | Camada |
|------|----------------------------------------------|---------|
| 001  | Mensagens de erros genéricas     | API     |
| 002  | Exceções  não tratadas            | API     |
| 003  | Aceita e-mail com formato inválido            | API     |
| 004  | Aceita nome de usuário duplicado            | API     |
| 005  | Aceita pedidos duplicados            | API     |
| 006  | Aceita cadastro de clientes duplicados          | API     |
