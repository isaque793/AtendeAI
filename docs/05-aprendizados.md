
# Aprendizados técnicos

Este documento reúne os conhecimentos adquiridos durante o desenvolvimento do AtendeAI, relacionando os conceitos estudados com as atividades práticas realizadas.

## Etapa 01 — Preparação do ambiente

### 1. Docker

O Docker permite executar aplicações em contêineres isolados, utilizando imagens como base.

Conceitos aprendidos:

- **Imagem:** pacote que contém os elementos necessários para executar uma aplicação.
- **Contêiner:** instância executável de uma imagem.
- **Docker Engine:** responsável por executar e gerenciar os contêineres.
- **Docker Compose:** permite definir e administrar múltiplos serviços por meio de um arquivo YAML.
- **Volumes:** permitem persistir dados mesmo quando os contêineres são recriados.
- **Portas:** permitem disponibilizar serviços dos contêineres para acesso externo.

Aplicação no projeto:

O PostgreSQL e o n8n foram configurados como serviços independentes, administrados pelo Docker Compose.

### 2. Comunicação entre contêineres

Os serviços definidos no mesmo projeto Docker Compose podem se comunicar utilizando os nomes dos serviços.

No AtendeAI, o n8n acessa o PostgreSQL utilizando:

- Host: `postgres`
- Porta: `5432`

A porta `5433` é utilizada somente para o acesso ao PostgreSQL pelo Windows.

### 3. Variáveis de ambiente

Variáveis de ambiente permitem configurar aplicações sem inserir diretamente informações sensíveis nos arquivos de configuração.

No projeto, são utilizadas para configurar:

- Usuário do PostgreSQL.
- Senha do PostgreSQL.
- Nome do banco.
- Chave de criptografia do n8n.
- Configurações de endereço e fuso horário.

### 4. Persistência de dados

Aprendemos que os dados de um contêiner não devem depender exclusivamente do seu sistema de arquivos interno.

Foram utilizados volumes Docker para preservar os dados do PostgreSQL e as configurações do n8n.

### 5. Diagnóstico de portas

Durante a inicialização, identificamos conflitos nas portas 5432 e 5678.

Utilizamos ferramentas do PowerShell para investigar processos e conexões:

```powershell
Get-NetTCPConnection -LocalPort 5432 -State Listen
```

O problema da porta 5432 foi associado a uma instalação local do PostgreSQL.

A solução foi alterar a porta externa do contêiner, preservando a comunicação interna.

### 6. Diagnóstico do Docker Engine

Aprendemos a diferenciar o funcionamento do Docker Client e do Docker Engine.

O comando:

```powershell
docker version
```

permite verificar informações do cliente e do servidor Docker.

Durante uma falha de comunicação, identificamos que o cliente respondia, mas as informações do servidor não eram retornadas.

A reinicialização controlada do Docker Desktop recuperou a comunicação sem remover os volumes.

## Etapa 02 — Fundamentos do n8n

### 1. Workflows

Um workflow representa um fluxo de automação composto por etapas conectadas.

Cada etapa executa uma responsabilidade específica.

### 2. Nodes

Nodes são componentes individuais de um workflow.

Podem iniciar execuções, transformar dados, consultar serviços externos, executar códigos e realizar outras operações.

### 3. Triggers

Triggers são nodes responsáveis por iniciar a execução de um workflow.

No primeiro exercício, foi utilizado o gatilho manual, que permite iniciar o fluxo por meio do botão de execução.

### 4. Edit Fields

O node Edit Fields permite criar, modificar e organizar propriedades dos dados utilizados no workflow.

Foi utilizado para construir um exemplo de dados de atendimento.

### 5. JSON

JSON é um formato estruturado utilizado para representar e transportar informações.

No primeiro workflow, foram criadas as seguintes propriedades:

```json
{
  "cliente": "João Silva",
  "telefone": "31999999999",
  "mensagem": "gostaria de agendar um corte",
  "origem": "WhatsApp"
}
```

### 6. Expressions

Expressions permitem acessar e utilizar valores dinamicamente durante a execução de um workflow.

Exemplo:

```javascript
{{ $json.cliente }}
```

Esse recurso será estudado e aplicado nas próximas etapas.

## Evolução dos conhecimentos

Este documento será atualizado continuamente, registrando novos conceitos, decisões, implementações, dificuldades e soluções encontradas durante o desenvolvimento.
