## Histórico de Revisões

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
|02/06/2017|1.0|Criação do documento|Anderson Silva|
|19/06/2017|1.0|Mudança de Escopo|Matheus Mello|

# Framework

## Contexto
O principal objetivo do framework desenvolvido é o registro de pontos, independente do contexto da aplicação desenvolvida. O framework deve ser geral para permitir o uso da aplicação em diversos cenários, como em uma empresa que registra o ponto de seus funcionários ou em uma escola que mantém o controle de seus alunos.  

## Framework
![Framework](https://preview.ibb.co/ifBoYQ/framework_1.png)

### Justificativa de uso do padrão
Foi aplicado o padrão Builder para criação de um usuário especifico. Foi definido que os 3 tipos de usuário tem diferentes níveis de  acesso ao banco. O padrão proxy também foi utilizado para gerar relatórios e armazenar em cache, diminuindo a sobrecarga do servidor.

### Hot Spots

Foi observado duas partes fundamentais da aplicação. 
A primeira parte de registro de usuários, usuários gerenciáveis, gerentes e administradores. Essa parte é fundamental, e no framework observa-se a interação como um HotSpot WhiteBox na classe UsuarioComum que deve ser extendida para criar os Usuarios que podem ser gerenciados.

O framework ainda conta com um HotSpot BlackBox para a criação de relatórios, no qual são especificados por meio de agregação os pontos que devem estar nos relatórios e toda a parte gráfica é feita pelo framework. 

### Cold Spots
A principal feature de registrar ponto, configura um frozen spot do framework.

## Observações

Podemos caracterizar o framework do Gestão Escolar como Grey Box. 
A primeira feature observada implementa herança e a segunda feature, implementa uma agregação. 

