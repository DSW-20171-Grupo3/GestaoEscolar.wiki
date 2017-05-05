## Histórico de Revisões

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
|04/05/2017|1.0|Criação do documento|Eduardo Brasil|

## Índice

1. [Consultar frequência](#section1)
2. [Fluxo de Eventos](#section2)
3. [Requisitos Especiais](#section3)
4. [Condições Prévias](#section4)
5. [Condições Posteriores](#section5)

## UC01 - Consultar frequência

<a name='section1'></a>
### 1. Consultar frequência

#### 1.1 Breve descrição
O Gestor ou responsável logado poderá realizar a consulta da frequencia do aluno na escola.

<a name='section2'></a>
### 2. Fluxo de Eventos

#### 2.1 Fluxo Básico
<p align="justify"> O Gestor ira efetuar o login no sistema, logo apos a autenticação no sistema, ele poderá digitar o nome ou a matricula do aluno na interface do sistema. o sistema irá retornar para o gestor um relatório com as informações a cerca da frequencia do aluno pesquisado.</p>

#### 2.2 Fluxos Alternativos

##### 2.2.1 Fluxo Alternativo 1 
<p align="justify"> O aluno pesquisado não é encontrado no sistema, o gestor cadastra o aluno no banco de dados para que o mesmo passe a fazer parte do sistema, podendo assim consultar a frequencia do mesmo posteriormente.
</p>

<a name='section3'></a>
### 3. Requisitos Especiais

#### 3.1 Requisito Especial 1
<p align="justify">A interface do sistema deve possuir uma caixa de texto para a entrada do nome e  número de matrícula do aluno que deseja saber a frequencia a partir da digitação do usuário. </p>

<a name='section4'></a>
### 4. Condições Prévias

#### 4.1 Aluno cadastrado no sistema
O Gestor deve estar cadastrado no sistema para que consiga consultar o relatorio de frequência seja registrada.

#### 4.2 Usuário logado no sistema
O usuário deve estar logado no sistema como gestor ou responsável para poder realizar a consulta de frequência do aluno.

<a name='section5'></a>
### 5. Condições Posteriores

#### 5.1 Condição Posterior 1
Após a busca pelo aluno que deseja-se saber a frequencia é gerado um relatório com as informações pertinentes ao aluno pesquisado no sistema.
