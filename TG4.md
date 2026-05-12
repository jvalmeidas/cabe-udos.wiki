
<img width="1600" height="500" alt="WhatsApp Image 2026-05-12 at 10 30 28" src="https://github.com/user-attachments/assets/bb9aa1b2-9df1-492c-8134-e9021ace9870" />


# Descrição da Aplicação dos Padrões GRASP

Os padrões *GRASP (General Responsibility Assignment Software Patterns)* foram aplicados no sistema de *Controle de Gastos Pessoais* com o objetivo de distribuir corretamente as responsabilidades entre os objetos envolvidos no caso de uso principal *“Registrar Despesa”*.

A utilização desses padrões contribui para a criação de um sistema mais organizado, modular, reutilizável e de fácil manutenção, seguindo boas práticas da orientação a objetos.

---

# 1. Controller (Controlador)

O padrão *GRASP Controller* foi aplicado na classe :ControladorDespesa.

Essa classe é responsável por receber as solicitações realizadas pela interface :TelaRegistrarDespesa e coordenar todo o fluxo do caso de uso.

No diagrama de sequência, o controlador atua como intermediador entre a interface e as demais camadas do sistema, sendo responsável por:

- receber os dados da despesa informados pelo usuário;
- encaminhar os dados para processamento;
- solicitar o salvamento das informações;
- retornar mensagens de confirmação para a interface.

## Motivo da utilização

O padrão *Controller* foi utilizado para evitar que a interface gráfica possua responsabilidades de negócio, centralizando o controle do fluxo em uma classe específica.

Sua utilização proporciona:

- melhor separação de responsabilidades;
- maior organização da aplicação;
- facilidade de manutenção;
- redução do acoplamento entre interface e lógica de negócio.

---

# 2. Creator (Criador)

O padrão *GRASP Creator* foi aplicado na criação do objeto relacionado à despesa dentro da classe :DespesasService.

No fluxo do sistema, o serviço recebe os dados enviados pelo controlador e executa a operação de criação da despesa antes de realizar o salvamento no repositório.

Esse padrão é identificado no momento em que o sistema cria a nova despesa a partir das informações fornecidas pelo usuário.

## Motivo da utilização

O padrão *Creator* foi utilizado porque a classe :DespesasService possui as informações necessárias para instanciar corretamente o objeto da despesa.

Sua utilização permite:

- melhor distribuição de responsabilidades;
- organização da lógica de criação dos objetos;
- redução de dependências desnecessárias;
- maior clareza estrutural no sistema.

---

# 3. Information Expert (Especialista em Informação)

O padrão *Information Expert* foi aplicado nas classes responsáveis pelo processamento e armazenamento das informações financeiras.

A classe de serviço manipula os dados da despesa, como:

- valor;
- categoria;
- descrição;
- data do gasto.

Como essas informações pertencem diretamente ao domínio da despesa, a responsabilidade de tratá-las foi atribuída às classes que possuem conhecimento sobre esses dados.

## Motivo da utilização

Esse padrão foi utilizado para garantir que cada responsabilidade seja atribuída ao objeto que possui as informações necessárias para executá-la.

Isso proporciona:

- maior coesão das classes;
- melhor organização do sistema;
- facilidade de entendimento da modelagem.

---

# 4. Low Coupling (Baixo Acoplamento)

O sistema foi estruturado utilizando o princípio de *baixo acoplamento* entre os objetos.

Cada classe possui uma responsabilidade específica e se comunica apenas com os componentes necessários para executar sua função.

Exemplos observados no diagrama:

- a interface não acessa diretamente o banco de dados;
- o controlador não realiza operações de persistência diretamente;
- o salvamento é delegado ao RepositorioDespesa;
- o acesso ao banco é realizado pela camada despesasDAO.

## Motivo da utilização

O padrão *Low Coupling* foi utilizado para reduzir a dependência entre as classes do sistema.

Isso facilita:

- manutenção do código;
- alterações futuras;
- substituição de componentes;
- evolução da aplicação sem impactos excessivos.

---

# 5. High Cohesion (Alta Coesão)

O sistema também foi desenvolvido seguindo o princípio de *alta coesão*.

Cada objeto possui responsabilidades bem definidas dentro da aplicação:

- :TelaRegistrarDespesa → interação com o usuário;
- :ControladorDespesa → controle do fluxo do caso de uso;
- :DespesasService → processamento das regras relacionadas às despesas;
- RepositorioDespesa → persistência das despesas;
- despesasDAO → comunicação com o banco de dados.

## Motivo da utilização

O padrão *High Cohesion* foi utilizado para manter cada classe focada em uma única responsabilidade.

Isso proporciona:

- maior clareza estrutural;
- código mais organizado;
- facilidade de manutenção;
- melhor reutilização das classes.

---

# Conclusão

A aplicação dos padrões *GRASP* no sistema de Controle de Gastos Pessoais permitiu distribuir corretamente as responsabilidades entre os objetos envolvidos no caso de uso *“Registrar Despesa”*.

Com a utilização desses padrões, o sistema tornou-se:

- mais organizado;
- modular;
- reutilizável;
- escalável;
- mais fácil de manter e evoluir futuramente.

Além disso, os padrões contribuíram para uma modelagem orientada a objetos mais adequada, alinhada às boas práticas da Engenharia de Software e ao desenvolvimento de sistemas de qualidade.