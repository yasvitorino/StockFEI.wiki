**Feito por [Yasmin Vitorino](https://www.github.com/yasvitorino)**

|  | Caso de Uso |
| ------ | ------ |
| Identificador | UC010 |
| Atores | Principal: Cliente|
| Sumário | Envia relatório de posição|
| Complexidade | Média |
| Pré-Condições | sistema recebe relatório do pregão|
| Pós-Condições | Cliente recebe relatório de posição|
| Ponto de Inclusão | UC002 - Autentica Usuário |
| Ponto de Extensão | Não há |

--------------------------


**Fluxo Principal**
<pre>
1.Após o fechamento de cada pregão o sistema verifica quais ordens de compra e venda emitidas pelo cliente 
foram realizadas com sucesso.
2.Sistema faz a comparação de carteira dos clientes
3.O sistema atualiza relatório de posição
4.Sistema disponibiliza relatório de posição.
</pre>

**Fluxo Alternativo**
<pre>

</pre>

**Fluxo de Exceção**
<pre>

</pre>
