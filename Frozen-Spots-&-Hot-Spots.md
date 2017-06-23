# Introdução

Foi observado duas partes fundamentais da aplicação. A primeira parte de registro de usuários, usuários gerenciáveis, gerentes e administradores. Essa parte é fundamental, e no framework observa-se a interação como um HotSpot WhiteBox na classe UsuarioComum que deve ser extendida para criar os Usuarios que podem ser gerenciados.

![](http://i.imgur.com/YK8pZlU.png)


Visão Geral do Framework com frozen e hotspot onde o circulo da cor preta nos apresenta a localização do hotspot e o circulo de cor azul clara o nosso frozem spot. 

### Padrões Gof Aplicados na construção do framework.

Problema|Solução
-----|------|
Evitar sobre carga no servidor|Proxy
Criação de usuários distintos|Builder

## Hot Spot

O padrão proxy também foi utilizado para gerar relatórios e armazenar em cache, diminuindo a sobrecarga do servidor.

O framework ainda conta com um HotSpot BlackBox para a criação de relatórios, no qual são especificados por meio de agregação os pontos que devem estar nos relatórios e toda a parte gráfica é feita pelo framework.

![](http://i.imgur.com/FO9DkiG.png)

## Frozen Spot

Foi aplicado o padrão Builder para criação de um usuário especifico. Foi definido que os 3 tipos de usuário tem diferentes níveis de acesso ao banco. 

A principal feature de registrar ponto, configura um frozen spot do framework.

![](http://i.imgur.com/fEixQvD.png)

### Classificação do framework

Podemos caracterizar o framework do Gestão Escolar como Grey Box.

### Features Implementadas: 

A primeira feature, implementa herança 

A Segunda feature, implementa uma agregação.

