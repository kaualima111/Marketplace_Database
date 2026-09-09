# 📦 Marketplace Database

Projeto de banco de dados relacional desenvolvido em PostgreSQL para representar a estrutura e o fluxo de operações de um marketplace.

O sistema foi projetado para gerenciar clientes, vendedores, produtos, compras, cartões e entregas, utilizando recursos do PostgreSQL para garantir integridade dos dados, automação de operações, controle de acesso e execução de regras de negócio diretamente no banco.

---

## 🎯 Objetivo

Desenvolver um banco de dados capaz de representar o funcionamento de uma plataforma de marketplace, contemplando desde o cadastro de clientes e vendedores até o processamento de compras e acompanhamento das entregas.

O projeto também explora recursos avançados do PostgreSQL, como:

- Relacionamentos entre entidades
- Chaves primárias e estrangeiras
- Constraints
- Functions e Triggers
- Stored Procedures
- Controle de usuários e roles
- Controle de permissões
- Tabelas temporárias
- Consultas SQL
- Grande volume de dados para simulação

---

## 🏗️ Estrutura do Banco

O banco é composto pelas seguintes tabelas principais:

| Tabela | Responsabilidade |
|---|---|
| `Clientes` | Armazena informações dos clientes |
| `Cartoes` | Gerencia os cartões associados aos clientes |
| `Vendedores` | Armazena informações dos vendedores e empresas |
| `Produtos` | Gerencia produtos, preços e estoque |
| `Compras` | Registra as compras realizadas pelos clientes |
| `Entregas` | Controla informações e status das entregas |
| `Teste` | Tabela utilizada para testes do projeto |

---

## 🔗 Relacionamentos

O banco utiliza chaves estrangeiras para estabelecer relacionamentos entre as entidades.

Principais relacionamentos:

- Clientes → Cartões
- Clientes → Compras
- Clientes → Entregas
- Vendedores → Produtos
- Vendedores → Compras
- Vendedores → Entregas
- Produtos → Compras
- Produtos → Entregas

Essa estrutura permite representar o fluxo de uma compra desde o cliente e produto até o vendedor e a entrega.

---

## ⚙️ Recursos do PostgreSQL

### Triggers

O projeto utiliza triggers para automatizar operações importantes.

#### Atualização de estoque

Após o registro de uma compra, o estoque do produto é atualizado automaticamente de acordo com a quantidade adquirida.

Também existe uma validação para impedir compras quando a quantidade solicitada é superior ao estoque disponível.

#### Exclusão de cliente

Existe uma trigger responsável por remover registros relacionados ao cliente antes da sua exclusão, envolvendo:

- Cartões
- Compras
- Entregas

---

## 🧠 Stored Procedures

O projeto implementa procedures utilizando PL/pgSQL.

### `sp_cadastrar_cliente`

Responsável por realizar o cadastro de um novo cliente recebendo seus principais dados como parâmetros.

### `sp_realizar_compra`

Responsável por processar uma compra, realizando:

1. Consulta do produto;
2. Verificação do estoque disponível;
3. Identificação do vendedor;
4. Registro da compra;
5. Cálculo do valor total;
6. Atualização do estoque por meio da trigger correspondente.

---

## 📦 Controle de Estoque

O controle de estoque é realizado diretamente no banco de dados.

Durante uma compra, o sistema verifica a quantidade disponível antes de permitir a operação.

Após a inserção da compra, uma trigger atualiza automaticamente o estoque do produto.

Esse mecanismo permite centralizar uma importante regra de negócio no banco de dados.

---

## 🚚 Controle de Entregas

A tabela `Entregas` armazena informações relacionadas ao processo de entrega, incluindo:

- Cliente
- Produto
- Empresa responsável
- Frete
- Tempo estimado
- Status da entrega

O projeto também utiliza uma tabela temporária chamada `entregas_em_transito` para consultar entregas que estão atualmente em trânsito.

---

## 🔐 Usuários, Roles e Permissões

O banco também explora recursos de controle de acesso do PostgreSQL.

Foram criadas diferentes roles para representar níveis de acesso, incluindo:

- `adm_role`
- `funcionario_role`
- `atendimento_role`

Também são criados usuários associados a essas funções.

O projeto utiliza comandos `GRANT` para definir permissões de acesso às estruturas do banco.

---

## 📊 Dados de Simulação

O projeto contém uma grande quantidade de dados simulados para representar um ambiente de marketplace com volume significativo de registros.

Os dados abrangem:

- Clientes
- Vendedores
- Produtos
- Compras
- Entregas

Essa abordagem permite testar consultas, relacionamentos, regras de negócio e operações do banco em um cenário mais próximo de uma aplicação real.

---

## 🛠️ Tecnologias

- PostgreSQL
- SQL
- PL/pgSQL

### Principais conceitos utilizados

- Modelagem de banco de dados
- Banco de dados relacional
- Normalização
- Primary Keys
- Foreign Keys
- Constraints
- Triggers
- Functions
- Stored Procedures
- Roles e permissões
- Tabelas temporárias
- Manipulação e consulta de dados

---

## 📁 Estrutura do Repositório

```text
Marketplace_Database/
│
├── Projeto_BD.sql
│   └── Estrutura, regras, usuários,
│       procedures, triggers e dados
│
└── README.md
    └── Documentação do projeto
