## Introdução

As estações de trem frequentemente fornecem máquinas de vender bilhetes que imprimem um bilhete quando um cliente insere a quantia correta para pagar a passagem. As máquinas mantêm uma soma total da quantidade de dinheiro que coletou durante toda sua operação.

## 1. Requisitos

As estações de trem frequentemente fornecem máquinas de vender bilhetes que imprimem um bilhete quando o cliente insere a quantia correta para pagar a passagem. As máquinas mantêm uma soma total da quantidade de dinheiro que coletaram durante toda sua operação.

### 1.1 Catálogo dos Atores

|     Ator     |   Descrição  |
|--------------|--------------|
|    Cliente   | Usuário da máquina de bilhetes.  |

### 1.2 Diagrama dos Casos de Uso

* Diagrama ilustrando os casos de uso principais, como inserir dinheiro, solicitar bilhete e solicitar troco.

### 1.3 Especificação dos Casos de Uso

#### CSU01 – Inserir Dinheiro
|**Identificador** |CSU01 |
| - | - |
|**Nome** |Inserir dinheiro |
|**Atores** |Cliente |



|**Sumário** |Uma quantia de dinheiro é inserida na máquina. É importante ressaltar que essa quantia sempre é representada por uma única nota de papel-moeda. |
| - | - |
|**Complexidade** |Médio |
|**Regras de Negócio** |N/D |
|**Pré-condições** |N/D |
|**Pós-condição** |O valor inserido é adicionado ao saldo total disponível. |
|**Pontos de Inclusão** |N/D |
|**Pontos de Extensão** |N/D |



|**Fluxo Principal** ||
| - | :- |
|**Ações do Ator** |**Ações do Sistema** |
|1\. O  Cliente insere uma nota de papel- moeda. ||
||2\.  O  Sistema  mostra  uma  mensagem informando para o Cliente aguardar alguns instantes. |
||3\. O Sistema valida a nota de papel-moeda inserida. |
||4\. O  Sistema adiciona o valor ao saldo disponível. |
||5\. O Sistema informa que a nota de papel- moeda foi aceita. |
||6\. O sistema informa o saldo atual. Caso de Uso é encerrado. |



|**Fluxo de Exceção 1: 3a. O Sistema não valida a nota de papel-moeda.** ||
| - | :- |
|**Ações do Ator** |**Ações do Sistema** |
||1\.  O  Sistema devolve a  nota de  papel- moeda. |
||2\. Enquanto o Cliente não retirar a nota de papel-moeda, o  Sistema  informa que  a nota de papel-moeda é inválida. |
|3\. O Cliente retira a nota de papel-moeda. ||
||4\. Volta ao passo 6 do Fluxo Principal. |

#### CSU02 – Solicitar Bilhete
|**Identificador** |CSU02 |
| - | - |
|**Nome** |Solicitar bilhete |
|**Atores** |Cliente |
|**Sumário** |Um único bilhete de transporte é impresso. |
|**Complexidade** |Fácil |
|**Regras de Negócio** |N/D |
|**Pré-condições** |N/D |
|**Pós-condição** |Um bilhete é impresso e seu valor é debitado do saldo disponível. |
|**Pontos de Inclusão** |N/D |
|**Pontos de Extensão** |N/D |
| - | - |



|**Fluxo Principal** ||
| - | :- |
|**Ações do Ator** |**Ações do Sistema** |
|1\. O Cliente solicita impressão do bilhete de transporte. ||
||2\. O  Sistema verifica o saldo e emite o bilhete. |
||3\. O sistema informa o saldo atual. Caso de Uso é encerrado. |



|**Fluxo de Exceção 1: 2a. O saldo é insuficiente para emissão do bilhete.** ||
| - | :- |
|**Ações do Ator** |**Ações do Sistema** |
||1\.  O  Sistema  informa  que  o  saldo  é insuficiente. |
||2\. Volta ao passo 3 do Fluxo Principal. |
#### CSU03 – Solicitar Troco
|**Identificador** |CSU03 |
| - | - |
|**Nome** |Solicitar troco |
|**Atores** |Cliente |
|**Sumário** |O troco é devolvido. Vale ressaltar que o troco também é em nota de papel-moeda. |
|**Complexidade** |Fácil |
|**Regras de Negócio** |N/D |
|**Pré-condições** |N/D |
|**Pós-condição** |O valor em nota de papel-moeda é devolvido e o saldo disponível é zerado. |
|**Pontos de Inclusão** |N/D |
|**Pontos de Extensão** |N/D |



|**Fluxo Principal** ||
| - | :- |
|**Ações do Ator** |**Ações do Sistema** |
|1\. O Cliente solicita devolução do saldo restante como troco. ||
||2\. O Sistema verifica o saldo e devolve a quantidade do saldo em notas de papel- moeda. |
||3\. O Sistema zera o valor do saldo. |
||3\. O sistema informa o saldo atual. Caso de Uso é encerrado. |
## 2. Projeto Orientado a Objetos

### 2.1 Diagrama de Classes Principal

![Aspose Words 97c57c73-78f7-452a-b23f-493e8740f0af 002](https://github.com/user-attachments/assets/570b9335-6d95-47fe-94ba-599161995c41)

### 2.2 Diagrama de Classes de Interação

![Aspose Words 97c57c73-78f7-452a-b23f-493e8740f0af 003](https://github.com/user-attachments/assets/951dd438-8bc2-482d-9219-0a8cc86ca1e8)

### 2.3 Diagrama de Sequência – Inserir Dinheiro

![Aspose Words 97c57c73-78f7-452a-b23f-493e8740f0af 004](https://github.com/user-attachments/assets/afb6ebf5-4282-41b0-9411-39ab38e3db49)

### 2.4 Diagrama de Sequência – Solicitar Bilhete

![Aspose Words 97c57c73-78f7-452a-b23f-493e8740f0af 005](https://github.com/user-attachments/assets/de6ca2bc-5360-430e-85d6-1fdd8dd6bc01)

### 2.5 Diagrama de Sequência – Solicitar Troco

![Aspose Words 97c57c73-78f7-452a-b23f-493e8740f0af 006](https://github.com/user-attachments/assets/cb1cc182-4a19-4c46-a41f-077bfc9e0519)




