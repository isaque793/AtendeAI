# AtendeAI — Visão Geral

## 1. Apresentação

O AtendeAI é um projeto de automação inteligente de atendimento e agendamento desenvolvido com foco em pequenos negócios.

A primeira aplicação será simulada em uma barbearia fictícia, permitindo desenvolver e demonstrar um sistema capaz de atender clientes pelo WhatsApp, responder dúvidas frequentes e administrar agendamentos de forma automatizada.

## 2. Problema identificado

Pequenos estabelecimentos frequentemente recebem solicitações de atendimento por WhatsApp, como:

- Consultas sobre serviços e preços.
- Perguntas sobre horários de funcionamento.
- Solicitações de agendamento.
- Confirmações e cancelamentos.
- Alterações de horários previamente agendados.

Quando essas atividades são realizadas manualmente, podem consumir tempo dos profissionais, gerar demora nas respostas e ocasionar conflitos de horários.

## 3. Objetivo geral

Desenvolver uma solução de atendimento automatizado que utilize inteligência artificial e integrações externas para facilitar a comunicação com clientes e o gerenciamento de agendamentos.

## 4. Objetivos específicos

- Integrar o sistema ao WhatsApp.
- Implementar atendimento automatizado utilizando inteligência artificial.
- Disponibilizar informações sobre serviços, preços e funcionamento.
- Consultar a disponibilidade real do calendário.
- Criar, confirmar, cancelar e reagendar compromissos.
- Enviar mensagens de confirmação e lembretes.
- Permitir transferência do atendimento para um responsável humano.
- Registrar informações e eventos importantes para auditoria e diagnóstico.

## 5. Cenário inicial

**Estabelecimento:** Barbearia fictícia.

**Canal de atendimento:** WhatsApp.

**Orquestração:** n8n.

**Inteligência artificial:** API da OpenAI.

**Gerenciamento de agenda:** Google Calendar.

**Infraestrutura inicial:** Docker Desktop em ambiente Windows.

## 6. Resultado esperado

Ao final do desenvolvimento, o projeto deverá apresentar um fluxo funcional de atendimento, capaz de compreender solicitações dos clientes, consultar informações confiáveis e executar operações de agendamento respeitando as regras de negócio.

O projeto também deverá possuir documentação técnica, registros das decisões arquiteturais, instruções de instalação e evidências de testes.

## 7. Escopo e evolução

A primeira versão será desenvolvida e testada em ambiente controlado. Integrações com serviços externos utilizarão ambientes de teste sempre que disponíveis.

A arquitetura deverá permitir futuras adaptações para outros segmentos comerciais, sem depender exclusivamente do cenário de barbearia.