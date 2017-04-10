## Histórico de Revisões

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
|21/03/2017|1.0|Criação do documento|João Pedro|
|27/03/2017|1.1|Atualização do Documento|Matheus Mello|
|09/04/2017|1.2|Verificação e Validação|Anderson Silva|


---

## 1. Identificação do problema

<p align="justify">A rede pública estadual de educação do Distrito Federal passou por uma atualização no processo de chamada e frequência escolar nos últimos anos. O processo era realizado manualmente pelos professores, guardados na própria escola e de difícil acesso até ter a implementação de um sistema para realizar essa função. Entretanto, o sistema novo não facilitou a realização de relatórios de assiduidade dos alunos, que é importante principalmente para os alunos bolsistas que dependem desse documento para o recebimento correto de bolsas do governo.</p>

<p align="justify">Nesse cenário, há a necessidade das escolas realizarem a contratação de empresas terceirizadas que possam disponibilizar um segundo sistema para possibilitar o acesso a assiduidade dos alunos a qualquer instante e que gerasse os relatórios necessários. Por não possuir recursos financeiros destinados especificamente para a contratação deste serviço terceirizado, é possível que em algum momento alguma escola não consiga arcar com o pagamento do serviço. Aí surge a necessidade de cada escola possuir seu próprio sistema capaz de realizar o controle de assiduidade dos alunos e permitir somente a entrada dos regularmente matriculados em cada instituição, visando a otimização dos relatórios e um controle mais rápido e eficaz da assiduidade dos seus alunos.</p>

## 2. Necessidades

<p align="justify">As necessidades das escolas estão relacionadas ao controle de assiduidade dos alunos: para se ter acesso de maneira rápida e efetiva às informações de todos os alunos quanto ao comparecimento à aula, para que o responsável tenha acesso a essa informação por outro meio que não dependesse necessariamente da sua ida a escola e para a geração de relatórios de frequência para os alunos bolsistas. Os bolsistas dependem desse documento para a comprovação de que o aluno está frequentando a escola e para a liberação de bolsa para a respectiva família.</p>

## 3. Solução

<p align="justify">De forma a entender e atender as escolas, é proposto uma automatização do atual processo por meio de um sistema que cubra suas respectivas necessidades e resolva o problema principal atual das escolas, que é o dispêndio financeiro para a contratação de uma empresa terceirizada para disponibilizar um sistema. Assim, cada escola terá o sistema para si e dependerá apenas de manutenção.</p>

<p align="justify">A solução controlará os horários de entrada e saída dos alunos a partir de um banco de dados unificado, tendo a capacidade de gerar relatórios e permitir a consulta de alunos a qualquer momento.</p>

<p align="justify">As características e benefícios que o sistema prevê abrange o controle de frequência automatizado e o controle de acesso dos alunos à escola, a confecção de relatórios de assiduidade dos alunos, a permissão de cadastro dos alunos assim como as opções de alterar, apagar e consultar. Também possibilita a consulta utilizando como chave de busca a matrícula, ano letivos, sala, se o aluno é bolsista ou não, entre outros.</p>

<p align="justify">A solução trará benefícios a escola, aos pais e aos alunos. Para a escola ter a possibilidade de verificar a frequência de todos os seus alunos a qualquer instante, assim como a pedido dos responsáveis, além do relatório que é muito importante para os responsáveis. Sem a necessidade de pagar a uma empresa a disponibilização do sistema, as escolas poderão investir os recursos recebidos em outras áreas.</p>

## 4. Elicitação

Duas técnicas de elicitação foram utilizadas para realizar a elicitação de requisitos do projeto.

* ### Entrevista

> Uma entrevista de levantamento de informações é uma conversa direcionada com um propósito específico, que utiliza um formato “pergunta-resposta”. Os objetivos de uma entrevista incluem:
> * obter as opiniões do entrevistado, o que ajuda na descoberta dos problemas-chave a serem tratados;
> * conhecer os sentimentos do entrevistado sobre o estado corrente do sistema;
> * obter metas organizacionais e pessoais; e
> * levantar procedimentos informais.
> (Fonte: [CARVALHO, P. Técnicas de Levantamento de Requisitos. 2009](http://pedrofcarvalho.com.br/PDF/ENGENHARIA_ANALISE_LEVANTAMENTO_REQUSITOS_2.pdf))

<p align="justify">A técnica de entrevista foi muito utilizada nas reuniões com o cliente e ajudou na identificação do problema, a entender as reais necessidades e o que agregaria na solução proposta.</p>

* ### Observação do comportamento

> Permite observar como um gerente obtém, processa, compartilha e usa a informação para executar seu trabalho. No planejamento da observação do comportamento, os seguintes passos devem ser realizados:
> 1. Decidir o que observar (atividades).
> 2. Decidir em que nível de detalhe a atividade deve ser observada.
> 3. Preparar material para a observação.
> 4. Decidir quando observar
> (Fonte: [CARVALHO, P. Técnicas de Levantamento de Requisitos. 2009.](http://pedrofcarvalho.com.br/PDF/ENGENHARIA_ANALISE_LEVANTAMENTO_REQUSITOS_2.pdf))

<p align="justify">A observação do comportamento realizada foi focada exatamente nas categorias de atividades realizadas pelos usuários do sistema e no script das atividades utilizadas por cada usuário.</p>

## Modelagem

* [Diagrama de Classes](https://github.com/DSW-20171-Grupo3/GestaoEscolar/wiki/Diagrama-de-Classes)

* [Modelo de Domínio](https://github.com/DSW-20171-Grupo3/GestaoEscolar/wiki/Modelo-de-Dominio)

* [Casos de Uso](https://github.com/DSW-20171-Grupo3/GestaoEscolar/wiki/Casos-de-Uso)

## Análise

## Verificação e Validação

O  SWEBOK define verificação e validação como... 

At prespecified times and as needed, overall progress towards achievement of the stated objectives
and satisfaction of stakeholder (user and customer)requirements should be evaluated. Similarly,
assessments of the effectiveness of the softwareprocess, the personnel involved, and the tools and
methods employed should also be undertaken regularly and as determined by circumstances.

Because achieving stakeholder satisfaction is a principal goal of the software engineering
manager, progress towards this goal should be assessed periodically. Progress should be
assessed on achievement of major project milestones (for example, completion of software
design architecture or completion of a software technical review), or upon completion of
an iterative development cycle that results in a product increment. Variances from software
requirements should be identified and appropriate actions should be taken.

As in the control process activity above, software configuration control and software configuration management
procedures should be followed, decisions documented and communicated to all relevant parties,
plans revisited and revised where necessary, and relevant data recorded.
Periodic performance reviews for project personnel can provide insights as to the likelihood
of adherence to plans and processes as well as possible areas of difficulty (for example, team
member conflicts). The various methods, tools, and techniques employed should be evaluated for
their effectiveness and appropriateness, and the process being used by the project should also be
systematically and periodically assessed for relevance, utility, and efficacy in the project context.
Where appropriate, changes should be made and managed.(Guide to the Software Engineering Body of Knowledge Version 3.0, 2004, capítulo 7 item 4: Review and Evaluation)

O projeto deve satisfazer as necessidades dos stakeholders, o principal stakeholder do Gestão Escolar é o diretor da escola o desenvolvimento vai estar focado nas suas necessidades e a priorização das features vai refletir essa característica. 

Em nosso processo (https://github.com/DSW-20171-Grupo3/GestaoEscolar/wiki/Processo) definimos que toda iteração passa por um estágio de validação. Essa validação deve ser feita junto ao diretor, e a implementação do caso de uso só termina quando é validada com o diretor. O mesmo deve utilizar o software e validar se atende as suas necessidades. Vale lembrar que os requisitos não funcionais são levados em consideração no desenvolvimento de cada caso de uso. 

Para verificar a eficiência da equipe e possíveis gargalos no desenvolvimento do software, utilizaremos a estiva velocity, que nos proporciona uma maior visão do desenvolvimento como um todo, e não apenas referentes a respectiva iteração. Podemos assim, acompanhar e verificar caso gargalos no desenvolvimento sejam encontrados e tomar as decisões cabíveis para remediar a situação.  


