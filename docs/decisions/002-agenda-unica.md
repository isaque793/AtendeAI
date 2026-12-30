# ADR 002 — Utilização de agenda única para a barbearia

## Contexto

O AtendeAI precisa gerenciar agendamentos de múltiplos profissionais, permitindo que os clientes escolham um profissional específico ou recebam automaticamente uma opção disponível.

Inicialmente, foi considerada a utilização de uma agenda individual para cada profissional.

## Decisão

Será utilizada uma única agenda geral no Google Calendar para armazenar todos os compromissos da barbearia.

Cada evento deverá conter a identificação do profissional responsável.

## Justificativa

- Centralização dos compromissos.
- Administração simplificada da agenda.
- Facilidade de visualização da ocupação geral da barbearia.
- Possibilidade de identificar a disponibilidade individual dos profissionais por meio dos dados dos eventos.

## Consequências técnicas

- O sistema deverá identificar o profissional associado a cada evento.
- A consulta de disponibilidade deverá considerar os compromissos individuais.
- A criação de eventos deverá registrar corretamente o profissional.
- Será necessário validar conflitos antes de confirmar novos agendamentos.

## Regra para clientes sem preferência

O sistema deverá oferecer o primeiro profissional disponível para o serviço e horário solicitados.

## Status

Aprovada para a primeira versão do AtendeAI.