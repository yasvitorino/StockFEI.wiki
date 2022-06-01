**Feito por [Mateus Queiroz](https://github.com/unifmfigueiredo)**

|  | Caso de Uso |
| ------ | ------ |
| Identificador | UC004 |
| Atores | Principais: Market |
| Sumário | Momento do dia no qual acontecem as negociações de ações |
| Complexidade | Média |
| Pré-Condições | O cliente ter uma conta |
| Pós-Condições | Realizar a compra ou venda de uma ação |
| Ponto de Inclusão | Não há |
| Ponto de Extensão | Não há |

--------------------------


**Fluxo Principal**
<pre>
1. O sistema realiza a abertura do pregão.
2. O cliente realiza uma compra/venda de ação.
3. O sistema exibe o formulário de compra/venda.
4. O cliente preenche o formulário com as informações necessárias e confirma a compra/venda.
5. O sistema armazena as informações e notifica o cliente.
6. O sistema realiza o fechamento do pregão.
</pre>

**Fluxo Alternativo**
<pre>
1b. O cliente recebe uma ordem de compra.
1c. O cliente recebe uma ordem de venda.

1d. O cliente decide entrar em uma negociação.
1d2. O cliente busca outro cliente interessado em vender ou comprar em ação.
1d3. Os clientes realizam uma proposta.
</pre>

**Fluxo de Exceção**
<pre>
6b. Ordens enviadas enquanto o pregão estiver fechado é desconsiderado.
</pre>