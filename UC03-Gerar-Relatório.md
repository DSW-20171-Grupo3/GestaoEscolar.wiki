## Histórico de Revisões

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
|04/05/2017|1.0|Criação do documento|Eduardo Brasil|

## Índice

1. [Gerar Relatório](#section1)
2. [Fluxo de Eventos](#section2)
3. [Requisitos Especiais](#section3)
4. [Condições Prévias](#section4)
5. [Condições Posteriores](#section5)

## UC03 - Gerar Relatório

<a name='section1'></a>
### 1. Gerar relatório

#### 1.1 Breve descrição

Este caso de uso é responsável por gerar um relatorio com informações do aluno como nome, matricula entre outros assim como a frequencia do aluno.

<a name='section2'></a>
### 2. Fluxo de Eventos

#### 2.1 Fluxo Básico
1- O usuário solicita consultar um aluno.

2- O sistema apresenta um box para a inserção do nome e matricula do aluno.

3- O usuário insere o nome e a matricula do aluno e seleciona buscar.

4- O sistema retorna para o usuário as informações do aluno.

5- O usuário seleciona o mês que deseja obter o relatório.

6- O sistema retorna para o usuário o relatório do aluno.

7- O usuário seleciona se deseja obter o relatório em PDF ou DOC.

8- O sistema exporta o relatório no formato desejado pelo usuário.

#### 2.2 Fluxos Alternativos

##### 2.2.1 Fluxo Alternativo 1

1- O Usuario solicita consultar um aluno.

2- O sistema apresenta um box para a inserção do nome e matricula do aluno.

3- O usuario insere o nome e a matricula do aluno e seleciona buscar.

4- O sistema não encontra os dados sobre o aluno

5- O sistema retorna para a tela de consulta

<a name='section3'></a>
### 3. Requisitos Especiais

#### 3.1 Requisito Especial 1
O sistema deve oferecer exportar o relatório de formas destintas cabendo ao usuario informar se o relatŕio será gerado em formato de pdf ou doc.

<a name='section4'></a>
### 4. Condições Prévias

#### 4.1 Condição Prévia 1
Ter um gestor ou responsável logado no sistema .
 
<a name='section5'></a>
### 5. Condições Posteriores

#### 5.1 Condição Posterior 1
Após exportar o relatório será aberto um box com informando que o relatorio foi exportado com sucesso, ao usuario confirmar esta informação o caso de uso é encerrado.