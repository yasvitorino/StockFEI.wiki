**Feito por [Yasmin Vitorino](https://www.github.com/yasvitorino)**

|  | Caso de Uso |
| ------ | ------ |
| Identificador | UC004 |
| Atores | Principal: Cliente|
| Sumário | Atualizar a carteira de investimento do cliente|
| Complexidade | Média |
| Pré-Condições | O cliente deve ter participado de algum pregão onde o mesmo comprou ou vendeu alguma ação e o sistema deve ter recebido o relatório do pregão|
| Pós-Condições | A carteira é atualizada com as ações pertencentes ao cliente|
| Ponto de Inclusão | Não há |
| Ponto de Extensão | Não há |

--------------------------


**Fluxo Principal**
<pre>
1.Após o fechamento de cada pregão o sistema verifica quais ordens de compra e venda emitidas pelo cliente 
foram realizadas com sucesso.
2.Sistema verifica se alguma ação pertencente ao cliente foi vendida
3.Sistema verifica se o cliente comprou uma nova ação
4.O sistema salva as atualizações na carteira
</pre>

**Fluxo Alternativo**
<pre>
2b. Alguma ação foi vendida
2b1. O sistema retira a ação da carteira do cliente
</pre>
<pre>
3b. Alguma ação foi comprada
3b1. O sistema adiciona a ação na carteira do cliente
</pre>

**Fluxo de Exceção**
<pre>

</pre>