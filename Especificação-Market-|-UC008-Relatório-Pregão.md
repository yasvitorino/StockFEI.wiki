**Feito por [Yasmin Vitorino](https://github.com/yasvitorino)**

|  | Caso de Uso |
| ------ | ------ |
| Identificador | UC008 |
| Atores | Principal: Cliente|
| Sumário | Atualiza Conta Corrente |
| Complexidade | Baixa |
| Pré-Condições | O investidor deve ter participado do pregão|
| Pós-Condições | O sistema deve armazenar as informações que serão usadas para atualizar a carteira de ações do cliente|
| Ponto de Inclusão | UC002 - Autentica Usuário |
| Ponto de Extensão | Não há |

--------------------------


**Fluxo Principal**
<pre>
1. Após o fechamento de cada pregão a DealBroker envia um relatório consolidado de todas as negociações realizadas.
2. Sistema separa a informação do pregão por investidor.
3. Sistema disponibiliza relatório de pregão.
4. Sistema faz a atualização da carteira do cliente e dos relatórios de ativos e de posição, respectivamente.


</pre>

**Fluxo Alternativo**
<pre>

</pre>

**Fluxo de Exceção**
<pre>

</pre>
