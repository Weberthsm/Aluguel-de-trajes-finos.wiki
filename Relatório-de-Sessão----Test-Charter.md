# 🧾 Relatório de Sessão  + Test Charter
*Inspirado no artigo de John Bach sobre Session-Based Test Management (2001)*  

---

### 📅 Informações da Sessão  

| Data e Hora do Início | Nome do Testador | Módulo |
|------------------------|------------------|---------|
| 07/11/2025 10:39 | Weberth Machado | Gestão de pedidos |

---

### 🎯 Test Charter  

**Missão:**  
**Explore** o cadastro de pedidos<br>
**Com** Heurísticas de Sabedoria em Testes baseadas no material da Test Obsessed, Test Heuristics Cheat Sheet Heuristics & Frameworks, com ideias de Elisabeth Hendrickson, James Lyndsay, and Dale Emery <br>
**Para** descobrir se o software lida bem com situações onde o usuário tenta ações contrárias a regra de negócios  

---

### ⏱️ Tamanho da Sessão  
**60 minutos**

---

### 📝 Notas  

> Utilize **(I)** para *Informações* e **(R)** para *Riscos identificados*.  

- **(I)** foi observado que tem um campo chamado "flags": {} e não há nada registrado na documentação sobre isso.  
- **(R)** pode ser algo relevante para o controle de alguma  operação do sistema

---

### 🐞 Defeitos  

> Liste aqui os defeitos encontrados, com uma breve descrição e impacto.  

1.  Permitiu vincular clientes inativos a pedidos
2.  Permitiu criar um pedido e marcar como quitado sem informar o valor pago.


---

### ❓ Perguntas  

> Questões levantadas durante a sessão que precisam de esclarecimento com o time de produto ou desenvolvimento.  

1. Para quê serve o campo "flags": {}, quais as regras para o seu preenchimento?
2. Ao criar um pedido é informada a quantidade de um determinado item locado. Existe algum limite de produto que um cliente pode locar?
---

### 💬 Observações Finais  
Comentários adicionais sobre o comportamento geral do sistema, ou anotações sobre futuras sessões.

** Ao cadastrar pedidos para a massa de testes foi possível cadastrar produto duplicado ao inserir um produto com mesmo nome, categoria e descrição  

---

### 💬 Fonte do Material  
Template extraído do módulo de modelagem, documentação e execução de testes da mentoria em testes de software do Júlio de Lima. Acrescentada apenas a seção observações finais.