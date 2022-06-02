**Feito por [Yasmin Vitorino](https://www.github.com/yasvitorino)**

|  | Caso de Uso |
| ------ | ------ |
| Identificador | UC002 |
| Atores | Principal: Cliente|
| Sumário | Envia relatório de ativos ao cliente|
| Complexidade | Média |
| Pré-Condições | sistema recebe relatório do pregão|
| Pós-Condições | Cliente recebe relatório de ativos|
| Ponto de Inclusão | UC002 - Autentica Usuário |
| Ponto de Extensão | Não há |

--------------------------


**Fluxo Principal**
<pre>
1.Após o fechamento de cada pregão o sistema verifica quais ordens de compra e venda emitidas pelo cliente 
foram realizadas com sucesso.
2.Sistema verifica se alguma ação pertencente ao cliente foi vendida
3.Sistema verifica se o cliente comprou uma nova ação
4.O sistema salva as atualizações
</pre>

**Fluxo Alternativo**
<pre>
2b. Alguma ação foi vendida
2b1. O sistema retira a ação do relatório de ativos do cliente
</pre>
<pre>
3b. Alguma ação foi comprada
3b1. O sistema adiciona a ação no relatório de ativos do cliente
</pre>

**Fluxo de Exceção**
<pre>

</pre>