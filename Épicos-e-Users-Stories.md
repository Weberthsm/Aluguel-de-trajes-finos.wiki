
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
- Cada usuário deve ter um perfil obrigatório: Administrador, Atendente ou Alfaiate.  
- Usuários inativos não podem fazer login.  

**Critérios de Aceitação**  

| Critério | Descrição |
|-----------|------------|
| **CA01.1** | **DADO** que um administrador está logado<br>**QUANDO** ele cadastrar um novo usuário<br>**ENTÃO** o sistema deve validar se o login já existe |
| **CA01.2** | **DADO** que um administrador cria um usuário<br>**QUANDO** o usuário criado for acessar o sistema<br>**ENTÃO** o sistema deve exigir login e senha obrigatórios |
| **CA01.3** | **DADO** que um usuário foi desativado<br>**QUANDO** ele tentar acessar o sistema<br>**ENTÃO** o sistema deve negar o login |
| CA01.3 | DADO que um usuário não é administrador<br>QUANDO ele tentar cadastrar um novo usuário<br>ENTÃO o sistema deve negar a operação e exibir mensagem "Apenas administradores podem cadastrar usuários"|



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
- CPF/CNPJ é obrigatório observando o Tipo (Física/Jurídica), deve verificar se é considerado como válido.  
- CEP deve seguir o padrão `XXXXX-XXX`.  
- Campo “número” deve aceitar apenas números ou “S/N” quando especificar que o endereço é sem número.  
- Deve ser possível adicionar múltiplos telefones.  
- Clientes podem ser marcados como ativos/inativos.  

**Critérios de Aceitação**  
| Critério | Descrição |
|-----------|------------|
| **CA02.1** | **DADO** que um atendente ou administrador está logado<br>**QUANDO** cadastrar ou editar um cliente<br>**ENTÃO** o sistema deve validar formato de CPF/CNPJ, CEP e telefone |
| **CA02.2** | **DADO** que um cliente possui pedidos anteriores<br>**QUANDO** ele for acessado<br>**ENTÃO** o sistema deve exibir seus três últimos pedidos |
| **CA02.3** | **DADO** que há vários clientes cadastrados<br>**QUANDO** o usuário buscar por nome, CPF ou CNPJ<br>**ENTÃO** o sistema deve retornar os resultados correspondentes |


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
- O Sistema deve ser flexível para atributos variáveis do produto (ex: Tamanho, Cor, Tecido, Modelo, Corte, Marca).  
- Acessórios padrão: por padrão ser definido como Feminino.  
 

**Critérios de Aceitação**  

| Critério | Descrição |
|-----------|------------|
| **CA03.1** | **DADO** que o administrador está logado<br>**QUANDO** cadastrar um produto<br>**ENTÃO** o sistema deve exigir categoria e subcategoria válidas |
| **CA03.2** | **DADO** que o produto já existe<br>**QUANDO** o administrador tentar cadastrar com mesmo nome<br>**ENTÃO** o sistema deve impedir duplicação |
| **CA03.3** | **DADO** que há produtos cadastrados<br>**QUANDO** o administrador filtrar por categoria<br>**ENTÃO** o sistema deve listar apenas os correspondentes |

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
- Deve registrar: nome do pedido, cliente, data do evento, data de retirada, ajustes no produto, se houver; produtos, observações gerais do pedido, se houver; valor pago e forma de pagamento.  
- Valor pago deve ser maior que 0,01, quando informado.
- Permite gravar um valor pago mesmo marcado como "Não Quitado".  
- Não pode marcar “Quitado” sem forma de pagamento definida.
- Não pode marcar "Quitado" sem informar um valor pago.  
- Um cliente inativo não pode ser selecionado em um pedido. 

**Critérios de Aceitação**  

| Critério | Descrição |
|-----------|------------|
| **CA04.1** | **DADO** que o atendente está criando um pedido<br>**QUANDO** ele tentar salvar<br>**ENTÃO** o sistema deve validar todos os campos obrigatórios |
| **CA04.2** | **DADO** que o pedido inclui produtos com ajustes<br>**QUANDO** o pedido for exibido<br>**ENTÃO** os produtos com ajustes especificados devem ser destacados |
| **CA04.3** | **DADO** que o atendente informa valor e forma de pagamento<br>**QUANDO** ele salvar o pedido<br>**ENTÃO** o sistema deve validar que o valor pago é maior que zero |


---

### **US05 – Alterar Status do Pedido**  
**Como** atendente  
**Quero** alterar o status do pedido conforme o andamento  
**Para** acompanhar todo o fluxo da locação.  

**Regras de Negócio**  
- Status: “Pedido cadastrado”, “Entregue para o cliente”, “Devolvido pelo cliente”, “Cancelado”.  

“Pedido cadastrado”, Estado inicial do pedido.

“Entregar para o cliente”, Estado que foi definido pelo alfaiate mas que o atendente também pode selecionar.

- “Entregue para o cliente” verifica se o pedido está quitado. Se entrega sem quitação, registrar no pedido “Combinado pagar na devolução” (não editável).  
- Pedido quitado não pode ser cancelado.  

“Devolvido pelo cliente”, Quando o cliente devolve os produtos alugados. É obrigatório o pedido estar quitado. 

**Critérios de Aceitação**  
| Critério | Descrição |
|-----------|------------|
| **CA05.1** | **DADO** que o pedido não está quitado<br>**QUANDO** o atendente tentar marcar como “Entregar para o cliente”<br>**ENTÃO** o sistema deve solicitar confirmação |
| **CA05.2** | **DADO** que um pedido já foi quitado<br>**QUANDO** o atendente tentar cancelar<br>**ENTÃO** o sistema deve impedir a operação |
| **CA05.3** | **DADO** que o pedido não está quitado<br>**QUANDO** o atendente tentar marcar como “Devolvido pelo cliente”<br>**ENTÃO** o sistema deve exigir status "Quitado" |
 

---

### **US06 – Auditoria de Pedido**  
**Como** administrador ou atendente  
**Quero** ver o histórico de alterações de cada pedido  
**Para** garantir rastreabilidade e controle de mudanças.  

**Regras de Negócio**  
- Registrar usuário, data e hora de toda alteração de status, pagamento e valor.  
- Registrar também quem criou o pedido.  

**Critérios de Aceitação**  
| Critério | Descrição |
|-----------|------------|
| **CA06.1** | **DADO** que o atendente altera o status de um pedido<br>**QUANDO** a ação for concluída<br>**ENTÃO** o sistema deve gravar o usuário, data e hora da mudança |
| **CA06.2** | **DADO** que o administrador consulta o pedido<br>**QUANDO** visualizar a auditoria<br>**ENTÃO** deve ver todas as alterações listadas cronologicamente |


---

### **US07 – Listagem de Pedidos**  
**Como** atendente  
**Quero** visualizar pedidos organizados por data e status  
**Para** planejar entregas e acompanhamento de locações.  

**Regras de Negócio**  
- Exibir pedidos da data atual até o próximo sábado (por padrão) mas podem personalizar um intervalo de datas.  
- Alfaiates visualizam apenas pedidos “Na costura” ou “Fazendo”.  
- Atendentes visualizam todos os pedidos independente do status.  

**Critérios de Aceitação **  

| Critério | Descrição |
|-----------|------------|
| **CA07.1** | **DADO** que o atendente acessa a listagem<br>**QUANDO** abrir a tela<br>**ENTÃO** o sistema deve exibir os pedidos da semana ou personalizar um intervalo |
| **CA07.2** | **DADO** que o atendente abre os detalhes de um pedido<br>**QUANDO** retornar à lista<br>**ENTÃO** o sistema deve manter a posição anterior |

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

**Critérios de Aceitação **  

| Critério | Descrição |
|-----------|------------|
| **CA08.1** | **DADO** que o alfaiate está logado<br>**QUANDO** acessar seus pedidos<br>**ENTÃO** o sistema deve listar apenas os com status “Na costura” e “Fazendo” |
| **CA08.2** | **DADO** que o alfaiate está trabalhando em um pedido<br>**QUANDO** atualizar o status para “Fazendo”<br>**ENTÃO** o sistema deve registrar essa mudança |
| **CA08.3** | **DADO** que o alfaiate deseja adicionar comentários<br>**QUANDO** editar o campo de observações<br>**ENTÃO** o sistema deve permitir salvar apenas esse campo |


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

**Critérios de Aceitação **  

| Critério | Descrição |
|-----------|------------|
| **CA09.1** | **DADO** que o usuário informa login e senha corretos<br>**QUANDO** realizar o login<br>**ENTÃO** o sistema deve gerar e retornar um token JWT |
| **CA09.2** | **DADO** que o usuário tenta acessar um endpoint sem permissão<br>**QUANDO** enviar o token<br>**ENTÃO** o sistema deve negar o acesso com status apropriado |
| **CA09.3** | **DADO** que o usuário faz logout<br>**QUANDO** encerrar a sessão<br>**ENTÃO** o token deve ser invalidado |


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

**Critérios de Aceitação **  

| Critério | Descrição |
|-----------|------------|
| **CA10.1** | **DADO** que a API está implementada<br>**QUANDO** o desenvolvedor acessar `/swagger`<br>**ENTÃO** deve visualizar todos os endpoints disponíveis |
| **CA10.2** | **DADO** que o Swagger está configurado<br>**QUANDO** for renderizado<br>**ENTÃO** deve exibir exemplos de requisição e resposta com status HTTP |
| **CA10.3** | **DADO** que o projeto é clonado<br>**QUANDO** o desenvolvedor abrir o README<br>**ENTÃO** deve encontrar instruções de execução e dependências |

