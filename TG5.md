
<img width="1192" height="762" alt="image" src="https://github.com/user-attachments/assets/2f60135a-2704-4166-bd2b-2d19cec42db5" />

# --- Descrição dos Componentes ---

## InterfaceUsuario

O componente **InterfaceUsuario** é responsável pela interação entre o usuário e o sistema. Seu papel é permitir o acesso às funcionalidades disponíveis, como autenticação, gerenciamento financeiro, consulta de relatórios e acompanhamento de limites de gastos.

---

## Autenticador

O componente **Autenticador** é responsável por validar as credenciais dos usuários e controlar o acesso seguro ao sistema. Seu papel é garantir que apenas usuários autenticados possam acessar as funcionalidades financeiras da aplicação.

---

## GerenciadorFinanceiro

O componente **GerenciadorFinanceiro** é o núcleo principal do sistema. Seu papel é realizar o gerenciamento das receitas, despesas, saldo financeiro e cálculos automáticos relacionados às movimentações financeiras dos usuários.

---

## GerenciadorCategorias

O componente **GerenciadorCategorias** é responsável pelo gerenciamento das categorias financeiras utilizadas no sistema. Seu papel é permitir a organização e classificação das transações em categorias pré-definidas ou personalizadas.

---

## GerenciadorRelatorios

O componente **GerenciadorRelatorios** é responsável pela geração de relatórios e resumos financeiros. Seu papel é consolidar informações de receitas, despesas e saldo para apresentar análises financeiras ao usuário.

---

## GerenciadorLimites

O componente **GerenciadorLimites** é responsável pelo controle de limites de gastos definidos pelo usuário. Seu papel é monitorar despesas e auxiliar no acompanhamento financeiro com base nos limites estabelecidos.

---

## SGBD

O componente **SGBD** é responsável pelo armazenamento persistente das informações do sistema. Seu papel é armazenar, recuperar e gerenciar dados relacionados a usuários, transações, categorias, limites e relatórios financeiros.

---

# --- Conexões entre Componentes ---

### InterfaceUsuario e Autenticador

O componente **InterfaceUsuario** atua como requerente, pois necessita dos serviços de autenticação para permitir o acesso ao sistema. O componente **Autenticador** atua como provedor, fornecendo os mecanismos de validação de credenciais e controle de acesso dos usuários.

---

### InterfaceUsuario e GerenciadorFinanceiro

O componente **InterfaceUsuario** atua como requerente ao solicitar operações relacionadas ao gerenciamento financeiro, como cadastro de receitas e despesas. O componente **GerenciadorFinanceiro** atua como provedor, disponibilizando os serviços responsáveis pelo processamento e controle das informações financeiras.

---

### InterfaceUsuario e GeradorRelatorios

O componente **InterfaceUsuario** atua como requerente ao solicitar a visualização de relatórios. O componente **GeradorRelatorios** atua como provedor, oferecendo os serviços responsáveis pela geração e organização das informações financeiras consolidadas.

---

### InterfaceUsuario e GerenciadorLimites

O componente **InterfaceUsuario** atua como requerente ao permitir que o usuário configure e acompanhe limites de gastos. O componente **GerenciadorLimites** atua como provedor, fornecendo os serviços responsáveis pelo controle e monitoramento dos limites financeiros definidos.

---

### GerenciadorFinanceiro e GerenciadorCategorias

O componente **GerenciadorFinanceiro** atua como requerente, pois depende das categorias para organizar e classificar receitas e despesas registradas no sistema. O componente **GerenciadorCategorias** atua como provedor, fornecendo os serviços de gerenciamento e disponibilização das categorias financeiras.

---

### GerenciadorFinanceiro e GeradorRelatorios

O componente **GeradorRelatorios** atua como requerente, pois necessita acessar os dados financeiros processados pelo sistema para gerar relatórios e resumos mensais. O componente **GerenciadorFinanceiro** atua como provedor, disponibilizando as informações financeiras necessárias para a geração dos relatórios.

---

### GerenciadorFinanceiro e GerenciadorLimites

O componente **GerenciadorLimites** atua como requerente, pois depende das informações financeiras registradas para validar e monitorar os limites de gastos definidos pelo usuário. O componente **GerenciadorFinanceiro** atua como provedor, fornecendo os dados de receitas e despesas utilizados no controle dos limites.

---

### GerenciadorFinanceiro e SGBD

O componente **GerenciadorFinanceiro** atua como requerente ao necessitar armazenar e recuperar informações financeiras do sistema. O componente **SGBD** atua como provedor, disponibilizando os serviços de persistência e gerenciamento de dados.

---

### GeradorRelatorios e SGBD

O componente **GeradorRelatorios** atua como requerente ao consultar informações históricas e financeiras armazenadas no sistema para compor relatórios. O componente **SGBD** atua como provedor, oferecendo acesso aos dados persistidos necessários para a geração das análises financeiras.

---

### GerenciadorLimites e SGBD

O componente **GerenciadorLimites** atua como requerente ao armazenar e recuperar informações relacionadas aos limites de gastos definidos pelo usuário. O componente **SGBD** atua como provedor, disponibilizando os serviços de persistência dessas informações.

---

### GerenciadorCategorias e SGBD

O componente **GerenciadorCategorias** atua como requerente ao necessitar armazenar e consultar categorias financeiras cadastradas no sistema. O componente **SGBD** atua como provedor, oferecendo os serviços de armazenamento e recuperação dessas informações.

---

### Autenticador e SGBD

O componente **Autenticador** atua como requerente ao consultar os dados de usuários cadastrados para validar credenciais de acesso. O componente **SGBD** atua como provedor, disponibilizando o armazenamento e recuperação das informações de autenticação.

---

### Autenticador e GerenciadorFinanceiro

O componente **GerenciadorFinanceiro** atua como requerente, pois depende da validação de identidade realizada pelo sistema de autenticação para permitir acesso seguro às funcionalidades financeiras. O componente **Autenticador** atua como provedor, fornecendo os serviços de autenticação e autorização dos usuários.