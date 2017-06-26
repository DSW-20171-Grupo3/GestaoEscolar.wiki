# Introdução

Este framework tem como intuito realizar registro de pontos de funcionários, independente do contexto da aplicação desenvolvida. 

 Este framework poderá ser utilizado em aplicações com cenários distintos, como por exemplo a utilização por uma empresa que registra a frequência de seus funcionários, para instituições de ensino, academias de ginasticas que desejam registrar a frequência dos seus alunos.

## Problema

Necessidade de ter usuários com níveis diferentes de acesso ao banco de dados da aplicação e geração de relatórios de forma eficiente.

## Resumo da Proposta

Aplicar o padrão Builder para criação de um usuário especifico. 
definir que os 3 tipos de usuário tenham diferentes níveis de acesso ao banco. 

Aplicar o padrão proxy a fim de gerar relátorios e realizar armazenamento em cache, para evitar uma sobrecarga desnecessária no servidor da aplicação
O padrão proxy também foi utilizado para gerar relatórios e armazenar em cache, diminuindo a sobrecarga do servidor da aplicação


