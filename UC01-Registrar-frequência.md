## Histórico de Revisões

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
|06/04/2017|1.0|Criação do documento|João Pedro|

## Índice

1. [Registrar frequência](#section1)
2. [Fluxo de Eventos](#section2)
3. [Requisitos Especiais](#section3)
4. [Condições Prévias](#section4)
5. [Condições Posteriores](#section5)

## UC01 - Registrar frequência

<a name='section1'></a>
### 1. Registrar frequência

#### 1.1 Breve descrição
O usuário logado poderá realizar o registro da entrada ou saída do aluno na escola.

<a name='section2'></a>
### 2. Fluxo de Eventos

#### 2.1 Fluxo Básico
<p align="justify"> O usuário registrará a entrada do aluno na escola lendo o código de barras da carteira estudantil do aluno ou digitando a matrícula do aluno na interface do sistema. O sistema registrará a matrícula do aluno, a data e o horário da entrada desse aluno em uma tabela do banco de dados. Para o valor do horário de saída, será atribuído o horário de saída usual do turno em que o aluno estuda. </p>

#### 2.2 Fluxos Alternativos

##### 2.2.1 Fluxo Alternativo 1
<p align="justify"> Caso o aluno seja liberado mais cedo que o horário usual do seu turno, o usuário registrará a saída do aluno da escola lendo o código de barras da carteira estudantil do aluno ou digitando a matrícula do aluno na interface do sistema. O sistema alterará o registro do horário de saída para o horário real de saída deste aluno. </p>

<a name='section3'></a>
### 3. Requisitos Especiais

#### 3.1 Requisito Especial 1
<p align="justify">A interface do sistema deve possuir uma caixa de texto para a entrada do número de matrícula do aluno utilizando um leitor de código de barras ou a partir da digitação do usuário. </p>

<a name='section4'></a>
### 4. Condições Prévias

#### 4.1 Aluno cadastrado no sistema
O aluno deve estar cadastrado no sistema para que a sua frequência seja registrada.

#### 4.2 Usuário logado no sistema
O usuário deve estar logado no sistema como porteiro ou gestor para poder realizar o registro de frequência do aluno.

<a name='section5'></a>
### 5. Condições Posteriores

#### 5.1 Condição Posterior 1
O registro de frequência do aluno deve estar registrado em uma tabela do banco de dados para posterior consulta e possível geração de relatórios de frequência.