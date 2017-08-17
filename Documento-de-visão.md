# Histórico de Revisão

|    Data    | Versão |                                         Modificação                                        |                Autor                |
|:----------:|:------:|:----------------------------------------------------------------------------------------:|:-----------------------------------:|
| 17/08/2017 |   1.0  | Criação do Documento| Ana Carolina Carvalho|

# Sumário

[1. Introdução](#1-introdução)

 >[1.1 Finalidade](#11-finalidade)

 >[1.2 Escopo](#12-escopo)

 >[1.3 Definições, Acrônimos e Abreviações](#13-definições,-acrônimos-e-abreviações)

 >[1.4 Referências](#14-referências)

 >[1.5 Visão Geral do Documento](#15-visão-geral-do-documento)

[2. Posicionamento](#2-posicionamento)

 >[2.1 Oportunidade de Negócios](#21-oportunidade-de-negócios)

 >[2.2 Descrição do problema](#22-descrição-do-problema)

 >[2.3 Sentença de Posição do Produto](#23-sentença-de-posição-do-produto)

[3. Partes Envolvidas](#3-partes-envolvidas)

 >[3.1 Demografia dos Mercados](#31-demografia-dos-mercados)

 >[3.2	Resumo dos Envolvidos](#32-resumo-dos-envolvidos)

 >[3.3	Resumo dos Usuários](#33-resumo-dos-usuários)

 >[3.4 Ambiente do Usuário](#34-ambiente-do-usuário)

>[3.5 Perfis dos envolvidos](#35-perfis-dos-envolvidos)

 >[3.6 Perfis dos Usuários](#36-perfis-dos-usuários)

 >[3.7	Principais Necessidades dos Usuários ou dos Envolvidos](#37-principais-necessidades-dos-usuários-ou-dos-envolvidos)

 >[3.8	Alternativas e Concorrência](#38-alternativas-e-concorrência)

[4. Descrição da Solução](#4-descrição-da-solução)

  >[4.1	Perspectiva do Produto](#41-perspectiva-do-produto)

 >[4.2	Resumo dos Recursos](#42-resumo-dos-recursos)

  >[4.3	Suposições e Dependências](#43-suposições-e-dependências)

[5. Recursos do Produto](#5-recursos-do-produto)

[6. Restrições do Projeto](#6-requisitos-funcionais)

[7. Intervalos de Qualidade](#7-restrições)

[8. Outros Requisitos do Sistema](#8-intervalos-de-qualidade)

 >[8.1 Requisitos de Implementação](#81-requisitos-de-implementação)

 >[8.2 Requisitos de Sistema](#82-requisitos-de-sistema)

 >[8.3 Requisitos de Design](#83-requisitos-de-design)

 >[8.4 Requisitos de Portabilidade](#84-requisitos-de-portabilidade)

 >[8.5 Requisitos de Confiança](#85-requisitos-de-confiança)

 >[8.6 Requisitos de Privacidade](#85-requisitos-de-privacidade)


***

# 1. Introdução

<p align="justify"> &emsp;&emsp;O documento de visão define o escopo de alto nível e o propósito do software a ser desenvolvido. Esse visa estabelecer as expectativas e reduzir os riscos do produto protegendo o cliente e os desenvolvedores do projeto.</p>

## 1.1 Finalidade

<p align="justify"> &emsp;&emsp;O documento presente tem, por finalidade, apresentar e estabelecer uma visão ampla sobre o aplicativo Lembrol de modo que deixe claro sua proposta, características e utilidade.</p>


## 1.2 Escopo

<p align="justify"> &emsp;&emsp; O Lembrol é um aplicativo que deve ajudar o seu usuário a lembrar suas atividades diárias ou excepcionais. De forma pessoal, o usuário possui um login e pode acessar de qualquer outro aparelho com o sistema Android conectado à internet. </p>

<p align="justify"> &emsp;&emsp;Sendo assim, esta aplicação dá suporte para o usuário não perder nenhuma tarefa.
 O mesmo pode criar Listas de tarefas e, para cada lista, é possível criar itens referentes a atividades ligadas àquela tarefa. Podendo, inclusive, marcar a tarefa como finalizada ou não. Com isso, elas aparecem separadas por essa marcação. </p>

## 1.4 Referências
><i>IBM Knowledge Center</i> - <b>Documento de Visão:</b> A estrutura de tópicos do documento de visão. Disponível em: <a href="https://www.ibm.com/support/knowledgecenter/pt-br/SSWMEQ_3.0.1/com.ibm.rational.rrm.help.doc/topics/r_vision_doc.htm" target="_blank">https://www.ibm.com/support/knowledgecenter/pt-br/SSWMEQ_3.0.1/com.ibm.rational.rrm.help.doc/topics/r_vision_doc.htm</a>. Acesso em: .17 mar. 2017;

## 1.5 Visão Geral do documento

<p align="justify"> &emsp;&emsp;Neste documento de visão estão descritos os detalhes do planejamento e construção do <i>software</i> proposto. O documento apresentará os motivos que levaram o desenvolvimento do aplicativo que dará apoio ao usuário, apresentando a problemática e as funções do produto.</p>


# 2. Posicionamento

## 2.2 Descrição do Problema

<table class="tg">
  <tr>
    <td class="tg-s6z2">O problema de</td>
    <td class="tg-031e">Múltiplas tarefas no decorrer do dia para lembrar e resolver</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Afeta</td>
    <td class="tg-031e">A perda de tempo do usuário e a não-conclusão de atividades do mesmo</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Cujo impacto é</td>
    <td class="tg-031e">A organização do tempo de tarefas do usuário</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Uma boa solução seria</td>
    <td class="tg-031e">A otimização do tempo e atividades</td>
  </tr>
</table>

## 2.3 Sentença de Posição do Produto

<table class="tg">
  <tr>
    <td class="tg-s6z2">Para</td>
    <td class="tg-031e">Qualquer usuário</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Que</td>
    <td class="tg-031e">Deseja organizar suas tarefas diárias </td>
  </tr>
  <tr>
    <td class="tg-s6z2">O Lembrol</td>
    <td class="tg-031e">É um aplicativo Android</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Que</td>
    <td class="tg-031e">Visa organizar as tarefas em listas                                                                                 </td>
  </tr>
  <tr>
    <td class="tg-s6z2">Nosso produto</td>
    <td class="tg-031e">Tem como objetivos concentrar todas as atividades diárias do usuário em listas de tarefas</td>
  </tr>

</table>

# 3. Descrições dos Envolvidos e dos Usuários

<p align="justify"> &emsp;&emsp;Os principais Envolvidos neste projeto serão por parte da equipe de desenvolvimento, programadores, gestores, monitores e clientes, sendo que esses não necessariamente irão ser usuários do aplicativo.</p>

<p align="justify"> &emsp;&emsp;Já os usuários que irão interagir não possui uma característica específica, qualquer pessoa pode usar.</p>

## 3.1 Resumo dos Envolvidos

| Nome 	| Descrição 	| Responsabilidades 	|
|-------------------------------------------------------	|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|------------------------------------------------------------------------------------------------------------------------------------------------	|
| Equipe de Desenvolvimento de <i>Software</i> 	| Ana Carolina Carvalho 	| Desenvolvimento do <i>Software</i> descrito no documento. 	|
| Cliente 	| Jera 	| Esclarecer as aplicações do <i>software</i>.  	|

## 3.3 Resumo dos Usuários

| 	Nome	|                            	Descrição                           	|                                                 	Responsabilidades                                                	|
|:-----------:|:----------------------------------------------------------------------:|:------------------------------------------------------------------------------------------------------------------------:|
|	Qualquer pessoa   | Aqueles que desejam organizar suas tarefas | Fazer cadastro, acessar e criar listas.   	|


## 3.4 Principais Necessidades dos Usuários e dos Envolvidos

<p align="justify"> &emsp;&emsp;Os usuários utilizarão a aplicação em seu celular com o sistema operacional <i>Android 4.0.3</i> ou superior enquanto necessitarem das informações contidas no <i>software</i>.</p>

### 3.5.2 Equipe de Desenvolvimento e Gestão

<table class="tg">
  <tr>
    <td class="tg-s6z2">Representantes</td>
    <td class="tg-031e">Ana Carolina Carvalho da Silva.</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Descriçao</td>
    <td class="tg-031e">Desenvolvimento do <i>Software</i>.</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Responsabilidades</td>
    <td class="tg-031e">Desenvolver e implantar o <i>software</i>.</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Critérios de Sucesso</td>
    <td class="tg-031e">Finalizar o desenvolvimento e realizar a entrega do aplicativo no tempo estipulado.</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Envolvimento</td>
    <td class="tg-031e">Alto.</td>
  </tr>
  <tr>
    <td class="tg-baqh">Problemas/Comentários</td>
    <td class="tg-yw4l">Desenvolver o <i>software</i> no tempo estabelecido pelo cliente. Inexperiência com a implementação do banco de dados usado no <i>software</i>.</td>
  </tr>
</table>

### 3.5.3. Cliente 

<table class="tg">
  <tr>
    <td class="tg-s6z2">Representantes</td>
    <td class="tg-031e">Jera.</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Descrição</td>
    <td class="tg-031e">Para processo seletivo da empresa de <i>software</i> Jera</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Responsabilidades</td>
    <td class="tg-031e">Designar os principais requisitos.</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Envolvimento</td>
    <td class="tg-031e">Alto.</td>
  </tr>
</table>                                                                   	
 	

## 3.7 Principais Necessidades dos Usuários ou dos Envolvidos

| Necessidade                                  	| Prioridade 	| Preocupação                                                                                                              	| Solução Proposta                                                                                    	| Solução Atual                          	|
|----------------------------------------------	|------------	|--------------------------------------------------------------------------------------------------------------------------	|-----------------------------------------------------------------------------------------------------	|----------------------------------------	|
| Automatizar e digitalizar listas de tarefas 	| Alta       	| Inacessibilidade ao aplicativo por parte de alguns usuários por não possuir um <i>smartphone</i> com Sistema Operacional <i>Android</i>. 	| Aplicação por meio de um dispositivo móvel	| Listas em agendas de papel.           	|


# 4. Descrição da Solução

## 4.1 Perspectiva do Produto

<p align="justify"> &emsp;&emsp;O aplicativo tem como objetivo ajudar o usuário a organizar suas atividades diárias em Listas de Tarefas através do Lembrol. </p>

# 5. Recursos do Produto

A aplicação Trezentos oferece as seguintes funcionalidades:

* Criar usuário;
* Criar logar no usuário criado;
* Criar Listas de Tarefas;
* Adicionar Tarefas nas Listas;
* Gerenciar as atividades em finalizadas ou não;
* Visualizar em ordem, as não finalizadas aparecem primeiro.

# 6. Requisitos Funcionais

| ID   | Descrição                                	| Prioridade    |
|------|------------------------------------------------|---------------|
| RF01 | Cadastrar usuário                       	| Alta   	| 
| RF02 | Realizar login                         	| Alta   	| 
| RF03 | Criar Listas                           	| Alta   	| 
| RF04 | Criar itens para as listas              	| Alta   	| 
| RF05 | Gerenciar os itens       	                | Alta   	| 
| RF06 | Definir ordem da lista em finalizado ou não	| Alta   	| 


# 7. Restrições
* Uso da Internet.
* Projeto deve ser finalizado até 17/08/2017.
* Conhecimento básico da língua Portuguesa, o projeto se encontra exclusivamente em português.

# 8. Intervalos de Qualidade

## 8.1 Requisitos de Implementação

<p align="justify"> &emsp;&emsp;Para a implementação do projeto em plataforma Android com a linguagem Java, será utilizado o modelo arquitetural <i>Model-View-Controller</i> (MVC), entretanto, foi usado apenas a <i>Model</i> e a <i>View</i>.</p>

## 8.2 Requisitos de Sistema 

<p align="justify"> &emsp;&emsp;Esta aplicação deverá ser acessada através de um dispositivo <i>mobile</i> em que o sistema operacional é o <i>Android API 15</i> ou versões superiores.</p>

## 8.3 Requisitos de Design

<p align="justify"> &emsp;&emsp;A composição deste <i>software</i> será feita de maneira a tornar sua utilização autoexplicativa e fácil, para acesso em tempo real, ou seja, atendendo todas as especificações de boas práticas referentes à experiência de usuário.</p>

## 8.4 Requisitos de Portabilidade

<p align="justify"> &emsp;&emsp;O sistema será, exclusivamente, para celulares com a plataforma <i>Android API 15</i> ou superiores, sendo disponibilizado na loja online <i>Google Play</i>.</p>

## 8.6  Requisitos de Privacidade

<p align="justify"> &emsp;&emsp;Informações pessoais não serão disponibilizadas para acesso público.</p>

