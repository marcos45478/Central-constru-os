# Central Construção

## 1. Visão geral

O Central Construção é um sistema empresarial para apoiar a gestão de uma loja de materiais de construção. O projeto também tem finalidade de aprimoramento técnico: serve como base prática para desenvolver conhecimentos de desenvolvimento web, organização de código, banco de dados, autenticação, regras de negócio, testes e construção de interfaces responsivas.

O sistema deverá centralizar o controle de produtos, estoque, vendas, financeiro, fornecedores, usuários e relatórios em uma única aplicação.

## 2. Objetivos

- Praticar a construção de uma aplicação web completa.
- Organizar o projeto em camadas de interface, controladores, modelos e testes.
- Automatizar a atualização do estoque após cada venda.
- Facilitar o acompanhamento do faturamento, custos e lucro.
- Criar uma interface profissional, limpa e responsiva.
- Aplicar controle de acesso por usuário e permissão.

## 3. Estado atual do projeto

Estrutura observada atualmente:

```text
central construção/
├── controllers/
├── models/
├── static/
│   ├── cadastro.css
│   ├── login.css
│   └── img/
├── templates/
│   ├── cadastro.html
│   ├── dashboard.html
│   └── login.html
├── test/
└── documentação.md
```

As telas de login e cadastro já possuem estrutura HTML e arquivos CSS. A tela de dashboard possui uma estrutura inicial. As pastas `controllers`, `models` e `test` estão preparadas para receber a implementação da aplicação, dos dados e dos testes.

Os módulos de estoque, vendas, financeiro, relatórios, fornecedores e permissões fazem parte do escopo funcional planejado e ainda devem ser implementados ou conectados às telas correspondentes.

## 4. Organização técnica

### 4.1 Templates

A pasta `templates/` contém as páginas HTML renderizadas pela aplicação:

- `login.html`: autenticação do usuário por CPF e senha.
- `cadastro.html`: criação de novos usuários.
- `dashboard.html`: visão resumida dos indicadores do sistema.

As novas telas devem seguir o mesmo padrão visual e reutilizar o menu lateral, cabeçalho, botões, tabelas e cards de indicadores.

### 4.2 Arquivos estáticos

A pasta `static/` deve conter CSS, imagens, ícones e, quando necessário, arquivos JavaScript. Os templates devem referenciar os arquivos estáticos pelo caminho servido pela aplicação, por exemplo:

```html
<link rel="stylesheet" href="/static/login.css">
```

### 4.3 Controladores

A pasta `controllers/` deverá concentrar as rotas e o processamento das requisições. Recomenda-se separar os controladores por responsabilidade:

- autenticação e sessão;
- dashboard;
- produtos e estoque;
- vendas;
- financeiro;
- fornecedores;
- usuários e permissões;
- relatórios.

### 4.4 Modelos

A pasta `models/` deverá representar as entidades persistidas no banco de dados. Os modelos devem conter validações básicas e relacionamentos entre os dados, sem misturar regras de apresentação HTML.

### 4.5 Testes

A pasta `test/` deverá conter testes unitários e de integração. Os testes prioritários são autenticação, cadastro de produtos, cálculo de venda, baixa automática do estoque e controle de permissões.

## 5. Telas principais

### Login

Campos:

- CPF;
- senha;
- botão de entrada.

Comportamento esperado:

1. Validar os campos obrigatórios.
2. Conferir as credenciais de forma segura.
3. Criar uma sessão para o usuário autenticado.
4. Redirecionar para o dashboard.
5. Exibir uma mensagem sem revelar qual dado da credencial está incorreto quando o login falhar.

### Dashboard

O dashboard deve apresentar, de forma rápida, os seguintes indicadores:

- faturamento do dia;
- faturamento do mês;
- lucro bruto do mês;
- valor total do estoque;
- quantidade de produtos cadastrados;
- alertas de estoque baixo;
- produtos mais vendidos;
- gráfico de vendas por período.

### Estoque

A tabela de estoque deve conter:

- código do produto;
- nome;
- categoria;
- quantidade atual;
- estoque mínimo;
- preço de custo;
- preço de venda;
- status do estoque;
- ações para editar e visualizar.

O status deve indicar, no mínimo, estoque normal, estoque baixo e produto sem estoque. A listagem deve permitir pesquisa, ordenação e paginação quando houver muitos produtos.

### Cadastro de produtos

O formulário deve permitir cadastrar e editar código, nome, categoria, descrição, quantidade inicial, estoque mínimo, preço de custo e preço de venda. Os preços devem ser armazenados como valores numéricos apropriados para moeda, evitando cálculos com texto formatado.

### Vendas

Fluxo esperado:

1. Pesquisar um produto.
2. Adicionar o produto à venda.
3. Informar a quantidade.
4. Calcular preço, subtotal, desconto e total.
5. Selecionar a forma de pagamento.
6. Finalizar e registrar a venda.

Ao registrar uma venda, o estoque deve ser reduzido automaticamente dentro da mesma operação. A venda não pode ser concluída se a quantidade solicitada for maior que o estoque disponível.

### Histórico de vendas

Deve permitir consultar vendas anteriores por período, cliente, usuário, forma de pagamento ou identificador. Cada registro deve apresentar produtos, quantidades, valores, desconto, total e data da venda.

### Financeiro

O módulo financeiro deve acompanhar:

- faturamento;
- custos;
- lucro bruto;
- contas a pagar;
- contas a receber;
- gráfico de faturamento.

O lucro bruto pode ser calculado inicialmente como:

```text
lucro bruto = faturamento - custo dos produtos vendidos
```

### Relatórios

Relatórios planejados:

- vendas por período;
- produtos mais vendidos;
- produtos com estoque baixo;
- faturamento e lucro;
- contas a pagar e a receber.

Os relatórios devem aceitar filtros e, futuramente, permitir exportação em formatos como CSV ou PDF.

### Fornecedores

O cadastro deve armazenar nome, documento, telefone, e-mail, endereço e observações. O módulo pode ser relacionado aos produtos e às entradas de estoque.

### Usuários e permissões

O administrador deve poder cadastrar usuários, ativar ou bloquear contas e definir permissões. Exemplos de perfis:

- administrador: acesso total;
- gerente: acesso a vendas, estoque, financeiro e relatórios;
- vendedor: acesso a vendas e consulta de produtos;
- consulta: acesso somente à visualização autorizada.

## 6. Entidades principais

Uma modelagem inicial pode conter:

- `Usuario`: id, nome, e-mail, CPF, senha_hash, perfil, ativo, criado_em;
- `Produto`: id, código, nome, categoria, quantidade, estoque_minimo, preço_custo, preço_venda;
- `Venda`: id, usuário_id, subtotal, desconto, total, forma_pagamento, criado_em;
- `ItemVenda`: id, venda_id, produto_id, quantidade, preço_unitário, subtotal;
- `Fornecedor`: id, nome, documento, telefone, e-mail, endereço;
- `ContaFinanceira`: id, tipo, descrição, valor, vencimento, status.

Uma venda possui vários itens, e cada item referencia um produto. O histórico de vendas deve preservar o preço praticado no momento da venda, mesmo que o preço atual do produto seja alterado depois.

## 7. Fluxo de navegação

```text
Login
	└── Dashboard
			├── Estoque
			│   ├── Visualizar produto
			│   ├── Cadastrar produto
			│   └── Editar produto
			├── Vendas
			│   └── Histórico de vendas
			├── Financeiro
			├── Relatórios
			├── Fornecedores
			└── Usuários e permissões
```

Todas as telas internas devem possuir menu lateral, indicação da página atual, acesso ao dashboard e opção de sair. Usuários sem permissão não devem visualizar nem acessar diretamente rotas restritas.

## 8. Regras de negócio

- CPF e e-mail de usuário devem ser únicos.
- Senhas nunca devem ser armazenadas em texto puro; usar hash seguro.
- Produto deve possuir preço de venda e quantidade válidos.
- Não permitir estoque negativo.
- Não permitir venda sem itens.
- O total deve ser recalculado no servidor, mesmo que também seja calculado no navegador.
- A baixa de estoque e o registro da venda devem ocorrer de forma consistente.
- Produtos abaixo do estoque mínimo devem aparecer nos alertas do dashboard.
- Usuários bloqueados não podem iniciar novas sessões.
- Operações importantes devem registrar data, usuário e resultado.

## 9. Interface e experiência visual

O sistema deve seguir um padrão de interface profissional para uso empresarial:

- menu lateral persistente em telas grandes;
- menu recolhível em telas pequenas;
- cards para indicadores resumidos;
- tabelas com cabeçalhos claros e ações objetivas;
- formulários com labels acima dos campos;
- cores de status para estoque e situação financeira;
- tipografia legível e hierarquia visual consistente;
- espaçamento e dimensões que não quebrem em dispositivos móveis;
- componentes reutilizáveis entre as telas.

O layout deve ser responsivo e testado em desktop, tablet e celular. A interface deve priorizar leitura rápida e operação frequente, sem excesso de elementos decorativos.

## 10. Segurança e qualidade

- Usar sessões seguras e encerrar a sessão no logout.
- Validar e sanitizar dados recebidos do navegador.
- Proteger formulários contra CSRF quando o framework oferecer esse recurso.
- Usar consultas parametrizadas ou ORM para evitar injeção de SQL.
- Restringir rotas conforme o perfil do usuário.
- Não exibir senhas, hashes ou dados sensíveis em mensagens de erro.
- Criar testes para regras financeiras e movimentação de estoque.
- Manter configurações e credenciais fora do código-fonte.

## 11. Plano de evolução

1. Definir o framework web, banco de dados e configuração de ambiente.
2. Implementar autenticação, sessões e permissões.
3. Criar os modelos de usuários, produtos e vendas.
4. Construir o layout compartilhado com menu lateral.
5. Implementar estoque e cadastro de produtos.
6. Implementar vendas com baixa automática do estoque.
7. Implementar histórico, financeiro e dashboard.
8. Adicionar fornecedores e relatórios.
9. Criar testes automatizados e dados de demonstração.
10. Validar responsividade, segurança e experiência de uso.

## 12. Critérios de conclusão

O projeto poderá ser considerado funcional quando um usuário autorizado conseguir fazer login, cadastrar produtos, consultar o estoque, realizar uma venda, verificar a baixa automática, consultar o histórico e visualizar os principais indicadores no dashboard. Também devem existir testes para os fluxos críticos e controle de acesso aplicado às rotas protegidas.
