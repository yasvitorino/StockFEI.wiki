**Feito por [Mateus Queiroz](https://github.com/unifmfigueiredo)**

|  | Caso de Uso |
| ------ | ------ |
| Identificador | UC010 |
| Atores | Principais: Market |
| Sumário | Ordens de Venda disponibilizadas a todos os associados |
| Complexidade | Baixa |
| Pré-Condições | Receber as informações vinda do Market |
| Pós-Condições | Notificar que a venda foi realizada |
| Ponto de Inclusão | Não há |
| Ponto de Extensão | Não há |

--------------------------


**Fluxo Principal**
<pre>
1. Cliente envia a ordem de venda.
2. Sistema busca a ordem de venda enviada.
3. Sistema autoriza a venda.
4. Cliente realiza a venda.
5. Sistema notifica que a venda foi realizada.
</pre>

**Fluxo Alternativo**
<pre>

</pre>

**Fluxo de Exceção**
<pre>
1. Não há uma ordem de venda.
</pre>