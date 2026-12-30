
# Primeiro workflow — Teste de funcionamento

## 1. Identificação

| Propriedade | Descrição |
|---|---|
| Projeto | AtendeAI |
| Workflow | AtendeAI - 00 - Primeiro teste |
| Etapa | Preparação do ambiente |
| Status | Executado com sucesso |
| Tipo | Teste manual |

## 2. Objetivo

Construir e executar o primeiro workflow do projeto para compreender a estrutura básica de uma automação no n8n.

O exercício teve como objetivo conhecer os nodes, os gatilhos e a estrutura dos dados transferidos entre as etapas.

## 3. Estrutura do workflow

O fluxo foi composto por dois nodes:

1. Manual Trigger.
2. Edit Fields.

### 3.1 Manual Trigger

Responsável por iniciar manualmente a execução do workflow.

A execução é iniciada por meio do botão `Execute workflow`.

Esse gatilho foi escolhido por permitir testes sem depender de integrações externas.

### 3.2 Edit Fields

Responsável por criar e organizar os dados de um atendimento fictício.

Foram configuradas as seguintes propriedades:

| Campo | Valor |
|---|---|
| cliente | João Silva |
| telefone | 31999999999 |
| mensagem | gostaria de agendar um corte |
| origem | WhatsApp |

## 4. Fluxo de execução

```mermaid
flowchart TD
    A[Manual Trigger] --> B[Edit Fields]
    B --> C[Dados do atendimento]
```

O gatilho inicia a execução e o node Edit Fields produz um item contendo as informações configuradas.

## 5. Resultado obtido

A execução apresentou os seguintes dados:

```json
{
  "cliente": "João Silva",
  "telefone": "31999999999",
  "mensagem": "gostaria de agendar um corte",
  "origem": "WhatsApp"
}
```

A saída confirmou que o node conseguiu produzir os quatro campos corretamente.

## 6. Conceitos praticados

Durante o exercício foram trabalhados:

- Criação de um workflow.
- Configuração de um gatilho manual.
- Adição e conexão de nodes.
- Criação de propriedades com Edit Fields.
- Organização de dados em formato JSON.
- Execução e inspeção da saída do workflow.

## 7. Relação com o AtendeAI

O exercício simula uma etapa inicial do futuro atendimento automatizado.

Em uma integração real, as informações serão recebidas do WhatsApp, em vez de serem digitadas manualmente.

O fluxo deverá posteriormente identificar o cliente, interpretar a mensagem e encaminhar a solicitação para as operações adequadas.

## 8. Limitações do exercício

Este workflow é exclusivamente didático.

Ainda não existe:

- Integração com WhatsApp.
- Identificação real de clientes.
- Consulta ao PostgreSQL.
- Interpretação por inteligência artificial.
- Consulta de disponibilidade.
- Criação de agendamentos.

Essas funcionalidades serão implementadas progressivamente nas próximas etapas.

## 9. Conclusão

O primeiro workflow foi executado com sucesso, validando o funcionamento inicial do n8n e permitindo o primeiro contato prático com a construção de automações.
