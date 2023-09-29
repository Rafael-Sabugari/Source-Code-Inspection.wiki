|   |   |
|---|---|
|__Identificador__| CSU01 |
| __Nome__ | Inserir dinheiro |
| __Atores__ | Cliente |
| __Sumário__ | Uma quantia de dinheiro é inserida na máquina. É importante ressaltar que essa quantia sempre é representada por uma única nota de papel-moeda.|
| __Complexidade__ | Médio |
| __Regras de Negócio__ | N/D |
| __Pré-condição__ | N/D |
| __Pós-condição__ | O valor inserido é adicionado ao saldo total disponível |
| __Pontos de Inclusão__ | N/D |
| __Pontos de Extensão__ | N/D |

### Fluxo Principal

|   |   |
|---|---|
|__Ações do Ator__| Ações do Sistema |
| 1. O Cliente insere uma nota de papel-moeda |  |
|  | 2. O Sistema mostra uma mensagem informando para o Cliente aguardar alguns instantes. |
| | 3. O Sistema valida a nota de papel-moeda inserida.|
|  | 4. O Sistema adiciona o valor ao saldo disponível. |
|  | 5. O Sistema informa que a nota de papelmoeda foi aceita. |
|  | 6. O sistema informa o saldo atual. Caso de Uso é encerrado. |

### Fluxo de Exceção 1: 3a. O Sistema não valida a nota de papel-moeda

|   |   |
|---|---|
|__Ações do Ator__| Ações do Sistema |
|  | 1. O Sistema devolve a nota de papel-moeda. |
|  | 2. Enquanto o Cliente não retirar a nota de papel-moeda, o Sistema informa que a nota de papel-moeda é inválida. |
| 3. O Cliente retira a nota de papel-moeda. | |
|  | 4. Volta ao passo 6 do Fluxo Principal. |
