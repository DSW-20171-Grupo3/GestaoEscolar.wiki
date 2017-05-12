# Especificação de cenários
| Data  |Versão| Descrição | Autor |
| ------------- | ------------- | ------------- | ------------- | 
| 12/05/2017 | 1.0 | Criação do documento | Rudmar Rodrigues |

**************
## Cenário 001
**************
**Título:** Registrar presença.  
**Objetivo:** Atualizar o status de presença de um aluno.  
**Contexto:** Aluno chega na instituição de ensino.  
**Atores:** Usuário.  
**Recursos:** Carteirinha de estudante.  
**Episódios:** O usuário confirma a identidade de aluno conforme foto na carteirinha, caso a confirmação seja positiva, ele atualiza o status de presença do aluno para "PRESENÇA".  

**************
## Cenário 002
**************
**Título:** Registrar falta.  
**Objetivo:** Atualizar o status de presença de um aluno ausente.  
**Contexto:** Aluno não compareceu a instituição de ensino.  
**Atores:** Usuário.  
**Recursos:** --  
**Episódios:** O usuário, depois do horário de fechamento dos portões da instituição atualiza o status de todos os alunos que não entregaram a carteirinha para "FALTA".  

**************
## Cenário 003
**************
**Título:** Gerar relatório.  
**Objetivo:** Ter as informações de faltas e presenças de um determinado aluno de maneira mais amigável.  
**Contexto:** Escolhido um aluno para gerar relatório a respeito.  
**Atores:** Gestor ou Orientador.  
**Recursos:** --  
**Episódios:** Definido o aluno, deve-se haver a opção de gerar um relatório com todas as suas faltas e presenças e informações básicas do aluno. _Restrições_ O usuário deve estar logado e ter um uma relação de vínculo com o aluno.  

**************
## Cenário 004
**************
**Título:** Manter aluno.  
**Objetivo:** Atualizar o BD para manter o sistema em dia quanto aos alunos.  
**Contexto:** Gestor deseja remover, atualizar, adicionar ou modificar um aluno.  
**Atores:** Gestor.  
**Recursos:** --  
**Episódios:** Gestor deseja adicionar um novo aluno, excluir um antigo ou atualizar informações de um já existente.  

**************
## Cenário 005
**************
**Título:** Manter usuário.  
**Objetivo:** Atualizar o BD para manter o sistema em dia quanto aos autorizados a utilizar o sistema.  
**Contexto:** Gestor deseja remover, atualizar, adicionar ou modificar um usuário.  
**Atores:** Gestor.  
**Recursos:** --  
**Episódios:** Gestor deseja adicionar um novo usuário, excluir um antigo ou atualizar informações de um já existente.  