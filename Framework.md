## Histórico de Revisões

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
|02/06/2017|1.0|Criação do documento|Anderson Silva|

# Framework

## Contexto
Foi observado duas partes fundamentais da aplicação. 
A primeira parte de registro de pessoas no banco, alunos, responsáveis e funcionários. Essa parte é fundamental, e deve constar no framework, só podemos registrar presença de alunos cadastrados.

E a principal feature de registra presença dos alunos, que depende fortemente da anterior.    

## Feature de Criação do Usuário
![Usuário](http://imgur.com/fTrDuyf.png)

### Justificativa de uso do padrão
Foi aplicado o padrão Factory Method para criar o usuário especifico. Foi definido que os 3 tipos de usuários são os alunos, pais e funcionários sendo que podem ser professores, diretor da escola e assistente social.
Cada um com diferentes níveis de  acesso ao banco.

### Hot Spots
Cada escola pode possuir particularidades diferentes sobre seus alunos ou usuário, por exemplo. 
Logo o framework deve deixar o desenvolvedor especificar essa parte. As classes que herdam de usuário devem poder ser editáveis.

### Cold Spots
A criação dessas classes é realizado pela classe ConcreteCreator que é imutável.

## Feature de Registro de Presença
![Registra](http://imgur.com/JB8qrg4.png)

### Justificativa de uso do padrão
O padrão iterator oferece uma maneira eficiente para percorrer os elementos de uma coleção, sem que a estrutura interna seja exposta. Usamos o padrão para efetuar a chamada, estamos percorrendo todos os alunos e atualizando seu status. O padrão oferece uma maneira segura e prática de realizar essa ação. 

### Hot Spots
A parte customizável dessa feature são as classes (turmas), o desenvolvedor tem a liberdade de especificar como quiser as turmas.

### Cold Spots
A parte que o framework deve "engessar" é o acesso aos alunos, deixando essa camada para o framework podemos garantir um nível maior de segurança, evitando possíveis erros do desenvolvedor e encapsulando os dados.  
 
## Observações

Foi separado para fins de abstração, mas esses diagramas fazem parte de um todo, e não devem ser separados. 

Podemos caracterizar o framework do Gestão Escolar como Grey Box. 
A primeira feature observada implementa herança e a segunda feature, implementa uma composição. 

