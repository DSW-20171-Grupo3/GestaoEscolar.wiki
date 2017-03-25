## Histórico de Revisões

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
|21/03/2017|1.0|Criação do documento|João Pedro|

---

Projeto da disciplina de Desenho de Software do curso de Engenharia de Software da Universidade de Brasília

## 1. Visão Geral do Projeto

<p align="justify">O projeto consistirá em um sistema para a gestão de escolas públicas da rede estadual de educação do Distrito Federal cujo primeiro módulo a ser desenvolvido será um controle de assiduidade de alunos.</p>

## 2. Histórico

<p align="justify">Anteriormente, o controle de assiduidade dos alunos somente era realizado através dos diários de classe, que eram de papel e preenchidos à mão pelos professores. Eles eram recolhidos pela direção de cada após o término de cada turno e armazenados na própria escola. Desta forma, o acesso às informações sobre a frequência dos alunos deveria ser realizado através de uma consulta manual nos diários da turma daquele aluno.</p>

<p align="justify">A partir do ano de 2012, o Governo do Distrito Federal criou o DICEL (Diário de Classe Eletrônico) que era uma planilha de Excel com macros e cuja adesão por parte dos professores era opcional. Sendo assim, a direção da escola passou a ter informações sobre a assiduidade apenas questionando aos professores ou ao final de cada bimestre, quando os professores entregavam os diários fechados. Em alguns casos, a direção, quando questionada sobre a presença de algum aluno por um responsável, ao não conseguir entrar em contato com um professor, tinha que ligar para um colega de classe do aluno para saber se ele esteve presente.</p>

<p align="justify">Por conta destes problemas, as escolas se viram obrigadas a fazer o controle de assiduidade dos alunos por conta própria e acabaram por contratar empresas para implementar algum sistema para realizá-lo.</p>

## 3. O sistema atual

<p align="justify">Na escola utilizada como cliente, o controle de acesso é realizado através da identificação dos alunos matriculados por meio de uma carteira estudantil com uma cor específica de cada segmento. Contém em seu verso um código de barras gerado a partir do número de matrícula do aluno e que deve ser lido através de um leitor ótico instalado na portaria da escola. Desta forma, apenas os portadores da identificação têm acesso às dependências da escola.</p>

<p align="justify">No ato da leitura do código de barras, o software registra a data e o horário de entrada de cada aluno para consulta imediata ou futuros relatórios sobre a sua frequência de presença. Esses relatórios são importantes principalmente aos alunos de baixa renda que de famílias beneficiárias de bolsas governamentais cujo recebimento é condicionado ao compromisso dos filhos na escola.</p>

<p align="justify">As carteiras estudantis são recolhidas após a leitura do código de barras, separadas pelas cores de cada segmento e pela turma e entregues apenas no horário da saída de cada uma das turmas.</p>

<p align="justify">A empresa contratada pela escola-cliente também oferece um serviço extra de envio de SMS para o celular do responsável do aluno, avisando sobre o horário de entrada e de saída da escola. Para isso, o responsável interessado deve pagar uma taxa semestral de R$ 20,00.</p>

## 4. A solução proposta

<p align="justify">O sistema atual depende da contratação de uma empresa que mantém o sistema. As escolas não recebem verba específica do governo para o seu pagamento, apenas uma parte do valor é custeada com o valor pago pelos alunos para a emissão das carteiras estudantis. Por conta da incerteza do recebimento de verba ou de um possível aumento no valor do serviço pago, a escola tem a necessidade de ter um sistema próprio para garantir a continuidade do controle de frequência dos alunos.</p>

<p align="justify">O objetivo deste projeto é desenvolver um sistema de gestão escolar que conte com um módulo com as mesmas funcionalidades do sistema contratado pela escola e possivelmente desenvolver outros módulos a serem acoplados neste sistema.</p>