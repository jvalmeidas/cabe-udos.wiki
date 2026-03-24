# Modelo de dominio

<img width="1226" height="1262" alt="ModeloDominio drawio" src="https://github.com/user-attachments/assets/2e8d70e3-7d73-48c5-bbde-dc2a7353ce9b" />


# Wire frame

<img width="461" height="823" alt="Captura de tela 2026-03-24 082200" src="https://github.com/user-attachments/assets/ee6149ff-d2af-48f3-b4e8-00ac1cb88409" />


<img width="421" height="814" alt="Captura de tela 2026-03-24 082226" src="https://github.com/user-attachments/assets/06cb36e4-c877-431f-9833-f5f6ff16fc7b" />

<img width="419" height="737" alt="Captura de tela 2026-03-24 082302" src="https://github.com/user-attachments/assets/d6adf018-5234-42df-9419-2fa119427404" />

<img width="436" height="823" alt="Captura de tela 2026-03-24 082315" src=
<img width="429" height="806" alt="Captura de tela 2026-03-24 082333" src="https://github.com/user-attachments/assets/80cfb6f6-2a07-4429-a0a9-3e3f87e4771b" />

"https://github.com/user-attachments/assets/edcd9a7c-c29b-472d-b66b-6dc18fb57da4" />

<img width="436" height="824" alt="Captura de tela 2026-03-24 082350" src="https://github.com/user-attachments/assets/37f9d5af-2f0b-4b5a-9eec-80d42948cd00" />

**## Explicação das telas**


sociação entre o Protótipo e o Diagrama de Domínio

O protótipo desenvolvido representa visualmente as funcionalidades definidas no modelo de domínio, garantindo que cada tela corresponda às entidades e relacionamentos do sistema.

**1. Tela de Login → Entidade Usuário**

A tela inicial de login está diretamente associada à entidade Usuário, permitindo a autenticação por meio dos atributos email e senha.
Essa tela representa o ponto de entrada do sistema, onde o usuário acessa suas informações financeiras.



**2. Tela Principal (Home) → Conta / Usuário / ResumoMensal**

A tela principal apresenta uma visão geral do sistema e está associada a múltiplas entidades:

Conta: exibe informações como saldo, agência, número e titular
Usuário: identifica o usuário logado
ResumoMensal: fornece acesso ao resumo financeiro do período

Além disso, essa tela centraliza a navegação para as demais funcionalidades, como transações, cartões, limites e metas.

**3. Tela de Resumo Mensal → ResumoMensal / Transação**

A tela de resumo mensal está diretamente associada à entidade ResumoMensal, apresentando:

total de receitas (entradas)
total de despesas (saídas)
saldo (resultado)

Esses dados são consolidados a partir das Transações, conforme o relacionamento "consolida" presente no diagrama.

**4. Tela de Transações → Transação / Categoria / Conta**

A tela de transações está associada à entidade Transação, sendo responsável por exibir o histórico financeiro.

Cada transação apresentada contém:

dataHora
valor
formaPagamento
tipoTransacao

Além disso, as transações:

são vinculadas a uma Conta (registro financeiro)
são classificadas por uma Categoria, conforme o relacionamento "classifica"

**5. Tela de Cartões → CartaoCredito / CartaoDebito / Conta / FaturaCartao**

A tela de cartões está associada às entidades:

CartaoCredito
CartaoDebito

Ambas vinculadas à entidade Conta, conforme o relacionamento "vincula".

Para o cartão de crédito, também há associação com:

FaturaCartao, exibindo informações como valor da fatura, limite disponível e datas

As transações realizadas no crédito compõem a fatura, conforme o relacionamento "compõe".

**6. Controle de Limite de Gastos → LimiteGasto / Categoria**

A funcionalidade de definição de limite de gastos, presente na tela principal, está associada à entidade LimiteGasto.

Permite ao usuário:

definir um valor limite
estabelecer um período
opcionalmente associar a uma Categoria

Essa relação corresponde ao vínculo "aplica-se a" no diagrama.

**7. Meta de Economia → MetaEconomia / Usuário**

A funcionalidade de meta de economia está associada à entidade MetaEconomia, sendo definida pelo usuário.

Permite:

definir um valor objetivo
acompanhar o progresso da economia

Essa funcionalidade auxilia no planejamento financeiro do usuário.

**8. Integração Geral (Coerência com o Domínio)**

O protótipo reflete corretamente os principais relacionamentos do modelo de domínio:

O Usuário é titular de uma ou mais Contas
A Conta registra Transações
As Transações são classificadas por Categoria
As transações de crédito compõem a FaturaCartao
O ResumoMensal consolida todas as transações
O usuário define Limites de Gasto e Metas de Economia

Dessa forma, o protótipo mantém consistência com o modelo conceitual, representando adequadamente as interações do usuário com o sistema.



