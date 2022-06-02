**Feito por [Yasmin Vitorino](https://github.com/yasvitorino)**

|  | Caso de Uso |
| ------ | ------ |
| Identificador | UC005 |
| Atores | Principal: Cliente|
| Sumário | Atualiza Conta Corrente |
| Complexidade | Baixa |
| Pré-Condições | O sistema deve exibir um formulário de preenchimento para o usuário|
| Pós-Condições | O sistema deve armazenar as informações e enviar um comprovante ao cliente|
| Ponto de Inclusão | Não há |
| Ponto de Extensão | Não há |

--------------------------


**Fluxo Principal**
<pre>
1. Usuário clica no link para preencher o formulário de depósito na conta corrente.
2. Sistema retorna formulário para o usuário.
3. Usuário preenche o formulário de depósito.
4. Sistema verifca se o investidor tem o saldo disponível para depósito.
5. Sistema retorna para o usuário mensagem de confirmação. 
6. Sistema salva atualização da conta corrente e envia comprovante ao investidor.

</pre>

**Fluxo Alternativo**
<pre>
4b. Investidor não tem saldo disponível.
4b1. Sistema retorna aviso de saldo indisponível para o investidor.
</pre>

**Fluxo de Exceção**
<pre>

</pre>
