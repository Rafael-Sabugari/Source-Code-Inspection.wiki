|   |   |
|---|---|
|__Identificador__| CSU02 |
| __Nome__ | Solicitar bilhete |
| __Atores__ | Cliente |
| __Sumário__ | Um único bilhete de transporte é impresso |
| __Complexidade__ | Fácil |
| __Regras de Negócio__ | N/D |
| __Pré-condição__ | N/D |
| __Pós-condição__ | Um bilhete é impresso e seu valor é debitado do saldo disponível. |
| __Pontos de Inclusão__ | N/D |
| __Pontos de Extensão__ | N/D |

### Fluxo Principal

|   |   |
|---|---|
|__Ações do Ator__| Ações do Sistema |
| 1. O Cliente solicita impressão do bilhete de transporte |  |
|  | 2. O Sistema verifica o saldo e emite o bilhete. |
| | 3. O sistema informa o saldo atual. Caso de Uso é encerrado. |

### Fluxo de Exceção 1: 2a. O saldo é insuficiente para emissão do bilhete

|   |   |
|---|---|
|__Ações do Ator__| Ações do Sistema |
|  | 1. O Sistema informa que o saldo é insuficiente. |
|  | 2. Volta ao passo 3 do Fluxo Principal. |
