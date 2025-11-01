
# SISTEMA DE GESTÃO DE ALUGUEL DE TRAJES FINOS  


## 🧩 ÉPICO 01 — Gestão de Usuários e Perfis de Acesso  

**Objetivo:** Controlar quem pode acessar o sistema e definir permissões específicas por tipo de usuário.  

---

### **US01 – Cadastro e Gestão de Usuários**  
**Como** administrador  
**Quero** cadastrar, editar e desativar usuários (administradores, atendentes e alfaiates)  
**Para** controlar o acesso e manter a segurança do sistema.  

**Regras de Negócio**  
- Apenas administradores podem cadastrar usuários.  
- O primeiro usuário padrão é `weberth.machado` (administrador).  
- Cada usuário deve ter um perfil obrigatório: Administrador, Atendente ou Alfaiate.  
- Usuários inativos não podem fazer login.  

**Critérios de Aceitação (formato BDD)**  
**CA01.1** - **Dado** que um administrador está logado, **quando** ele cadastrar um novo usuário, **então** o sistema deve validar se o login já existe.  
**CA01.2** - **Dado** que um administrador cria um usuário, **quando** ele salva o cadastro, **então** o sistema deve exigir login e senha obrigatórios.  
**CA01.3** - **Dado** que um usuário foi desativado, **quando** ele tentar acessar o sistema, **então** o sistema deve negar o login.  

---

## 👥 ÉPICO 02 — Cadastro e Gestão de Pessoas (Clientes)  

**Objetivo:** Registrar dados completos de clientes físicos ou jurídicos.  

---

### **US02 – Cadastro de Clientes**  
**Como** atendente ou administrador  
**Quero** cadastrar e editar dados de clientes  
**Para** manter o histórico e as informações corretas para novos pedidos.  

**Regras de Negócio**  
- Campos obrigatórios: Tipo (Física/Jurídica), Nome, Telefone, Endereço (CEP, Estado, Cidade, Logradouro, Número).  
- CPF/CNPJ é opcional, mas deve validar formato se informado.  
- CEP deve seguir o padrão `XXXXX-XXX`.  
- Campo “número” deve aceitar apenas números ou “S/N”.  
- Deve ser possível adicionar múltiplos telefones.  
- Clientes podem ser marcados como ativos/inativos.  

**Critérios de Aceitação (formato BDD)**  
- **Dado** que um atendente ou administrador está logado, **quando** cadastrar um cliente, **então** o sistema deve validar formato de CPF/CNPJ, CEP e telefone.  
- **Dado** que um cliente possui pedidos anteriores, **quando** ele for acessado, **então** o sistema deve exibir seus três últimos pedidos.  
- **Dado** que há vários clientes cadastrados, **quando** o usuário buscar por nome, CPF ou CNPJ, **então** o sistema deve retornar os resultados correspondentes.  

---

## 👗 ÉPICO 03 — Catálogo de Produtos  

**Objetivo:** Permitir o cadastro flexível de produtos (roupas e acessórios), suas categorias e características.  

---

### **US03 – Cadastro de Produtos**  
**Como** administrador  
**Quero** cadastrar produtos e suas características específicas  
**Para** vinculá-los a pedidos e gerenciar o estoque de trajes e acessórios.  

**Regras de Negócio**  
- Categorias principais: “Roupas” e “Acessórios”.  
- Subcategorias de roupas: Masculino/Feminino, Adulto/Infantil.  
- Atributos variáveis por tipo (ex: Tamanho, Cor, Tecido, Modelo, Corte, Marca).  
- Acessórios padrão: apenas Feminino.  
- Sistema deve ser flexível para novos tipos de produto.  

**Critérios de Aceitação (formato BDD)**  
- **Dado** que o administrador está logado, **quando** cadastrar um produto, **então** o sistema deve exigir categoria e subcategoria válidas.  
- **Dado** que o produto já existe, **quando** o administrador tentar cadastrar novamente, **então** o sistema deve impedir duplicação.  
- **Dado** que há produtos cadastrados, **quando** o administrador filtrar por categoria, **então** o sistema deve listar apenas os correspondentes.  

---

## 📦 ÉPICO 04 — Gestão de Pedidos  

**Objetivo:** Gerenciar todo o ciclo de locação — do cadastro ao retorno dos produtos.  

---

### **US04 – Cadastro de Pedido**  
**Como** atendente  
**Quero** cadastrar pedidos com informações do cliente, produtos e evento  
**Para** controlar locações e ajustes.  

**Regras de Negócio**  
- Número do pedido é gerado automaticamente.  
- Deve registrar: nome do pedido, cliente, data do evento, data de retirada e ajuste, produtos, observações, valor pago e forma de pagamento.  
- Valor pago deve ser maior que 0,01.  
- Não pode marcar “Quitado” sem forma de pagamento definida.  

**Critérios de Aceitação (formato BDD)**  
- **Dado** que o atendente está criando um pedido, **quando** ele tentar salvar, **então** o sistema deve validar todos os campos obrigatórios.  
- **Dado** que o pedido inclui produtos com ajustes, **quando** o pedido for exibido, **então** os produtos com ajustes devem ser destacados.  
- **Dado** que o atendente informa valores e formas de pagamento, **quando** ele salvar o pedido, **então** o sistema deve calcular o valor total e armazenar corretamente.  

---

### **US05 – Alterar Status do Pedido**  
**Como** atendente  
**Quero** alterar o status do pedido conforme o andamento  
**Para** acompanhar todo o fluxo da locação.  

**Regras de Negócio**  
- Status: “Pedido cadastrado”, “Na costura”, “Fazendo”, “Entregar para o cliente”, “Entregue para o cliente”, “Devolvido pelo cliente”, “Cancelado”.  
- “Entregue para o cliente” exige pedido quitado.  
- Se entrega sem quitação, registrar “Combinado pagar na devolução” (não editável).  
- Pedido quitado não pode ser cancelado.  

**Critérios de Aceitação (formato BDD)**  
- **Dado** que o pedido não está quitado, **quando** o atendente tentar marcar como entregue, **então** o sistema deve solicitar confirmação.  
- **Dado** que um pedido já foi quitado, **quando** o atendente tentar cancelar, **então** o sistema deve impedir a operação.  
- **Dado** que o status é alterado, **quando** a modificação é salva, **então** o sistema deve registrar a auditoria.  

---

### **US06 – Auditoria de Pedido**  
**Como** administrador ou atendente  
**Quero** ver o histórico de alterações de cada pedido  
**Para** garantir rastreabilidade e controle de mudanças.  

**Regras de Negócio**  
- Registrar usuário, data e hora de toda alteração de status, pagamento e valor.  
- Registrar também quem criou o pedido.  

**Critérios de Aceitação (formato BDD)**  
- **Dado** que o atendente altera o status de um pedido, **quando** a ação for concluída, **então** o sistema deve gravar o usuário, data e hora da mudança.  
- **Dado** que o administrador consulta o pedido, **quando** visualizar a auditoria, **então** deve ver todas as alterações listadas cronologicamente.  

---

### **US07 – Listagem de Pedidos**  
**Como** atendente  
**Quero** visualizar pedidos organizados por data e status  
**Para** planejar entregas e acompanhamento de locações.  

**Regras de Negócio**  
- Exibir pedidos da data atual até o próximo sábado (por padrão).  
- Alfaiates visualizam apenas pedidos “Na costura” ou “Fazendo”.  
- Atendentes visualizam todos os pedidos.  

**Critérios de Aceitação (formato BDD)**  
- **Dado** que o atendente acessa a listagem, **quando** abrir a tela, **então** o sistema deve exibir os pedidos da semana.  
- **Dado** que o atendente abre um pedido, **quando** retornar à lista, **então** o sistema deve manter a posição anterior.  

---

## ✂️ ÉPICO 05 — Fluxo do Alfaiate  

**Objetivo:** Permitir que o alfaiate acompanhe e atualize o andamento dos ajustes.  

---

### **US08 – Gestão de Pedidos pelo Alfaiate**  
**Como** alfaiate  
**Quero** ver e atualizar os pedidos em costura  
**Para** acompanhar e sinalizar o progresso dos ajustes.  

**Regras de Negócio**  
- Alfaiate vê apenas pedidos “Na costura” e “Fazendo”.  
- Pode alterar status para “Fazendo” ou “Entregar para o cliente”.  
- Pode editar apenas o campo “Observações gerais”.  

**Critérios de Aceitação (formato BDD)**  
- **Dado** que o alfaiate está logado, **quando** acessar seus pedidos, **então** o sistema deve listar apenas os com status “Na costura” e “Fazendo”.  
- **Dado** que o alfaiate está trabalhando em um pedido, **quando** atualizar o status para “Fazendo”, **então** o sistema deve registrar essa mudança.  
- **Dado** que o alfaiate deseja adicionar comentários, **quando** editar o campo de observações, **então** o sistema deve permitir salvar apenas esse campo.  

---

## 🔐 ÉPICO 06 — Autenticação e Segurança  

**Objetivo:** Garantir login seguro e controle de permissões por tipo de usuário.  

---

### **US09 – Autenticação via JWT**  
**Como** usuário do sistema  
**Quero** realizar login com autenticação segura  
**Para** acessar as funcionalidades de acordo com meu perfil.  

**Regras de Negócio**  
- Autenticação via JWT implementada no middleware.  
- Cada perfil só acessa endpoints permitidos.  

**Critérios de Aceitação (formato BDD)**  
- **Dado** que o usuário informa login e senha corretos, **quando** realizar o login, **então** o sistema deve gerar e retornar um token JWT.  
- **Dado** que o usuário tenta acessar um endpoint sem permissão, **quando** enviar o token, **então** o sistema deve negar o acesso com status apropriado.  
- **Dado** que o usuário faz logout, **quando** encerrar a sessão, **então** o token deve ser invalidado.  

---

## 🧱 ÉPICO 07 — Estrutura Técnica e Documentação  

**Objetivo:** Garantir que a API esteja documentada, organizada e mantenha boas práticas de arquitetura.  

---

### **US10 – Estruturação da API e Swagger**  
**Como** desenvolvedor  
**Quero** acessar a documentação e arquitetura da API  
**Para** entender e manter o sistema corretamente.  

**Regras de Negócio**  
- API dividida em camadas: `routes`, `controllers`, `services`, `models`.  
- Dados armazenados em banco em memória.  
- Documentação com Swagger em `/swagger`.  
- Swagger deve incluir modelos JSON e status codes.  
- Criar arquivo README com instruções do projeto.  

**Critérios de Aceitação (formato BDD)**  
- **Dado** que a API está implementada, **quando** o desenvolvedor acessar `/swagger`, **então** deve visualizar todos os endpoints disponíveis.  
- **Dado** que o Swagger está configurado, **quando** for renderizado, **então** deve exibir exemplos de requisição e resposta com status HTTP.  
- **Dado** que o projeto é clonado, **quando** o desenvolvedor abrir o README, **então** deve encontrar instruções de execução e dependências.  
