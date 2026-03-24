**# Especificação de Requisitos – Sistema de Controle de Gastos Pessoais**

**## Histórico de Revisões**

<img width="717" height="233" alt="Captura de tela 2026-03-24 083859" src="https://github.com/user-attachments/assets/e57d979b-494b-4f96-8c5d-6cb0f8b0cc9e" />

**## 1. Introdução**

Este documento apresenta a especificação de requisitos do Sistema de Controle de Gastos Pessoais. O objetivo do sistema é permitir que usuários registrem, organizem e acompanhem suas receitas e despesas, auxiliando no planejamento financeiro mensal.

**## 2. Requisitos Funcionais**

Os requisitos funcionais descrevem os serviços e funcionalidades que o sistema deve fornecer aos usuários. Estes requisitos são derivados dos casos de uso do sistema.

RF01 – O sistema deve permitir que o usuário se autentique utilizando credenciais válidas.

RF02 – O sistema deve permitir registrar despesas informando valor, data, categoria e descrição.

RF03 – O sistema deve validar os dados informados antes de salvar a despesa.

RF04 – O sistema deve permitir registrar receitas financeiras.

RF05 – O sistema deve permitir categorizar gastos em categorias pré-definidas ou personalizadas.

RF06 – O sistema deve permitir consultar relatórios financeiros contendo receitas, despesas e saldo.

RF07 – O sistema deve permitir definir limites de gastos mensais ou por categoria.

RF08 – O sistema deve permitir visualizar um resumo financeiro mensal.

RF09 – O sistema deve atualizar automaticamente os cálculos financeiros após cada registro.

**## 3. Requisitos Não Funcionais**

**3.1 Segurança**
- O acesso ao sistema deve exigir autenticação do usuário.
- Apenas usuários autenticados podem acessar dados financeiros.
- A sessão deve expirar após período de inatividade.

**3.2 Usabilidade**
- A interface deve ser simples e intuitiva.
- Informações financeiras devem ser exibidas de forma clara e organizada.
- Mensagens de erro devem orientar o usuário para correção.

**3.3 Confiabilidade**
- O sistema não deve salvar dados parcialmente em caso de falha.
- O usuário deve ser informado quando ocorrer erro de conexão.

**3.4 Desempenho**
- O registro de receitas e despesas deve ocorrer em até 2 segundos.
- Relatórios devem ser carregados rapidamente sem prejudicar a experiência do usuário.

**## 4. Regras de Negócio**

RN01 – O usuário deve estar autenticado para registrar receitas ou despesas.

RN02 – O valor da despesa deve ser maior que zero.

RN03 – Toda despesa deve possuir uma categoria válida.

RN04 – O resumo financeiro deve ser atualizado automaticamente após alterações.

RN05 – Dados não devem ser armazenados em caso de falha do sistema.



