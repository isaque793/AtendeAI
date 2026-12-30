# Arquitetura Técnica — AtendeAI

## 1. Visão geral

O AtendeAI é uma solução de automação inteligente de atendimento e agendamento para pequenos negócios, tendo como cenário inicial uma barbearia fictícia.

A arquitetura foi planejada para integrar comunicação via WhatsApp, interpretação de mensagens por inteligência artificial, gerenciamento de agendamentos, persistência de dados e integração com calendário externo.

A solução utilizará uma arquitetura baseada em serviços integrados, com o n8n atuando como orquestrador dos fluxos de automação.

### 1.1 Objetivos arquiteturais

- Automatizar o atendimento inicial dos clientes.
- Interpretar solicitações utilizando inteligência artificial.
- Consultar e gerenciar agendamentos.
- Controlar a disponibilidade individual dos profissionais.
- Manter os dados operacionais organizados e persistidos.
- Integrar os agendamentos ao Google Calendar.
- Permitir transferência do atendimento para um responsável humano.
- Facilitar manutenção, evolução e reutilização da solução em outros negócios.

## 2. Tecnologias utilizadas

| Tecnologia | Responsabilidade |
|---|---|
| WhatsApp Cloud API | Comunicação com os clientes |
| n8n | Orquestração dos workflows e integrações |
| OpenAI API | Interpretação de mensagens e geração de respostas |
| PostgreSQL | Persistência dos dados operacionais |
| Google Calendar API | Integração com a agenda geral da barbearia |
| Docker | Execução e isolamento dos serviços |

## 3. Arquitetura lógica

O WhatsApp será o canal de entrada e saída das mensagens. As solicitações recebidas serão encaminhadas ao n8n, responsável por coordenar as operações necessárias.

A OpenAI será utilizada para interpretar a intenção do cliente e extrair informações relevantes. As operações críticas, como verificar disponibilidade e criar agendamentos, serão executadas por fluxos controlados, com validações próprias.

O PostgreSQL armazenará os dados estruturados do sistema. O Google Calendar será integrado para apresentar e sincronizar os compromissos da barbearia.

### 3.1 Diagrama da arquitetura

```mermaid
flowchart TD
    A[Cliente] <-->|Mensagens| B[WhatsApp Cloud API]
    B <-->|Webhook e envio de mensagens| C[n8n - Orquestrador]

    C <-->|Interpretação de intenções| D[OpenAI API]
    C <-->|Leitura e gravação| E[(PostgreSQL)]
    C <-->|Consulta e sincronização| F[Google Calendar API]

    E --- G[Clientes]
    E --- H[Profissionais]
    E --- I[Serviços]
    E --- J[Agendamentos]
    E --- K[Horários de trabalho]

    C --> L[Atendimento humano]
```

## 4. Responsabilidades dos componentes

### 4.1 WhatsApp Cloud API

Será responsável pela comunicação entre clientes e AtendeAI.

Responsabilidades:

- Receber mensagens dos clientes.
- Encaminhar notificações ao webhook do n8n.
- Enviar respostas automáticas.
- Enviar confirmações e lembretes.
- Permitir que o atendimento seja transferido para um responsável humano.

### 4.2 n8n

Será o componente central de orquestração.

Responsabilidades:

- Receber e processar eventos do WhatsApp.
- Organizar os fluxos de atendimento.
- Consultar e atualizar informações no PostgreSQL.
- Integrar a OpenAI API.
- Executar operações na Google Calendar API.
- Controlar os fluxos de agendamento, cancelamento e reagendamento.
- Tratar falhas e registrar informações operacionais.

A lógica de negócio deverá permanecer em fluxos controlados, evitando que a IA tenha autonomia irrestrita para executar operações.

### 4.3 OpenAI API

Será responsável pelo processamento inteligente das mensagens.

Responsabilidades:

- Identificar a intenção do cliente.
- Extrair informações relevantes das mensagens.
- Interpretar solicitações de agendamento.
- Identificar dúvidas sobre serviços e funcionamento.
- Elaborar respostas em linguagem natural.
- Solicitar informações adicionais quando necessário.

A IA não deverá determinar sozinha se um horário está disponível ou confirmar um agendamento sem que os fluxos responsáveis validem a operação.

### 4.4 PostgreSQL

Será o banco de dados relacional oficial do AtendeAI.

Responsabilidades:

- Armazenar informações dos clientes.
- Armazenar profissionais e seus serviços.
- Registrar horários de trabalho.
- Armazenar agendamentos e seus estados.
- Manter referências dos eventos do Google Calendar.
- Controlar operações que exigem consistência.
- Apoiar a prevenção de reservas duplicadas.
- Armazenar informações de controle das conversas.

O banco será executado em um contêiner Docker durante o desenvolvimento.

### 4.5 Google Calendar API

Será responsável pela integração com a agenda geral da barbearia.

Responsabilidades:

- Criar eventos de agendamento.
- Consultar eventos existentes.
- Atualizar compromissos.
- Cancelar eventos.
- Disponibilizar uma visualização centralizada dos compromissos.

Será utilizada uma única agenda geral, compartilhada pelos profissionais.

Cada evento deverá conter informações suficientes para identificar o profissional responsável, o cliente e o serviço.

## 5. Fluxo de atendimento

O fluxo principal de atendimento seguirá as seguintes etapas:

1. O cliente envia uma mensagem pelo WhatsApp.
2. A WhatsApp Cloud API encaminha o evento ao webhook do n8n.
3. O n8n normaliza os dados recebidos e identifica o remetente.
4. O sistema verifica se a mensagem já foi processada, evitando duplicidade.
5. O cliente é identificado pelo telefone no PostgreSQL.
6. A OpenAI interpreta a mensagem e identifica a intenção.
7. O n8n direciona a solicitação ao fluxo correspondente.
8. O fluxo consulta os dados necessários no banco ou em serviços externos.
9. A resposta é enviada ao cliente pelo WhatsApp.

### 5.1 Identificação de intenções

As intenções iniciais previstas são:

- Consultar informações sobre serviços.
- Consultar preços e duração.
- Consultar disponibilidade.
- Realizar agendamento.
- Cancelar agendamento.
- Reagendar compromisso.
- Falar com um atendente.

Quando a mensagem não puder ser interpretada com segurança, o sistema deverá solicitar esclarecimentos ou encaminhar o atendimento para uma pessoa.

## 6. Fluxo de agendamento

O agendamento deverá seguir um processo controlado, garantindo que as informações necessárias estejam disponíveis antes da criação do compromisso.

### 6.1 Etapas

1. Identificar o serviço desejado.
2. Consultar a duração e o preço do serviço.
3. Identificar se o cliente possui preferência por profissional.
4. Consultar os profissionais habilitados para realizar o serviço.
5. Consultar seus horários de trabalho e compromissos.
6. Identificar horários compatíveis com a solicitação.
7. Selecionar o profissional conforme a preferência do cliente.
8. Caso não exista preferência, oferecer o primeiro profissional com disponibilidade compatível.
9. Apresentar a opção ao cliente.
10. Aguardar confirmação.
11. Validar novamente a disponibilidade.
12. Registrar o agendamento no PostgreSQL.
13. Criar o evento correspondente no Google Calendar.
14. Registrar o identificador do evento no banco.
15. Enviar a confirmação ao cliente.

A confirmação ao cliente somente deverá ocorrer depois que o sistema confirmar a conclusão das operações necessárias.

### 6.2 Seleção automática de profissional

Quando o cliente não indicar preferência, o sistema deverá:

- Consultar os profissionais ativos.
- Identificar aqueles habilitados para o serviço.
- Verificar os horários de trabalho.
- Consultar os compromissos de cada profissional.
- Selecionar o primeiro profissional com disponibilidade compatível.

A ordem de seleção deverá ser definida de maneira consistente, evitando resultados imprevisíveis.

## 7. Gerenciamento da agenda geral

A barbearia utilizará uma única agenda no Google Calendar.

Os eventos deverão conter dados estruturados que permitam identificar o profissional responsável.

Informações previstas:

- Identificador do agendamento.
- Identificador do profissional.
- Identificador do cliente.
- Serviço contratado.
- Horário inicial.
- Horário final.
- Estado do compromisso.

### 7.1 Disponibilidade individual

Uma consulta de disponibilidade geral do Google Calendar não é suficiente para identificar qual profissional está ocupado.

Por esse motivo, o sistema deverá consultar os eventos e analisar o profissional associado a cada compromisso.

A disponibilidade será calculada considerando:

- Horários de trabalho do profissional.
- Duração do serviço.
- Compromissos existentes.
- Bloqueios e exceções de horário.
- Estado dos agendamentos.

### 7.2 Prevenção de conflitos

Apenas consultar a agenda antes de criar um evento não garante que o horário continuará disponível.

Duas solicitações simultâneas poderiam tentar reservar o mesmo profissional no mesmo intervalo.

O PostgreSQL deverá apoiar o controle de concorrência, utilizando transações e mecanismos de prevenção de sobreposição de agendamentos.

A implementação deverá garantir que um profissional não possua dois agendamentos ativos conflitantes.

## 8. Fluxos de cancelamento e reagendamento

### 8.1 Cancelamento

1. Identificar o cliente.
2. Consultar seus agendamentos.
3. Identificar o compromisso solicitado.
4. Confirmar qual agendamento será cancelado.
5. Atualizar seu estado no PostgreSQL.
6. Atualizar ou remover o evento correspondente no Google Calendar.
7. Informar o resultado ao cliente.

### 8.2 Reagendamento

1. Identificar o agendamento existente.
2. Confirmar a nova data ou horário desejado.
3. Verificar a disponibilidade do profissional.
4. Validar a nova reserva.
5. Atualizar os dados do agendamento.
6. Atualizar o evento correspondente no Google Calendar.
7. Confirmar a alteração ao cliente.

As operações deverão possuir tratamento de falhas para evitar divergências entre o banco e o calendário.

## 9. Estrutura inicial de dados

A modelagem inicial do banco deverá considerar as seguintes entidades:

| Entidade | Finalidade |
|---|---|
| clients | Cadastro dos clientes |
| professionals | Cadastro dos profissionais |
| services | Serviços oferecidos |
| professional_services | Serviços que cada profissional realiza |
| professional_working_hours | Horários de trabalho |
| appointments | Agendamentos |
| conversations | Controle das conversas |
| messages | Registro de mensagens relevantes |
| automation_logs | Registro de operações e falhas |

Os relacionamentos e campos definitivos serão detalhados na etapa de modelagem do banco de dados.

## 10. Tratamento de erros e confiabilidade

O sistema deverá prever falhas de comunicação e integração.

Exemplos:

- Indisponibilidade da OpenAI API.
- Falha ao receber ou enviar mensagens.
- Falha de conexão com PostgreSQL.
- Indisponibilidade do Google Calendar.
- Erros durante a criação de agendamentos.
- Recebimento duplicado de notificações.
- Falhas de sincronização entre banco e calendário.

Estratégias previstas:

- Registro de erros e operações relevantes.
- Controle de mensagens duplicadas.
- Validação de dados antes das operações.
- Retentativas controladas para falhas temporárias.
- Identificação de operações pendentes de sincronização.
- Encaminhamento para atendimento humano quando necessário.

Operações externas não deverão ser repetidas indiscriminadamente, especialmente quando puderem criar eventos duplicados.

## 11. Segurança e proteção de dados

A arquitetura deverá considerar:

- Proteção das credenciais de integração.
- Uso de variáveis de ambiente.
- Restrição de acesso ao banco de dados.
- Proteção dos endpoints de webhook.
- Controle de permissões nas integrações.
- Armazenamento apenas dos dados necessários.
- Cuidados com informações pessoais conforme a LGPD.
- Não exposição de chaves de API no repositório.

Os arquivos contendo credenciais reais não deverão ser versionados no Git.

## 12. Ambiente de desenvolvimento

O ambiente inicial será executado localmente utilizando Docker.

Serviços previstos:

- n8n.
- PostgreSQL.

As integrações com WhatsApp Cloud API, OpenAI e Google Calendar serão configuradas por meio de credenciais e variáveis de ambiente.

Os dados do PostgreSQL deverão utilizar volume persistente para evitar perda após a recriação do contêiner.

## 13. Evolução da arquitetura

A arquitetura deverá permitir futuras melhorias, como:

- Painel administrativo.
- Cadastro e gerenciamento de múltiplas unidades.
- Relatórios de atendimento e agendamentos.
- Integração com pagamentos.
- Lembretes automáticos.
- Personalização da automação para outros segmentos.
- Monitoramento mais avançado dos workflows.

## 14. Considerações finais

A arquitetura proposta busca equilibrar simplicidade inicial, confiabilidade e possibilidade de evolução.

O n8n será responsável pela orquestração das operações, a OpenAI pela interpretação das mensagens, o PostgreSQL pela persistência e consistência dos dados, e o Google Calendar pela visualização e integração dos compromissos.

A implementação será realizada progressivamente, validando cada componente e registrando as decisões técnicas ao longo do desenvolvimento.