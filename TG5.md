<img width="990" height="713" alt="image" src="https://github.com/user-attachments/assets/4fa673a5-35bd-4fc1-bde8-616aaa17e177" />

## Conexões entre Componentes

### InterfaceUsuario ↔ Autenticador

O componente **InterfaceUsuario** atua como requerente, pois necessita dos serviços de autenticação para permitir o acesso ao sistema. O componente **Autenticador** atua como provedor, fornecendo os mecanismos de validação de credenciais e controle de acesso dos usuários.

---

### InterfaceUsuario ↔ GerenciadorFinanceiro

O componente **InterfaceUsuario** atua como requerente ao solicitar operações relacionadas ao gerenciamento financeiro, como cadastro de receitas, despesas e consulta de saldo. O componente **GerenciadorFinanceiro** atua como provedor, disponibilizando os serviços responsáveis pelo processamento e controle das informações financeiras.

---

### InterfaceUsuario ↔ GeradorRelatorios

O componente **InterfaceUsuario** atua como requerente ao solicitar a visualização de relatórios e resumos financeiros. O componente **GeradorRelatorios** atua como provedor, oferecendo os serviços responsáveis pela geração e organização das informações financeiras consolidadas.

---

### InterfaceUsuario ↔ GerenciadorLimites

O componente **InterfaceUsuario** atua como requerente ao permitir que o usuário configure e acompanhe limites de gastos. O componente **GerenciadorLimites** atua como provedor, fornecendo os serviços responsáveis pelo controle e monitoramento dos limites financeiros definidos.

---

### GerenciadorFinanceiro ↔ Categorias

O componente **GerenciadorFinanceiro** atua como requerente, pois depende das categorias para organizar e classificar receitas e despesas registradas no sistema. O componente **Categorias** atua como provedor, fornecendo os serviços de gerenciamento e disponibilização das categorias financeiras.

---

### GerenciadorFinanceiro ↔ GeradorRelatorios

O componente **GeradorRelatorios** atua como requerente, pois necessita acessar os dados financeiros processados pelo sistema para gerar relatórios e resumos mensais. O componente **GerenciadorFinanceiro** atua como provedor, disponibilizando as informações financeiras necessárias para a geração dos relatórios.

---

### GerenciadorFinanceiro ↔ GerenciadorLimites

O componente **GerenciadorLimites** atua como requerente, pois depende das informações financeiras registradas para validar e monitorar os limites de gastos definidos pelo usuário. O componente **GerenciadorFinanceiro** atua como provedor, fornecendo os dados de receitas e despesas utilizados no controle dos limites.

---

### GerenciadorFinanceiro ↔ SGBD

O componente **GerenciadorFinanceiro** atua como requerente ao necessitar armazenar e recuperar informações financeiras do sistema. O componente **SGBD** atua como provedor, disponibilizando os serviços de persistência e gerenciamento de dados.

---

### GeradorRelatorios ↔ SGBD

O componente **GeradorRelatorios** atua como requerente ao consultar informações históricas e financeiras armazenadas no sistema para compor relatórios. O componente **SGBD** atua como provedor, oferecendo acesso aos dados persistidos necessários para a geração das análises financeiras.

---

### GerenciadorLimites ↔ SGBD

O componente **GerenciadorLimites** atua como requerente ao armazenar e recuperar informações relacionadas aos limites de gastos definidos pelo usuário. O componente **SGBD** atua como provedor, disponibilizando os serviços de persistência dessas informações.

---

### Categorias ↔ SGBD

O componente **Categorias** atua como requerente ao necessitar armazenar e consultar categorias financeiras cadastradas no sistema. O componente **SGBD** atua como provedor, oferecendo os serviços de armazenamento e recuperação dessas informações.

---

### Autenticador ↔ SGBD

O componente **Autenticador** atua como requerente ao consultar os dados de usuários cadastrados para validar credenciais de acesso. O componente **SGBD** atua como provedor, disponibilizando o armazenamento e recuperação das informações de autenticação.

---

### Autenticador ↔ GerenciadorFinanceiro

O componente **GerenciadorFinanceiro** atua como requerente, pois depende da validação de identidade realizada pelo sistema de autenticação para permitir acesso seguro às funcionalidades financeiras. O componente **Autenticador** atua como provedor, fornecendo os serviços de autenticação e autorização dos usuários.