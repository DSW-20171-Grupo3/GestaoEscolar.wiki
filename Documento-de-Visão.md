# **Visão**

##  ***#Gestão Escolar***

### **Versão 1.0**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
21/03/2017|1.0|Estrutura do documento|Eduardo Brasil
26/03/2017|1.1|Revisão do documento|Anderson Silva
26/03/2017|1.2|Revisão do documento|Rudmar Rodrigues

#### 1. Introdução

##### 1.1 Finalidade
O propósito desse documento é criar uma visão geral sobre o sistema proposto (Gestão Escolar). Oferecendo assim uma visão mais ampla das caracteristicas dos problemas envolvidos e as soluções de melhoria propostas pelo Gestão Escolar.
##### 1.2 Escopo
O controle de assiduidade das escolas do Distrito Federal era realizado até pouco tempo apenas em meio físico em diários de classe, que leva a algumas dificuldade como acesso, sendo o professor o único com acesso direto, fica difícil da direção ou pais fazer um acompanhamento. Em 2012 foi implementado uma política de diário de classe eletrônica, em que os professores deveriam usar planilhas no excel para o registro de presença. Também se mostrou uma solução pouco satisfatória, pois não existe um acompanhamento real de presença, apenas um relatório ao final do mês.  
##### 1.3 Visão Geral
Gestão Escolar visa apresentar uma solução inteligente para o controle de presença. Ao entrar na escola os alunos apresentam a carteirinha de estudante, e ao entrar sua presença será efetuada no sistema. Podendo então ser acompanhada por pais e professores em tempo real em uma aplicação web. 

#### 2. Posicionamento

##### 2.1 Descrição do Problema
**O problema da** chamada escolar **afeta** transparência **cujo o impacto é** o numero de faltas **uma boa solução seria** implementar um sistema de acompanhamento.
##### 2.2 Sentença de Posição do Sistema

Para|Alunos de graduação
-----|------------------------------
Que| precisam de um acompanhamento de presença
O| **Gestão Escolar** é uma aplicação web
Que| permite acesso a presença
O **Gestão Escolar**|é uma solução open software acessível as escolas
Que| Diferente de| contratar uma empresa de desenvolvimento

#### 3. Descrições dos Envolvidos e Usuários

##### 3.1 Resumo dos Envolvidos

| Nome        | Descrição| Responsabilidade|
| ------------- |:-------------:| -----:|
| Professor      | Professora da Universidade de Brasília. | Facilitadora, orienta e transmite conhecimento parra o desenvolvimento do projeto. |
| Alunos     | Alunos de graduação do curso de Engenharia de Software da Universidade de Brasília, cursando a disciplina de desenho de software|   Desenvolver todo o projeto, com base em conhecimentos adquiridos no curso e na disciplina.|
| Monitores| São alunos monitores das disciplinas de desenho de software|Auxiliam as equipes a desenvolverem o projeto|

##### 3.2 Resumo dos Usuários

Nome|Descrição
----|--------------------------------------------------------------------------------
Responsáveis Legais| Pessoas que precisam acompanhar as faltas do aluno responsável. 
Direção| Controle administrativo da escola.
Assistente Social| Checam a presença de alunos bolsistas.

##### 3.3 Principais Necessidades dos Usuários ou dos Envolvidos

Necessidade|Prioridade|Preocupações|Solução Atual|Solução Proposta
-----------|----------|------------|-------------|-----------------------------------------------
Acompanhamento em tempo real da chamada | Alta | Minimizar o custo | Alto investimento da escola | Software livre
* **Alta:** Alta necessidade no sistema deve ser implementado primeiramente.
* **Média:** Necessário ao sistema, porém pode ser implementado posteriormente. 
* **Baixa:** A falta da  implementação não gera gera percas ao sistema, podendo ser implementado por ultimo.

#### 4. Ambiente do Usuário
O Gestão Escolar é uma solução web, para poder acessar é necessário possuir um navegador web compatível com as tecnologias java. 
#### 5. Visão Geral do Sistema
A proposta do Gestão Escolar é oferecer um acompanhamento em tempo real das presenças de alunos, onde pais, professores ou interessados possam ter um controle geral de presenças.
##### 5.1 Perspectiva do Sistema
O sistema deverá atualizar uma planilha de presença através de uma plataforma web, um usuário com privilégio deve constatar a presença do aluno, por meio de carteirinha ou chamada oral, confirmando sua presença no sistema. As atualizações serão diárias, aumentando a visibilidade proporcionada aos pais de alunos e para direção.

##### 5.2 Suposições e Dependências
É necessário um computador ou celular com acesso à internet. Ainda é necessário possuir um navegador com suporte as tecnologias java na versão 1.8.
##### 5.3 Licenciamento e Instalação
É uma solução open source, não é necessário pagamento de nenhuma taxa para utilizar o Gestão Escolar. E não é necessário instalar a aplicação, como se trata de um site o próprio navegador serve de interface para utilizar o sistema.

### 6. Restrições

É necessário ter conexão com a internet. Por se tratar de uma solução desenvolvida na plataforma web, pode ser utilizado por dispositivo móveis sem dificuldades. Será desenvolvido na linguagem português brasileiro, sem previsão de implementação em outra linguagens.

### 7. Intervalos de Qualidade

A qualidade do produto se baseará em aplicação de métricas de software, e também em verificações e validações a cada iteração do projeto. As métricas que serão utilizadas serão mencionadas futuramente no projeto.

#### 8. Referências Bibliográficas

Documento de Visão do RUP:
Disponível em: <http://www.wthreex.com/rup/process/artifact/ar_vsion.htm> Acesso em: 21 de março de 2017.