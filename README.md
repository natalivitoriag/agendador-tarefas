# Módulo Agendador — Agendador de Tarefas

Microserviço responsável pelo gerenciamento e agendamento de tarefas, utilizando **Spring Boot** e **MongoDB**.

## Banco de Dados
- **MongoDB**.

## Modelo de Tarefa
- Campos principais: `NomeTarefa`, `Descrição`, `DataCriação`, `DataAgendamento`, `EmailUsuario`, `DataAlteração` e `Status` (`PENDENTE`, `NOTIFICADO`, `CANCELADO`).

## Segurança e Integração
- Configuração de **Security** reaproveitada e ajustada para integração com o **serviço de usuário**.
- Comunicação entre serviços com conceitos de chamadas síncronas/assíncronas e **OpenFeign**.

## Endpoints Implementados
- `POST` — Cadastrar tarefas.
- `GET` — Buscar tarefas por período/data.
- `GET` — Buscar tarefas por e-mail (usuário).
- `PUT` — Alterar dados da tarefa.
- `PATCH` — Alterar o status da tarefa.
- `DELETE` — Remover tarefa por ID.

## Organização do Repositório
- Esqueleto inicial em Spring com fluxo de branches (`master`/`main` e `develop`).
