
<img width="1600" height="788" alt="WhatsApp Image 2026-05-12 at 10 30 28" src="https://github.com/user-attachments/assets/bb9aa1b2-9df1-492c-8134-e9021ace9870" />


# Padrões GRASP

Os padrões GRASP (General Responsibility Assignment Software Patterns) foram utilizados no desenvolvimento do sistema de Controle de Gastos Pessoais com o objetivo de distribuir corretamente as responsabilidades entre os objetos do sistema, tornando a aplicação mais organizada, reutilizável, de fácil manutenção e com baixo acoplamento.

No caso de uso principal “Registrar Despesa”, alguns padrões GRASP foram aplicados para melhorar a estrutura do sistema e garantir uma melhor divisão das funções entre as classes.

---

# 1. Controller (Controlador)

O padrão GRASP Controller foi aplicado na classe :ControladorDespesa.

Essa classe é responsável por receber as solicitações vindas da interface :TelaRegistrarDespesa e coordenar todo o fluxo do caso de uso “Registrar Despesa”.

No diagrama de sequência, o controlador recebe os dados informados pelo usuário e executa as principais operações do sistema, como:

* validar os dados da despesa;
* solicitar a criação da despesa;
* enviar os dados para persistência;
* retornar mensagens de sucesso para a interface.

## Motivo da utilização

O padrão Controller foi utilizado para evitar que a interface gráfica possua regras de negócio, centralizando o controle do fluxo do sistema em uma classe específica.

Isso proporciona:

* melhor organização do sistema;
* separação entre interface e lógica de negócio;
* maior facilidade de manutenção;
* reutilização das funcionalidades.

---

# 2. Creator (Criador)

O padrão GRASP Creator foi aplicado no momento em que o objeto de despesa é criado no sistema.

No diagrama, a criação ocorre através da operação:

text id="tmw3k2"
create(dadosDespesa)


A responsabilidade de criação foi atribuída ao :ControladorDespesa, pois ele possui todas as informações necessárias para instanciar o objeto relacionado à despesa.

## Motivo da utilização

Esse padrão foi utilizado porque o controlador já manipula os dados recebidos da interface e possui conhecimento suficiente para criar corretamente o objeto.

A aplicação desse padrão permite:

* distribuição correta das responsabilidades;
* redução de dependências entre objetos;
* melhor organização da modelagem orientada a objetos.

---

# 3. Information Expert (Especialista em Informação)

O padrão Information Expert foi aplicado ao objeto responsável pelas informações financeiras da despesa.

A classe relacionada à despesa possui os dados necessários para armazenar:

* valor;
* categoria;
* descrição;
* data do gasto.

Dessa forma, ela se torna a responsável natural por manipular essas informações.

## Motivo da utilização

Esse padrão foi utilizado para garantir que cada responsabilidade seja atribuída ao objeto que possui as informações necessárias para executá-la.

Isso melhora:

* a coesão das classes;
* a organização interna do sistema;
* a clareza da modelagem.

---

# 4. Low Coupling (Baixo Acoplamento)

O sistema foi estruturado utilizando o princípio de baixo acoplamento entre os objetos.

Cada classe possui uma função específica e se comunica apenas com os elementos necessários.

Por exemplo:

* a interface não acessa diretamente o banco de dados;
* o banco de dados não possui contato direto com o usuário;
* o controlador atua como intermediador das operações.

## Motivo da utilização

O padrão Low Coupling foi utilizado para reduzir dependências excessivas entre as classes.

Isso facilita:

* futuras alterações no sistema;
* manutenção do código;
* substituição de componentes;
* evolução da aplicação.

---

# 5. High Cohesion (Alta Coesão)

O sistema também foi desenvolvido seguindo o princípio de alta coesão.

Cada objeto possui responsabilidades bem definidas:

* :TelaRegistrarDespesa → interação com o usuário;
* :ControladorDespesa → controle do fluxo do caso de uso;
* :DespesasService → processamento da lógica da despesa;
* :RepositorioDespesa → persistência dos dados;
* :BancoDeDados → armazenamento das informações.

## Motivo da utilização

Esse padrão foi utilizado para manter as responsabilidades organizadas e específicas dentro de cada classe.

Isso proporciona:

* maior clareza estrutural;
* código mais limpo;
* facilidade de entendimento;
* simplificação da manutenção do sistema.

---

# Conclusão

A utilização dos padrões GRASP no sistema de Controle de Gastos Pessoais permitiu uma distribuição adequada das responsabilidades entre os objetos envolvidos no caso de uso “Registrar Despesa”.

Com isso, o sistema se tornou:

* mais organizado;
* mais modular;
* mais reutilizável;
* mais fácil de manter;
* mais escalável para futuras melhorias.

Além disso, a aplicação dos padrões contribuiu para uma modelagem orientada a objetos mais correta e alinhada às boas práticas de Engenharia de Software