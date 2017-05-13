# Padrões 

De maneira ampla Padrões de Projeto são soluções encontradas pela comunidade de software para problemas recorrentes. O foco destes padrões esta na reutilização e modularização do software

## Singleton

<table>
<tr> 
	<td> <b>Fator de Significância Arquitetural</b> </td>
	<td> Criação de uma instancia unica para conexão com banco de dados, utilizando de um reaproveitamento de instancias </td> 
</tr>

<tr>
    <td> <b>Solucao</b> </td>
    <td> Aplicação de um padrão <b>Singleton</b> que gerencia o processo de instanciações de objetos</td>
</tr>

</table>

[Código](https://github.com/DSW-20171-Grupo3/GestaoEscolar/blob/master/gestao-escolar/server/connection.js)

## Factory Method

<table>
<tr> 
	<td> <b>Fator de Significância Arquitetural</b> </td>
	<td> Encapsula a criação de objetos deixando as subclasses decidirem quais objetos criar </td> 
</tr>

<tr>
    <td> <b>Solução</b> </td>
    <td> Aplicação de um padrão <b>Factory Method</b> para a criação dos diversos tipos de usuários</td>
</tr>
</table>

![Factory Factory](https://image.ibb.co/koYnJ5/factorymodel.png)

[Código](https://github.com/DSW-20171-Grupo3/GestaoEscolar/blob/master/gestao-escolar/server/connection.js)

# Facade


<table>
<tr> 
	<td> <b>Fator de Significância Arquitetural</b> </td>
	<td> Direcionar rotas das paginas </td> 
</tr>

<tr>
    <td> <b>Solucao</b> </td>
    <td> Aplicação de um padrão <b>Facade</b> para direcionar as rotas de acordo com a requisição feita</td>
</tr>

</table>

[Código](https://github.com/DSW-20171-Grupo3/GestaoEscolar/blob/master/gestao-escolar/lib/router.js)

# Chain of Responsibility

<table>
<tr> 
	<td> <b>Fator de Significância Arquitetural</b> </td>
	<td> Evitar a depêndencia entre um objeto receptor e um objeto solicitante </td> 
</tr>

<tr>
    <td> <b>Solucao</b> </td>
    <td> Aplicação de um padrão <b>Chain of Responsibility</b> para gerenciar o processo de comunicação (requisição e resposta) entre as classes</td>
</tr>

</table>

[Código](https://github.com/DSW-20171-Grupo3/GestaoEscolar/blob/master/gestao-escolar/client/modules/users/controllers/login.js)

# Observer

<table>
<tr> 
	<td> <b>Fator de Significância Arquitetural</b> </td>
	<td> Acompanhar a mudança de status em tempo real e repassar as alterações para a camada view  </td> 
</tr>

<tr>
    <td> <b>Solucao</b> </td>
    <td> Aplicação de um padrão <b>Observer</b> que acompanha as alterações de objetos</td>
</tr>

</table>

[Código](https://github.com/DSW-20171-Grupo3/GestaoEscolar/blob/master/gestao-escolar/client/modules/users/controllers/perfil.js)

# Controller

Padrão MVC aplicado na arquitetura do software

# Low Coupling

Baixo grau de interdepêndencia entre os módulos