# WindOS

Sistema web acadêmico desenvolvido para a apresentação integrada de disciplinas, com backend em **Java 17 + Spring Boot**, acesso a dados via **JDBC puro** com banco **H2** e frontend em **React + Vite**.

## Tecnologias Utilizadas

* **Backend:** Java 17, Spring Boot (porta `8081`), Maven e JDBC direto no banco H2 (`./data/windosdb`).
* **Frontend:** React, Vite (porta `5173`) e JavaScript/JSX.
* **Banco de Dados:** H2 Database (persistência em arquivo local, populado/inicializado pela aplicação).

## Funcionalidades Principais

* **Frontend (React + Vite):**
  * **Navegação por contexto:** telas organizadas por situação (login/cadastro, busca e visualização de perfil, ordens de serviço e consultas de peças).
  * **Formulário dinâmico no login e cadastro:** adaptação automática dos campos exibidos conforme o perfil selecionado (`GESTOR`, `TECNICO`, `ALMOXARIFE` ou `CLIENTE`).
  * **Interface adaptada por perfil:** após a autenticação, cada perfil visualiza apenas os menus, ações e listagens permitidos para a sua função (por exemplo, criação/edição/exclusão completa de OS para o gestor e ações de check-in/conclusão para o técnico).
  * **Persistência de sessão:** armazenamento da sessão ativa no navegador para manter o usuário autenticado mesmo ao recarregar a página.
  * **Integração assíncrona com a API:** consumo simultâneo das rotas REST de perfil, ordens de serviço e consultas SQL utilizando `fetch` e `Promise.all`.
* **Backend e CRUD de Ordens de Serviço (OS):**
  * **Autenticação e Perfis:** validação de e-mail, matrícula ou CNPJ e senha com carregamento de dados conforme o perfil.
  * **Create:** abertura de nova OS pelo perfil `GESTOR` (com controle transacional, vínculo com técnico e atualização de chamado quando aplicável).
  * **Read:** listagem de OS filtrada de acordo com o perfil autenticado.
  * **Update:** edição de dados pelo `GESTOR` (incluindo preenchimento automático de data de conclusão quando o status passa para `Concluída`) e ações de `Check-in / Em Execução` e `Concluir OS` pelo `TECNICO` vinculado.
  * **Delete:** remoção de OS pelo perfil `GESTOR` com limpeza de vínculos antes de excluir o registro principal.
* **Consultas SQL no Banco:**
  * Quantidade de unidades de peças por tipo nos status `Disponível` e `Reservada` (`/api/consultas/pecas-status`).
  * Ordens de serviço com soma do valor das peças superior a `50.000` usando `SUM`, `GROUP BY` e `HAVING` (`/api/consultas/os-valor-pecas`).
  * Técnico(s) com maior número de chamados usando `COUNT`, `GROUP BY`, `HAVING` e subconsulta com `MAX` (`/api/consultas/tecnicos-mais-chamados`).

## Como Executar o Projeto

### 1. Rodar o Backend (Spring Boot — porta 8081)

    cd windos/backend
    mvn spring-boot:run

### 2. Rodar o Frontend (React + Vite — porta 5173)

    cd windos/frontend
    npm install
    npm run dev

Depois de subir os dois serviços em dois terminais simultâneos, acesse no navegador:

* **Aplicação (Frontend):** `http://localhost:5173`
* **API (Backend):** `http://localhost:8081/api`
