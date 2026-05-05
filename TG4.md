
<img width="1600" height="781" alt="WhatsApp Image 2026-05-05 at 10 35 35" src="https://github.com/user-attachments/assets/15b9dc20-5e93-46c2-9454-169bf47a134e" />
<img width="1600" height="781" alt="WhatsApp Image 2026-05-05 at 10 35 35" src="https://github.com/user-attachments/assets/15b9dc20-5e93-46c2-9454-169bf47a134e" />

# Padrões GRASP

**Controller**

O padrão Controller foi aplicado na classe ControladorDespesa, responsável por receber as solicitações da interface e coordenar o fluxo do caso de uso Registrar Despesa.

Esse padrão evita que a interface gráfica concentre regras de negócio, promovendo melhor organização, reutilização e manutenção do sistema.


**Creator**

O padrão Creator foi aplicado porque ControladorDespesa possui as informações necessárias para instanciar objetos da classe Despesa.

A utilização desse padrão melhora a distribuição de responsabilidades e reduz dependências desnecessárias entre objetos.


**Information Expert**

O padrão Information Expert foi utilizado na classe RelatorioFinanceiro, responsável pelos cálculos de saldo, receitas e despesas.

Como essa classe possui os dados necessários para gerar os relatórios financeiros, ela se torna a mais adequada para executar essas operações.


**Low Coupling**

O sistema foi estruturado com baixo acoplamento entre as classes.

A interface não acessa diretamente o banco de dados, utilizando controladores e repositórios intermediários. Isso reduz impactos causados por futuras alterações.


**High Cohesion**

Cada classe possui responsabilidades específicas e bem definidas:

- Tela → interação com usuário;
- Controller → coordenação;
- Entidades → armazenamento de dados;
- Relatórios → cálculos financeiros;
- Repositório → persistência.

Isso aumenta organização, clareza e facilidade de manutenção.


# Benefícios da aplicação dos padrões GRASP

**A utilização dos padrões GRASP proporcionou:**

- melhor distribuição de responsabilidades;
- maior organização estrutural;
- facilidade de manutenção;
- redução do acoplamento;
- maior reutilização das classes;
- melhor escalabilidade do sistema.