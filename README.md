<div align="center">

# 🍷 AdegaFlow

### Gestão inteligente, do estoque ao caixa.

Sistema integrado de gestão comercial para adegas e distribuidoras de bebidas, desenvolvido para simplificar operações, automatizar processos e centralizar informações em uma única plataforma.

![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma_8-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)

![Status](https://img.shields.io/badge/Status-Em%20desenvolvimento-yellow?style=flat-square)

</div>

---

## 📖 Sobre o projeto

O **AdegaFlow** é uma aplicação web voltada para o gerenciamento de adegas e estabelecimentos do setor de bebidas.

O projeto surgiu da necessidade de centralizar atividades comerciais e operacionais, substituindo controles manuais por uma solução digital que integra produtos, estoque, vendas e movimentações financeiras.

A proposta é oferecer uma experiência intuitiva, reduzindo erros operacionais e facilitando o acompanhamento das atividades do estabelecimento.

## 🎯 Objetivos

- Centralizar a gestão comercial em uma única plataforma.
- Automatizar o controle de estoque.
- Simplificar o processo de vendas.
- Garantir maior controle sobre as movimentações financeiras.
- Facilitar a conferência e o fechamento de caixa.
- Disponibilizar informações para a tomada de decisões.
- Reduzir inconsistências nos processos operacionais.

## 🚀 Funcionalidades

### 📦 Gerenciamento de produtos

- Cadastro, edição e exclusão de produtos.
- Organização por categorias.
- Identificação por código de barras.
- Controle de preços de custo e venda.
- Definição de estoque mínimo.
- Ativação e desativação de produtos.
- Pesquisa e filtragem.

### 📊 Controle de estoque

- Registro de entradas e saídas.
- Registro de perdas.
- Ajustes de estoque.
- Histórico de movimentações.
- Validação de disponibilidade.
- Baixa automática após a realização de vendas.
- Reposição automática após o cancelamento de vendas.

### 🛒 Gerenciamento de vendas

- Carrinho de compras interativo.
- Pesquisa de produtos com autocomplete.
- Catálogo de produtos.
- Aplicação de descontos.
- Cálculo automático dos valores.
- Histórico de vendas.
- Detalhamento das transações.
- Cancelamento de vendas.

### 💳 Formas de pagamento

O sistema permite registrar vendas utilizando:

| Forma de pagamento | Disponibilidade |
|---|---|
| Dinheiro | ✅ |
| PIX | ✅ |
| Cartão de débito | ✅ |
| Cartão de crédito | ✅ |
| Outros | ✅ |

### 💰 Gestão de caixa

- Abertura de caixa.
- Definição de saldo inicial.
- Registro de entradas e saídas financeiras.
- Registro de sangrias.
- Cálculo do saldo esperado.
- Separação entre dinheiro físico e pagamentos eletrônicos.
- Validação de saldo disponível.
- Fechamento de caixa.
- Conferência entre saldo esperado e valor contado.
- Identificação de diferenças financeiras.
- Histórico de fechamentos.
- Integração entre vendas e caixa em fase de validação.

## 🛠️ Tecnologias utilizadas

| Tecnologia | Finalidade |
|---|---|
| Next.js | Framework full-stack |
| React | Construção da interface |
| TypeScript | Desenvolvimento com tipagem estática |
| Tailwind CSS | Estilização e responsividade |
| Prisma ORM 8 | Comunicação e gerenciamento do banco de dados |
| PostgreSQL | Banco de dados relacional |
| Node.js | Ambiente de execução |
| Git | Controle de versão |
| GitHub | Hospedagem do código-fonte |

## 🏗️ Arquitetura

O projeto utiliza uma arquitetura full-stack baseada no Next.js App Router, integrando interface, regras de negócio e persistência de dados.

```mermaid
flowchart TD
    A[Usuário] --> B[Interface Web]
    B --> C[Next.js App Router]
    C --> D[Server Actions]
    D --> E[Regras de Negócio]
    E --> F[Prisma ORM 8]
    F --> G[(PostgreSQL)]
```

### Estrutura simplificada do projeto

```text
adega-flow/
├── app/
│   ├── produtos/
│   ├── estoque/
│   ├── vendas/
│   │   └── nova/
│   ├── caixa/
│   │   └── historico/
│   ├── layout.tsx
│   └── page.tsx
├── src/
│   ├── lib/
│   │   └── db.ts
│   └── prisma/
│       ├── contract.prisma
│       ├── contract.json
│       ├── contract.d.ts
│       └── db.ts
├── public/
├── .env
├── .gitignore
├── package.json
└── README.md
```

## 🗄️ Modelagem do banco de dados

O banco de dados foi estruturado de forma relacional, buscando garantir a organização e a integridade das informações.

```mermaid
erDiagram
    Categoria ||--o{ Produto : classifica
    Fornecedor o|--o{ Produto : fornece
    Produto ||--o{ MovimentacaoEstoque : possui
    Produto ||--o{ ItemVenda : compoe
    Venda ||--o{ ItemVenda : contem
    Venda ||--o{ Pagamento : recebe
    Caixa o|--o{ Venda : registra
    Caixa ||--o{ MovimentacaoCaixa : possui
```

## 🔄 Fluxo operacional

```mermaid
flowchart TD
    A[Abertura do caixa] --> B[Registro de vendas]
    B --> C[Validação de estoque]
    C --> D[Registro do pagamento]
    D --> E[Atualização do estoque]
    E --> F[Movimentações financeiras]
    F --> G[Conferência do saldo]
    G --> H[Fechamento do caixa]
    H --> I[Histórico de fechamentos]
```

## ⚙️ Executando o projeto localmente

### Pré-requisitos

- Node.js compatível com as dependências do projeto.
- npm.
- PostgreSQL.
- Git.

### 1. Clone o repositório

```bash
git clone https://github.com/SEU-USUARIO/adega-flow.git
cd adega-flow
```

### 2. Instale as dependências

```bash
npm install
```

### 3. Configure as variáveis de ambiente

Crie um arquivo `.env` na raiz do projeto.

```env
DATABASE_URL="postgresql://usuario:senha@localhost:5432/adega"
```

Substitua as informações pelas credenciais do seu banco de dados.

### 4. Gere os contratos do Prisma

```bash
npx prisma contract emit
```

### 5. Confira as alterações previstas no banco

```bash
npx prisma db init --dry-run
```

Após revisar as operações planejadas, inicialize o banco:

```bash
npx prisma db init
```

### 6. Execute a aplicação

```bash
npm run dev
```

Acesse:

http://localhost:3000

## 🧠 Regras de negócio

O AdegaFlow utiliza regras de negócio para reduzir inconsistências nas operações.

- Produtos não podem ser vendidos em quantidade superior ao estoque disponível.
- Produtos inativos não devem estar disponíveis para novas vendas.
- Descontos não podem ultrapassar o valor total da compra.
- Apenas um caixa deve permanecer aberto por vez.
- Saídas e sangrias não podem ultrapassar o saldo disponível.
- Pagamentos eletrônicos não compõem o saldo físico do caixa.
- Vendas canceladas não compõem o cálculo das vendas finalizadas.
- Valores monetários são armazenados em centavos para evitar problemas de precisão.

## 🗺️ Roadmap

### Funcionalidades principais

- [x] Estruturação do projeto
- [x] Modelagem do banco de dados
- [x] Gerenciamento de categorias
- [x] Gerenciamento de produtos
- [x] Controle de estoque
- [x] Histórico de movimentações
- [x] Registro de vendas
- [x] Carrinho de compras
- [x] Cancelamento de vendas
- [x] Abertura de caixa
- [x] Movimentações financeiras
- [x] Fechamento de caixa
- [x] Histórico de fechamentos
- [ ] Validação completa da integração entre vendas e caixa

### Melhorias futuras

- [ ] Transações atômicas no banco de dados
- [ ] Dashboard gerencial
- [ ] Relatórios financeiros
- [ ] Relatórios de vendas por período
- [ ] Indicadores de faturamento e lucratividade
- [ ] Ranking de produtos mais vendidos
- [ ] Alertas de estoque baixo
- [ ] Exportação de relatórios
- [ ] Autenticação de usuários
- [ ] Controle de acesso por permissões
- [ ] Testes automatizados
- [ ] Backup e recuperação de dados
- [ ] Deploy em ambiente de produção

## 🔒 Segurança e integridade

O projeto busca aplicar boas práticas de desenvolvimento, incluindo:

- Validação de dados no servidor.
- Tipagem estática com TypeScript.
- Integridade referencial no banco de dados.
- Separação entre interface e regras de negócio.
- Gerenciamento de credenciais por variáveis de ambiente.

Recursos adicionais de segurança, autenticação e controle de acesso fazem parte das próximas etapas de desenvolvimento.

## 📌 Status do projeto

🚧 **Em desenvolvimento ativo.**

O AdegaFlow está sendo desenvolvido de forma incremental, com foco na implementação, validação e evolução contínua de suas funcionalidades.

## 🤝 Contribuições

Sugestões, melhorias e relatos de problemas são bem-vindos.

Para contribuir, abra uma Issue ou envie uma Pull Request descrevendo as alterações propostas.

## 👨‍💻 Desenvolvimento

Projeto desenvolvido com foco na aplicação prática de conceitos de Engenharia de Software, desenvolvimento full-stack, modelagem de banco de dados e gestão de processos comerciais.

---

<div align="center">

**🍷 AdegaFlow**

Mais controle. Menos complexidade. Melhor gestão.

⭐ Se você gostou do projeto, considere deixar uma estrela no repositório!

</div>
