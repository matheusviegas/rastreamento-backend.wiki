### 1. Introdução

Como tema do trabalho avaliativo desta disciplina, me propus a desenvolver um
sistema simples de rastreamento de pacotes de uma transportadora, onde o pacote vai
sofrendo mudanças de status e o cliente consegue acompanhar essas atualizações.

Este sistema foi dividido em 3 “subsistemas”, são eles:

* API: API consumida pelo front-end e pelo aplicativo
* Aplicação Web: Sistema onde a transportadora atualiza o status do pacote
* Mobile: Aplicativo utilizado pelo cliente para acompanhar a entrega do pacote

### 2. Funcionalidades

##### 2.1. API

As funcionalidades da API podem ser encontradas na documentação da API,
através do link: https://documenter.getpostman.com/view/7315777/S1ETSchL

##### 2.2. Aplicação Web (Front-end)

* Listar os pacotes cadastrados
* Cadastrar um novo pacote
* Deletar um pacote
* Cadastrar uma atualização de status de um pacote específico
* Deletar uma atualização de status de um pacote específico
* Consultar dados de um pacote específico

##### 2.3. Aplicação Mobile

* Acompanhar o andamento da entrega de um pacote específico
* Pacotes buscados ficam no histórico para fácil acesso posterior
* É possível apagar um pacote do histórico caso não seja mais relevante
* É possível atualizar o status do pacote fazendo a ação pull-down (puxando a tela
para baixo com o dedo) dentro da tela de detalhamento do pacote

### 3. Tecnologias Utilizadas

##### 3.1. API

* NodeJS com o framework Express
* MongoDB na nuvem da AWS utilizando o serviço Atlas

##### 3.2. Aplicação Web

* ReactJS

##### 3.3. Aplicação Mobile

* React Native

### 4. Entrega

##### 4.1. API

* Acesso: https://rastreamento-backend.herokuapp.com
* Código fonte: https://github.com/matheusviegas/rastreamento-backend
* Documentação: https://documenter.getpostman.com/view/7315777/S1ETSchL

##### 4.2. Aplicação Web

* Acesso: https://rastreamento-frontend.herokuapp.com
* Código fonte: https://github.com/matheusviegas/rastreamento-frontend

##### 4.3. Aplicação Mobile

* Acesso: https://play.google.com/store/apps/details?id=com.rastreamentoapp
* Código fonte: https://github.com/matheusviegas/rastreamento-mobile

### 5. Modelagem MongoDB

##### 5.1. Pacote
| Campo | Tipo | Descrição
|---|---|---|
| _id | String | Identificador do Pacote
| codigo | String | Código do pacote
| atualizacoes  | Array(String) | Lista dos ID's das atualizações
| createdAt | Timestamp | Data de criação do registro
| updatedAt | Timestamp | Data de atualização do registro


##### 5.2. Atualização
| Campo | Tipo | Descrição
|---|---|---|
| _id | String | Identificador da atualização de status
| local | String | Cidade onde o pacote se encontra
| tipo  | Array(String) | Descrição da atualização de status
| createdAt | Timestamp | Data de criação do registro
| updatedAt | Timestamp | Data de atualização do registro