**Feito por [Mateus Queiroz](https://github.com/unifmfigueiredo)**

|  | Caso de Uso |
| ------ | ------ |
| Identificador | UC005 |
| Atores | Principais: Market |
| Sumário | Negociar uma ação |
| Complexidade | Média |
| Pré-Condições | O cliente dar ou receber uma oferta de venda ou compra |
| Pós-Condições | O sistema armazenar que a oferta foi vendida ou comprada |
| Ponto de Inclusão | Não há |
| Ponto de Extensão | Não há |

--------------------------


**Fluxo Principal**
<pre>
1. O cliente entra em uma negociação.
2. O sistema exibe os clientes que estão dispostos a vender uma ação.
3. O cliente decide realizar uma oferta de compra.
4. O sistema notifica ao cliente que está vendendo que há um cliente interessado em comprar.
5. Os clientes entram em comum acordo e a compra foi realizada.
</pre>

**Fluxo Alternativo**
<pre>
4b. O sistema exibe os clientes que estão dispostos a comprar sua ação.
5b. O cliente decide analisar as ofertas de compra.
6b. Os clientes entram em comum acordo e a venda foi realizada.
</pre>

**Fluxo de Exceção**
<pre>
5a. Os clientes não entram em um acordo.
</pre>