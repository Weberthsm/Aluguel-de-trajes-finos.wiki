
# 📘 SISTEMA DE GESTÃO DE ALUGUEL DE TRAJES FINOS  

---

## 🧩 ÉPICO 01 — Gestão de Usuários e Perfis  

---

### **US01.01 – Cadastrar Usuário**  
**Critério de Prioridade:** 🔴 Alta  
**Descrição:**  
Como administrador, quero cadastrar novos usuários com seus perfis de acesso, para controlar quem pode acessar o sistema e definir suas permissões.  

**Regras de Negócio**  
- Apenas administradores podem cadastrar novos usuários.
- O e-mail de usuário deve ser único
- O nome de usuário deve ser único
- Perfis disponíveis: Administrador, Atendente e Alfaiate.  

**Critérios de Aceitação**  
- **Dado** que o administrador está logado, **quando** cadastrar um novo usuário, **então** o sistema deve validar se o login já existe e não permitir cadastro duplicado.  
- **Dado** que os campos obrigatórios estão preenchidos, **quando** o administrador salvar, **então** o sistema deve registrar o novo usuário com o perfil informado, nome de usuário, e-mail, senha e definir como ativo ou inativo. 

---
### **US01.02 – listar Usuários**  
**Critério de Prioridade:** 🟡 Média  
**Descrição:**  
Como administrador, quero listar usuários com seus perfis de acesso cadastrados para acompanhar quem pode acessar o sistema.  

**Regras de Negócio**  
- Apenas administradores podem listar usuários.  

**Critérios de Aceitação **  
- **Dado** que o administrador está logado, **quando** listar usuários, **então** o sistema deve listar o tipo de perfil, nome de usuário, e-mail e se está ativo ou inativo.   

---

### **US01.03 – Editar Usuário**  
**Critério de Prioridade:** 🟡 Média  
**Descrição:**  
Como administrador, quero editar os dados de um usuário existente, para atualizar informações de login, senha ou tipo de perfil.  

**Regras de Negócio**  
- Apenas administradores podem editar usuários.  
- Alterações devem ser registradas com data, hora e usuário responsável.  

**Critérios de Aceitação**  
- **Dado** que o administrador está logado, **quando** editar as informações de um usuário, **então** o sistema deve validar se o login continua único.  
- **Dado** que as alterações são salvas, **quando** o administrador confirmar, **então** o sistema deve atualizar o cadastro e registrar o histórico de alteração.  

---

### **US01.04 – Desativar Usuário**  
**Critério de Prioridade:** 🟡 Média  
**Descrição:**  
Como administrador, quero desativar usuários que não devem mais ter acesso ao sistema, para manter a segurança e o controle de acessos.  

**Regras de Negócio**  
- Usuários desativados não podem autenticar no sistema.  
- O status de ativo/inativo deve ser visível na listagem de usuários.  

**Critérios de Aceitação**  
- **Dado** que o administrador seleciona um usuário ativo, **quando** “Desativar”, **então** o sistema deve alterar o status para inativo.  
- **Dado** que o usuário está inativo, **quando** ele tentar realizar login, **então** o sistema deve negar o acesso.  

---

### **US01.05 – Autenticar Usuário**  
**Critério de Prioridade:** 🔴 Alta  
**Descrição:**  
Como usuário do sistema, quero fazer login utilizando minhas credenciais, para acessar as funcionalidades conforme meu perfil.  

**Regras de Negócio**  
- Autenticação deve ser feita por JWT.  
- Cada perfil de usuário acessa apenas funcionalidades permitidas para o seu perfil.  

**Critérios de Aceitação**  
- **Dado** que o usuário informa login e senha válidos, **quando** realizar o login, **então** o sistema deve gerar e retornar um token JWT.  
- **Dado** que o usuário possui perfil restrito, **quando** tentar acessar uma rota não permitida, **então** o sistema deve retornar acesso negado.  

---

## 👥 ÉPICO 02 — Cadastro e Gestão de Clientes  

---

### **US02.01 – Cadastrar Cliente**  
**Critério de Prioridade:** 🔴 Alta  
**Descrição:**  
Como atendente ou administrador, quero cadastrar um cliente, para registrar suas informações e associá-lo aos pedidos.  

**Regras de Negócio**  

- Campos obrigatórios: Tipo (Física/Jurídica), Nome, Telefone, Endereço (CEP, Estado, Cidade, Logradouro, Número).  
- CPF/CNPJ é obrigatório observando o Tipo (Física/Jurídica), deve verificar se é considerado como válido.  
- Campo “número” deve aceitar apenas números ou “S/N” quando especificar que o endereço é sem número.
- Deve ser possível adicionar múltiplos telefones
- CEP deve seguir o padrão `XXXXX-XXX`.  
- Clientes podem ser marcados como ativos/inativos.
- Cada cadastro deve ser único por CPF/CNPJ

**Critérios de Aceitação**  
- **Dado** que o atendente está logado, **quando** preencher e salvar os dados, **então** o sistema deve validar CPF/CNPJ, CEP e telefones.  
- **Dado** que o cliente foi cadastrado, **quando** salvar, **então** o sistema deve armazenar os dados e disponibilizá-los para seleção em pedidos.  
- **Dado** que o 
---

### **US02.02 – Editar Cliente**  
**Critério de Prioridade:** 🟡 Média  
**Descrição:**  
Como atendente ou administrador, quero editar os dados de um cliente existente, para corrigir ou atualizar suas informações.  

**Regras de Negócio**  
- Apenas usuários com perfil de atendente ou administrador podem editar.  
- Alterações devem ser auditadas.  

**Critérios de Aceitação**  
- **Dado** que o cliente existe, **quando** o atendente ou administrador editar e salvar as alterações, **então** o sistema deve atualizar as informações e registrar a auditoria.  
- **Dado** que o usuário existe, **quando** o atendente ou administrador editar e tentar salvar as informações , **então** o sistema deve validar que o cadastro continua único.

---

### **US02.03 – Consultar Cliente e Histórico de Pedidos**  
**Critério de Prioridade:** 🟡 Média  
**Descrição:**  
Como atendente, quero visualizar os dados do cliente e os últimos pedidos realizados, para acompanhar o histórico de locações.  

**Regras de Negócio**  
- Deve ser possível visualizar os três últimos pedidos.
- Deve haver filtro por ano dos pedidos.  

**Critérios de Aceitação**  
- **Dado** que o cliente tem pedidos anteriores, **quando** o atendente abrir o cadastro, **então** o sistema deve exibir os três últimos pedidos e ao solicitar “Ver mais” deve listar mais 3 pedidos.  
- **Dado** que o atendente desejar “Ver mais”, **quando** houver mais registros, **então** o sistema deve carregar mais pedidos em sequência.

 
---

## 👗 ÉPICO 03 — Catálogo de Produtos  

---

### **US03.01 – Cadastrar Produto**  
**Critério de Prioridade:** 🔴 Alta  
**Descrição:**  
Como administrador, quero cadastrar produtos com suas categorias e características especificas, para disponibilizá-los para locação.  

**Regras de Negócio**  
- Categorias principais: Roupas e Acessórios.  
- Subcategorias variam conforme o tipo de produto(Subcategorias de roupas: Masculino/Feminino, Adulto/Infantil).
- O Sistema deve ser flexível para atributos variáveis do produto (ex: Tamanho, Cor, Tecido, Modelo, Corte, Marca). 
- Não deve cadastrar produtos duplicados, com nome, categoria e subcategoria iguais.
- **Deve permitir informar no cadastro a quantidade do produto existente**   

**Critérios de Aceitação** 
 
- **Dado** que o administrador está logado, **quando** cadastrar um produto com todos os campos preenchidos, **então** o sistema deve salvar o item no catálogo.  

Cadastrar vestido feminino longo

  Dado que eu tenho as informações de um vestido feminino longo com os seguintes dados:
   | Category | Gender   | Type   | Subtype | Name                  | Modelo | Cor  | Corte      | Classification |
|-----------|----------|--------|---------|------------------------|--------|------|-------------|----------------|
| Roupas    | Feminino | Vestido| Longo   | Vestido Azul Elegante  | Sereia | Azul | Saia solta | Adulto         |

  Quando eu enviar os dados para o sistema
  Então o sistema deve cadastrar o vestido com sucesso e retornar os dados do vestido cadastrado

Cadastrar acessório feminino (bolsa)

  Dado que eu tenho as informações de uma bolsa feminina com os seguintes dados:

| Category   | Gender   | Type  | Name            | Cor     | Marca | Classification |
|-------------|----------|-------|-----------------|---------|--------|----------------|
| Acessórios  | Feminino | Bolsa | Clutch Dourada  | Dourado | Luxo   | Adulto         |


  Quando eu enviar os dados para o sistema
  Então o sistema deve cadastrar a bolsa com sucesso e retornar os dados da bolsa cadastrada

 Cadastrar calça masculina

  Dado que eu tenho as informações de uma calça masculina com os seguintes dados:

| Category | Gender    | Type  | Name               | Tamanho | Cor   | Tipo de Tecido | Classification |
|-----------|-----------|-------|--------------------|----------|-------|----------------|----------------|
| Roupas    | Masculino | Calça | Calça Social Preta | 42       | Preto | Gabardine      | Adulto         |


  Quando eu enviar os dados para o sistema
  Então o sistema deve cadastrar a calça com sucesso e retornar os dados da calça cadastrada

- **Dado** que o produto já existe, **quando**  o administrador tentar cadastrar com mesmo nome, categoria e subcategoria, **então** o sistema deve exibir mensagem informativa e impedir duplicação.  

---

### **US03.02 – Listar e Filtrar Produtos**  
**Critério de Prioridade:** 🟡 Média  
**Descrição:**  
Como administrador, quero visualizar e filtrar os produtos cadastrados, para gerenciar facilmente o estoque de trajes e acessórios.  


**Regras de Negócio**  
- Deve permitir filtrar Id, Categoria, Gênero, Tipo, Nome, Características(tamanho, cor, tipoTecido ) e Classificação
do produto.  


**Critérios de Aceitação**  
- **Dado** que há produtos cadastrados, **quando** aplicar filtros, **então** o sistema deve retornar apenas os resultados correspondentes.  

 Dado que existem os seguintes produtos:

| # | Category    | Gender    | Type       | Subtype | Name                        | Modelo   | Tamanho | Cor       | Corte       | Tipo de Tecido | Marca      | Classification |
|---|--------------|-----------|------------|----------|-----------------------------|-----------|----------|-----------|-------------|----------------|-------------|----------------|
| 1 | Roupas       | Feminino  | Vestido    | Longo    | Vestido Azul Elegante       | Sereia    | —        | Azul      | Saia solta  | —              | —           | Adulto         |
| 2 | Roupas       | Feminino  | Vestido    | Curto    | Vestido Vermelho Festa      | Evasê     | —        | Vermelho  | Acinturado  | —              | —           | Adulto         |
| 3 | Roupas       | Feminino  | Vestido    | Midi     | Vestido Floral Primavera    | Trapézio  | —        | Floral    | Reto        | —              | —           | Adulto         |
| 4 | Roupas       | Masculino | Calça      | —        | Calça Social Preta          | —         | 42       | Preto     | —           | Gabardine      | —           | Adulto         |
| 5 | Roupas       | Masculino | Calça      | —        | Calça Jeans Azul Escuro     | —         | 44       | Azul      | Reta        | Jeans          | —           | Adulto         |
| 6 | Roupas       | Masculino | Calça      | —        | Calça Chino Bege            | —         | 40       | Bege      | Slim        | Sarja          | —           | Adulto         |
| 7 | Acessórios   | Feminino  | Bolsa      | —        | Clutch Dourada              | —         | —        | Dourado   | —           | —              | Luxo        | Adulto         |
| 8 | Acessórios   | Feminino  | Bolsa      | —        | Bolsa Tote Preta Clássica   | —         | —        | Preto     | —           | Elegance       | Luxo        | Adulto         |
| 9 | Acessórios   | Feminino  | Bolsa      | —        | Bolsa Transversal Nude      | —         | —        | Nude      | —           | UrbanChic      | Luxo        | Adulto         |



  Quando enviar os filtros Roupas, Feminino, Vestido e Azul 
  Então o sistema deve retornar os dados do vestido correspondente(1)

---

## 📦 ÉPICO 04 — Gestão de Pedidos  

---

### **US04.01 – Cadastrar Pedido**  
**Critério de Prioridade:** 🔴 Alta  
**Descrição:**  
Como atendente ou administrador, quero cadastrar um pedido de locação com informações de cliente, produtos e pagamento, para gerenciar o processo de aluguel.  

**Regras de Negócio**  
- O número do pedido é gerado automaticamente.  
- O valor pago deve ser maior que zero, quando informado.
- Permite gravar um valor pago mesmo marcado como "Não Quitado".  
- Não pode marcar “Quitado” sem forma de pagamento definida.
- Não pode marcar "Quitado" sem informar um valor pago.
- Um cliente inativo não pode ser selecionado em um pedido. 
- Deve registrar: nome do pedido, cliente, data do evento, data de retirada, produtos, ajustes para cada produto, se houver ajustes a serem informados;  observações gerais do pedido, se houver; valor pago e forma de pagamento.

**Critérios de Aceitação**  
- **Dado** que o atendente preenche todos os campos, **quando** salvar, **então** o sistema deve criar o pedido com número automático.  
- **Dado** que o valor é inválido, **quando** tentar salvar, **então** o sistema deve impedir a gravação e exibir mensagem.  

---

### **US04.02 – Alterar Status do Pedido**  
**Critério de Prioridade:** 🔴 Alta  
**Descrição:**  
Como atendente ou administrador, quero alterar o status de um pedido, para acompanhar o andamento da locação.  

**Regras de Negócio**  
- Status válidos: Pedido cadastrado, Na costura, Entregar para o cliente, Entregue, Devolvido, Cancelado.  
- “Pedido cadastrado”, Estado inicial do pedido.
- "Na costura", O pedido é entregue para alfaiate.
- Entregar para o cliente”, Estado que foi definido pelo alfaiate mas que o atendente também pode selecionar.
- “Entregue para o cliente” verifica se o pedido está quitado. Se entrega sem quitação, registrar no pedido “Combinado pagar na devolução” (não editável).  
- Entregas sem quitação registram “Combinado pagar na devolução”.  
- “Devolvido pelo cliente”, Quando o cliente devolve os produtos alugados. É obrigatório o pedido estar quitado.
- Pedido cancelado, o cliente desistiu do pedido.
- Pedido quitado não pode ser cancelado.
- pedido com valor pago informado mas com status "não quitado" podem ser marcados como cancelado.

**Critérios de Aceitação**  
- **Dado** que o pedido não está quitado, **quando** o atendente tentar marcar como entregue, **então** o sistema deve solicitar confirmação.  
- **Dado** que o pedido é quitado, **quando** tentar cancelar, **então** o sistema deve impedir e exibir mensagem.  

---

### **US04.03 – Auditoria de Pedido**  
**Critério de Prioridade:** 🟡 Média  
**Descrição:**  
Como administrador ou atendente, quero visualizar a auditoria dos pedidos, para acompanhar quem alterou o quê e quando.  

**Regras de Negócio**  
- Deve registrar data, hora e usuário de todas as alterações.  

**Critérios de Aceitação **  
- **Dado** que um pedido é alterado, **quando** o sistema salva, **então** deve registrar a ação na auditoria.  
- **Dado** que o administrador consulta o pedido, **quando** abrir a aba de auditoria, **então** deve ver o histórico completo.  

---

## ✂️ ÉPICO 05 — Fluxo do Alfaiate  

---

### **US05.01 – Visualizar Pedidos Designados**  
**Critério de Prioridade:** 🔴 Alta  
**Descrição:**  
Como alfaiate, quero visualizar os pedidos designados a mim, para acompanhar os ajustes a serem realizados.  

**Regras de Negócio**  
- Exibir apenas pedidos com status “Na costura” ou “Fazendo”.  

**Critérios de Aceitação**  
- **Dado** que o alfaiate está logado, **quando** acessar seus pedidos, **então** o sistema deve listar apenas os designados a ele com os status corretos.  

---

### **US05.02 – Atualizar Status de Pedido**  
**Critério de Prioridade:** 🟡 Média  
**Descrição:**  
Como alfaiate, quero atualizar o status dos pedidos que estou ajustando, para sinalizar progresso ao atendente.  

**Regras de Negócio**  
- Alfaiate pode alterar apenas para “Fazendo” ou “Entregar para o cliente”.  

**Critérios de Aceitação**  
- **Dado** que o alfaiate finaliza os ajustes, **quando** alterar o status para “Entregar para o cliente”, **então** o sistema deve registrar a atualização.  

---