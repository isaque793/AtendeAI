# AtendeAI — Requisitos do Sistema

## 1. Introdução

Este documento apresenta os requisitos funcionais e não funcionais do AtendeAI, estabelecendo as capacidades esperadas para a primeira versão da solução.

## 2. Requisitos funcionais

### RF01 — Recebimento de mensagens
O sistema deverá receber mensagens enviadas pelos clientes por meio do WhatsApp e iniciar o fluxo de atendimento automatizado.

### RF02 — Identificação do cliente
O sistema deverá identificar os clientes pelo número de telefone e permitir associar conversas e agendamentos ao respectivo contato.

### RF03 — Atendimento com inteligência artificial
O sistema deverá utilizar inteligência artificial para interpretar as mensagens e formular respostas contextualizadas.

### RF04 — Consulta de informações comerciais
O sistema deverá responder perguntas relacionadas a:
- Serviços oferecidos.
- Preços.
- Duração dos serviços.
- Horários de funcionamento.
- Endereço e informações gerais da barbearia.

As respostas deverão utilizar informações previamente cadastradas e confiáveis.

### RF05 — Consulta de disponibilidade
O sistema deverá consultar o Google Calendar para identificar horários disponíveis, considerando os compromissos existentes e as regras de funcionamento.

### RF06 — Criação de agendamentos
O sistema deverá permitir que o cliente solicite um agendamento, confirme os dados e registre o compromisso no Google Calendar.

### RF07 — Confirmação de agendamento
Após a criação bem-sucedida de um compromisso, o sistema deverá enviar uma mensagem de confirmação ao cliente.

### RF08 — Cancelamento de agendamentos
O sistema deverá permitir o cancelamento de compromissos existentes, mediante identificação e validação do agendamento.

### RF09 — Reagendamento
O sistema deverá permitir alterar um compromisso existente, consultando previamente a disponibilidade do novo horário.

### RF10 — Lembretes
O sistema deverá enviar lembretes automáticos aos clientes antes dos horários agendados.

### RF11 — Atendimento humano
O sistema deverá permitir encaminhar conversas para um responsável humano quando:
- O cliente solicitar atendimento humano.
- A inteligência artificial não conseguir resolver a solicitação.
- Ocorrer uma situação que exija intervenção manual.

### RF12 — Registro de eventos
O sistema deverá registrar eventos importantes, como recebimento de mensagens, criação de agendamentos, cancelamentos, erros e transferências para atendimento humano.

### RF13 — Seleção de profissional
O sistema deverá permitir que o cliente escolha um profissional específico para realizar o serviço desejado.

O sistema deverá apresentar os profissionais cadastrados e permitir que o cliente selecione sua preferência durante o atendimento.

### RF14 — Consulta de disponibilidade por profissional

O sistema deverá consultar a agenda geral da barbearia e identificar os compromissos associados a cada profissional.

A disponibilidade deverá considerar os horários de trabalho, os serviços habilitados e os compromissos já registrados para o profissional.

Quando o cliente não possuir preferência, o sistema deverá selecionar o primeiro profissional disponível para o horário solicitado.

### RF15 — Associação do agendamento ao profissional

Todo agendamento deverá ser registrado na agenda geral da barbearia, contendo a identificação do profissional responsável.

O sistema deverá conseguir distinguir os compromissos de cada profissional, mesmo que todos estejam armazenados no mesmo calendário.

### RF16 — Cadastro de profissionais
O sistema deverá manter informações dos profissionais da barbearia, incluindo:
- Nome.
- Serviços realizados.
- Horários de atendimento.
- Identificação da agenda correspondente.
- Situação cadastral (ativo ou inativo).

### RF16 - Quando o cliente não tiver preferência por profissional:
- O AtendeAI identifica o serviço solicitado.
- Consulta quais profissionais estão habilitados para realizá-lo.
- Consulta os compromissos na agenda geral.
- Verifica a disponibilidade dos profissionais considerando os horários já ocupados.
- Seleciona o primeiro profissional que tiver disponibilidade.
- Apresenta o horário ao cliente.
- Após a confirmação, registra o compromisso na agenda geral, identificando o profissional.

## 3. Requisitos não funcionais

### RNF01 — Segurança
Credenciais, tokens e chaves de API deverão ser armazenados de maneira segura, sem exposição no código-fonte ou no repositório público.

### RNF02 — Confiabilidade
O sistema deverá tratar falhas de comunicação com serviços externos e evitar informar ao cliente que uma operação foi concluída quando ela não tiver sido confirmada.

### RNF03 — Consistência dos agendamentos
O sistema deverá evitar reservas duplicadas e conflitos de horários, validando novamente a disponibilidade antes de confirmar uma reserva.

### RNF04 — Integridade das informações
A inteligência artificial não deverá inventar preços, horários, serviços ou disponibilidades. Quando não houver informação suficiente, deverá solicitar esclarecimentos ou encaminhar o atendimento.

### RNF05 — Manutenibilidade
Os fluxos de automação deverão ser organizados de maneira modular, facilitando alterações, manutenção e evolução.

### RNF06 — Observabilidade
O sistema deverá disponibilizar registros que permitam identificar falhas, acompanhar execuções e investigar problemas.

### RNF07 — Privacidade
O tratamento dos dados dos clientes deverá respeitar princípios de privacidade e proteção de dados, considerando a LGPD.

### RNF08 — Disponibilidade
As integrações deverão ser estruturadas para lidar com indisponibilidades temporárias de serviços externos, permitindo novas tentativas quando apropriado.

## 4. Regras gerais de negócio

1. Nenhum agendamento poderá ser confirmado sem validação da disponibilidade.
2. O compromisso somente será considerado criado após confirmação do Google Calendar.
3. O cliente deverá confirmar os dados antes da criação do agendamento.
4. O sistema não deverá criar dois compromissos conflitantes para o mesmo profissional.
5. Cancelamentos e reagendamentos deverão identificar corretamente o compromisso original.
6. Solicitações que não puderem ser resolvidas automaticamente deverão ser encaminhadas para atendimento humano.
7. Mensagens de confirmação deverão refletir o resultado real da operação.
8. O cliente poderá escolher um profissional específico ou optar por não ter preferência.
9. Somente profissionais habilitados para o serviço solicitado poderão ser apresentados como opções.
10. A disponibilidade deverá ser validada considerando o profissional selecionado.
11. Um profissional não poderá possuir dois agendamentos conflitantes.
12. O agendamento deverá armazenar a identificação do profissional responsável.

## 5. Limites da primeira versão

Para manter o desenvolvimento controlado, a primeira versão considerará:

- Uma única barbearia.
- Um calendário principal.
- Um conjunto inicial de serviços e preços cadastrados.
- Um número de WhatsApp de teste durante o desenvolvimento.
- Um fluxo de atendimento automatizado.
- Um responsável humano para receber transferências.
- Cadastro inicial de múltiplos profissionais.
- Uma agenda individual por profissional no Google Calendar.
- Serviços associados aos profissionais habilitados.

Funcionalidades como múltiplas unidades, múltiplos estabelecimentos, pagamentos online e gestão financeira não fazem parte do escopo inicial.

## 6. Critérios gerais de aceitação

A primeira versão será considerada funcional quando:

- Receber e responder mensagens pelo WhatsApp.
- Responder corretamente perguntas sobre a barbearia.
- Consultar horários reais no Google Calendar.
- Criar agendamentos sem conflitos.
- Confirmar, cancelar e reagendar compromissos.
- Enviar lembretes.
- Encaminhar situações específicas para atendimento humano.
- Registrar erros e eventos importantes.