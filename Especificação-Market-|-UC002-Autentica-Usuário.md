**Feito por [Yasmin Vitorino](https://www.github.com/yasvitorino)**

|  | Caso de Uso |
| ------ | ------ |
| Identificador | UC002 |
| Atores | Principal: Cliente|
| Sumário | Autenticar o usuário dentro do sistema do Market|
| Complexidade | Média |
| Pré-Condições | O cliente deverá clicar no link de acesso à uma das seguintes páginas (Perfil Investidor | Criação Ordem de Compra | Criação Ordem de Venda | Relatório de Ativos | Relatório de Posição)|
| Pós-Condições | O sistema faz a validação de acesso do usuário, permitindo o login caso o acesso esteja correto ou solicitando novo preenchimento caso contrário|
| Ponto de Inclusão | Não há |
| Ponto de Extensão | Não há |

--------------------------


**Fluxo Principal**
<pre>
1.Cliente solicita acesso em uma página que necessita de autenticação de login.
2.Cliente preenche as informações de login corretamente.
3.O sistema faz a validação de acesso do cliente.
4.O sistema libera o cliente para entrar na página solicitada.
</pre>

**Fluxo Alternativo**
<pre>
2b. O cliente digita os dados do login errado. 
2b1. O sistema exibe uma mensagem de erro de autenticação.
2b2. O sistema solicita que o cliente insira novamente os dados de login.
</pre>

**Fluxo de Exceção**
<pre>

</pre>