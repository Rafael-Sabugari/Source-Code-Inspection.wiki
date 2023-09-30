|   |   |
|---|---|
|__Identificador__| CSU03 |
| __Nome__ | Solicitar troco |
| __Atores__ | Cliente |
| __Sumário__ | O troco é devolvido. Vale ressaltar que o troco também é em nota de papel-moeda. |
| __Complexidade__ | Fácil |
| __Regras de Negócio__ | N/D |
| __Pré-condição__ | N/D |
| __Pós-condição__ | O valor em nota de papel-moeda é devolvido e o saldo disponível é zerado |
| __Pontos de Inclusão__ | N/D |
| __Pontos de Extensão__ | N/D |

### Fluxo Principal

|   |   |
|---|---|
|__Ações do Ator__| Ações do Sistema |
| 1. O Cliente solicita devolução do saldo restante como troco. |  |
|  | 2. O Sistema verifica o saldo e devolve a quantidade do saldo em notas de papelmoeda. |
| | 3. O Sistema zera o valor do saldo. |
| | 4. O sistema informa o saldo atual. Caso de Uso é encerrado. |

