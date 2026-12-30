# ADR 003 — Adoção do PostgreSQL

## Status
Aprovada.

## Contexto
O AtendeAI precisa armazenar informações estruturadas sobre clientes, profissionais, serviços, horários de trabalho e agendamentos.

Também é necessário manter consistência entre as operações realizadas pelo sistema e os compromissos registrados no Google Calendar.

## Decisão
O PostgreSQL será adotado como sistema gerenciador de banco de dados relacional do AtendeAI.

O banco será executado localmente por meio do Docker durante o desenvolvimento.

## Responsabilidades
O PostgreSQL será utilizado para:

- Armazenar clientes e seus contatos.
- Cadastrar profissionais e seus serviços.
- Registrar horários de trabalho.
- Armazenar agendamentos e seus estados.
- Manter identificadores dos eventos correspondentes no Google Calendar.
- Apoiar o controle de concorrência e a prevenção de reservas duplicadas.
- Registrar informações operacionais necessárias ao funcionamento do sistema.

## Integração com o Google Calendar
O Google Calendar continuará sendo utilizado como agenda geral e interface de visualização dos compromissos.

Cada agendamento deverá identificar o profissional responsável e possuir uma referência ao evento correspondente no calendário.

A integração deverá tratar falhas de sincronização, evitando considerar uma operação concluída sem confirmação.

## Justificativa
A adoção do PostgreSQL oferece:

- Persistência estruturada dos dados.
- Relacionamentos entre entidades.
- Integridade referencial.
- Transações para operações críticas.
- Recursos para controle de concorrência.
- Possibilidade de evolução da aplicação.

## Consequências
- Será necessário configurar e manter um serviço PostgreSQL.
- As credenciais de conexão deverão ser protegidas.
- A estrutura das tabelas deverá ser versionada.
- Será necessário implementar mecanismos de sincronização com o Google Calendar.

## Tecnologias relacionadas
- PostgreSQL
- Docker
- Docker Compose
- n8n

## Decisão final
PostgreSQL aprovado como banco de dados do AtendeAI.