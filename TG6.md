
<img width="1000" height="1500" alt="WhatsApp Image 2026-05-26 at 21 05 21" src="https://github.com/user-attachments/assets/6f048ef3-020c-47e2-ab6e-76751194736c" />




# Arquitetura Lógica: Diagrama de Pacotes

## Descrição

Este documento apresenta o Diagrama de Pacotes do sistema de *Controle de Gastos Pessoais*, representando a arquitetura lógica em camadas da aplicação. O objetivo é organizar os componentes do sistema em pacotes coesos, evidenciando as dependências entre eles e garantindo uma estrutura modular, de fácil manutenção e evolução.

---

## Arquitetura em Camadas

O sistema foi estruturado em quatro camadas, cada uma com responsabilidades bem definidas:

### Apresentação
Responsável pela interação direta com o usuário. Contém as interfaces gráficas do sistema:
- *UIAutenticar* – tela de login e autenticação do usuário
- *UIRegistrarDespesa* – tela para registro de despesas
- *UIRelatorio* – tela de visualização de relatórios financeiros

### Aplicação
Responsável por receber as requisições da camada de Apresentação e coordenar o fluxo de cada caso de uso, aplicando o padrão GRASP Controller:
- *ControladorAutenticacao* – coordena o fluxo de autenticação, dependendo do pacote Usuario
- *ControladorDespesa* – coordena o registro de despesas, dependendo dos pacotes Despesa e Categoria
- *ControladorRelatorio* – coordena a geração de relatórios, dependendo dos pacotes Relatorio, Despesa e Usuario

### Negócio
Contém as entidades e regras de negócio do sistema, aplicando os padrões GRASP Information Expert e High Cohesion:
- *Usuario* – representa o usuário autenticado no sistema
- *Despesa* – representa uma despesa registrada, com valor, data, categoria e descrição
- *Categoria* – representa a classificação de uma despesa
- *Relatorio* – representa o relatório financeiro consolidado com receitas, despesas e saldo

### Persistência
Responsável pelo acesso e armazenamento dos dados, isolando a lógica de banco de dados das demais camadas:
- *DAOUsuario* – acesso aos dados do usuário
- *DAODespesa* – acesso aos dados das despesas
- *DAOCategoria* – acesso aos dados das categorias
- *DAORelatorio* – acesso aos dados dos relatórios

---

## Dependências entre Camadas

As dependências seguem estritamente a direção de cima para baixo, garantindo o princípio de *baixo acoplamento (Low Coupling)*:

- *Apresentação* depende de *Aplicação*
- *Aplicação* depende de *Negócio*
- *Negócio* depende de *Persistência*

Nenhuma camada inferior conhece ou depende de uma camada superior, o que facilita a manutenção, substituição de componentes e evolução do sistema.

---

## Padrões GRASP Aplicados

A organização dos pacotes reflete diretamente os padrões GRASP descritos no TG4:

| Padrão | Onde foi aplicado |
|---|---|
| Controller | Camada de Aplicação – cada controlador coordena um caso de uso |
| Information Expert | Camada de Negócio – cada entidade gerencia seus próprios dados |
| Low Coupling | Dependências apenas entre camadas adjacentes |
| High Cohesion | Cada pacote possui uma única responsabilidade bem definida |
| Creator | ControladorDespesa delega a criação da despesa à camada de Negócio |