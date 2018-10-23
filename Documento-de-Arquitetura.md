<!-- Template de Documento de Arquitetura de Software versão em Markdown-->
Pontu
===================
Índice Analítico
----------------
* 1. [Introdução](#1-introdução)
    * 1.1 [Finalidade](#11-finalidade)
    * 1.2 [Escopo](#12-escopo)
    * 1.3 [Visão Geral](#13-visão-geral)
* 2. [Representação da Arquitetura](#2-representação-da-arquitetura)
* 3. [Metas e Restrições de Arquitetura](#3-metas-e-restrições-de-arquitetura)
* 4. [Visão de Casos de Uso](#4-visão-de-casos-de-uso)
    * 4.1 [Realizações de Casos de Uso](#41-realizações-de-casos-de-uso)
* 5. [Visão Lógica](#5-visão-lógica)
    * 5.1 [Visão Geral](#51-visão-geral)
    * 5.2 [Pacotes de Design Significativos do Ponto de Vista da Arquitetura](#52-pacotes-de-design-significativos-do-ponto-de-vista-da-arquitetura)
* 6. [Visão de Implantação](#6-visão-de-implantação)
* 7. [Visão de Implementação](#7-visão-de-implementação)
* 8. [Tamanho e Desempenho](#8-tamanho-e-desempenho)
* 9. [Qualidade](#9-qualidade)

Documento de Arquitetura de Software
------------------------------------

## 1. Introdução
### 1.1 Finalidade

Este documento apresenta uma visão geral abrangente da arquitetura do sistema e utiliza uma série de visões arquiteturais diferentes para ilustrar os diversos aspectos do sistema. Sua intenção é capturar e transmitir as decisões significativas do ponto de vista da arquitetura que foram tomadas em relação ao sistema.

### 1.2 Escopo

O Pontu tem como escopo o gerênciamento de ponto eletrônico empresárial.

### 1.3 Visão Geral

*Este documento está organizado em tópicos relacionados às visões arquiteturais.*

## 2. Representação da Arquitetura

O sistema PONTU é uma aplicação web que será desenvolvido tendo como base a arquitetura MVC: model, view e controller.

## 3. Metas e Restrições de Arquitetura

O sistema Pontu foi desenvolvido na linguagem de programação Java utilizando como principal framework o Spring Boot. Utiliza como padrão o MVC (Model-View-Controller) para uma separação das responsabilidades da aplicação e tem como principal impacto a segurança, pois o sistema trabalha com informações de ponto eletrônico que são sensíveis e exigem um maior cuidado com a proteção dos dados.

## 4. Visão de Casos de Uso

Os casos de uso que influenciarão diretamente na arquitetura do sistema são os que envolve as operações de CRUD em geral, e comunicação com o front end. Os mesmos estão listados abaixo.

4.1. Efetuar Login

4.2. Realizar Ponto

4.3. Cadastrar Funcionário

4.4. Editar Funcionário

4.5. Gerar Relatórios

4.6. Consultar Funcionário

4.7. Consultar Ponto

4.8. Editar Ponto

4.9. Incluir Ponto

4.10. Excluir Ponto

## 5. Visão Lógica

### 5.1 Visão Geral

A arquitetura MVC divide o software em 3 camadas que são: 

* Model: Essa camada é responsável por acessar o banco de dados recuperar os dados.
* View: Essa camada contém todas as view do projeto, as telas de apresentação, cadastro, relatórios, interface. 
* Controller: Essa camadas executa as funções: inclusão, exclusão, update, consulta.


### 5.2 Pacotes de Design Significativos do Ponto de Vista da Arquitetura

* com.br.pontu
* com.br.pontu.SQLQuery
* com.br.pontu.controller
* com.br.pontu.entity
* com.br.pontu.enums
* com.br.pontu.repositores
* com.br.pontu.services


## 6. Visão de Implantação

O sistema poderá ser utilizado de qualquer dispositivo  que tenha conexão com a internet. Computadores, tablets e smartphones, possibilitando assim uma diversidade maior para acessos acesso.

## 7. Visão de Implementação

A implementação do sistema exige um servidor de aplicações para expor a aplicação para os usuários e um banco de dados mysql para salvar as informações, além disso é necessário configurar um usuário administrador padrão para a criação dos outros usuários do sistema.


## 8. Tamanho e Desempenho

O software é compactado para um arquivo war que pode ser inserido dentro de um servlet container Java como Tomcat ou jetty.

## 9. Qualidade

* O software foi feito utilizando a arquitetura MVC para facilitar a manutenção do software com a separação das responsábilidades.
* Foi utilizado criptografia em sha-256 para aumentar a segurança.
* O software foi feito para cada usuário ter seu login para garantir a privacidade dos dados do usuário.