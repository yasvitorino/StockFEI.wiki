**Feito por [Mateus Queiroz](https://github.com/unifmfigueiredo)**

|  | Caso de Uso |
| ------ | ------ |
| Identificador | UC008 |
| Atores | Principais: Market |
| Sumário | Realizar pagamento da ação |
| Complexidade | Média |
| Pré-Condições | O cliente decidir comprar uma ação |
| Pós-Condições | O sistema armazena as informações de pagamento |
| Ponto de Inclusão | Não há |
| Ponto de Extensão | Não há |

--------------------------


**Fluxo Principal**
<pre>
1. O cliente seleciona a opção de pagamento.
2. O sistema exibe as opções de pagamento.
3. O cliente escolhe uma opção.
4. O cliente escolhe preencher novas informações ou usar as informações já cadastradas no sistema.
6.  O cliente confirma a forma de pagamento desejada.
7.  O sistema valida as informações.
8.  O sistema aprova as informações.
9.  O sistema armazena o pagamento do serviço.
10. O sistema notifica o cliente de que o pagamento foi realizado com sucesso.
</pre>

**Fluxo Alternativo**
<pre>
</pre>

**Fluxo de Exceção**
<pre>
8b.  O sistema reprova o pagamento.
8b1. O sistema notifica ao cliente o motivo do pagamento não ter sido concluido com sucesso.
8b2. O cliente seleciona novo modo de pagamento.
</pre>