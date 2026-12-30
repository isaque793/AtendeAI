
# Configuração do ambiente de desenvolvimento

## 1. Objetivo

Documentar a preparação do ambiente local utilizado no desenvolvimento do AtendeAI, incluindo ferramentas, infraestrutura, configurações e validações realizadas.

## 2. Sistema e ferramentas

Ambiente configurado em Windows, utilizando PowerShell.

| Ferramenta | Versão |
|---|---|
| Node.js | v24.13.0 |
| npm | v11.6.2 |
| Git | 2.47.1.windows.2 |
| Docker Desktop | 4.103.0 |
| Docker Engine | 29.10.2 |
| Docker Compose | v5.8.1 |
| PostgreSQL | 18 |
| n8n | 3.7.7 |

A virtualização de hardware está habilitada e o Docker Desktop utiliza WSL 2.

## 3. Validação inicial do Docker

Foi executado:

```powershell
docker run hello-world
```

O Docker baixou a imagem, criou o contêiner e executou o programa de teste.

A mensagem `Hello from Docker!` confirmou o funcionamento inicial do ambiente.

## 4. Infraestrutura com Docker Compose

O ambiente foi organizado com dois serviços principais:

### PostgreSQL

- Imagem: `postgres:18`.
- Contêiner: `atendeai-postgres`.
- Banco de dados: `atendeai`.
- Usuário e senha definidos por variáveis de ambiente.
- Volume persistente: `postgres_data`.
- Porta interna: `5432`.
- Porta disponibilizada no Windows: `5433`.
- Acesso externo restrito ao endereço local.

### n8n

- Imagem: `docker.n8n.io/n8nio/n8n:3.7.7`.
- Contêiner: `atendeai-n8n`.
- Porta interna: `5678`.
- Porta disponibilizada no Windows: `5679`.
- Banco de dados utilizado: PostgreSQL.
- Volume persistente: `n8n_data`.

O n8n é acessado localmente por:

`http://localhost:5679`

O PostgreSQL é acessível pelo computador na porta `5433`. Entre os contêineres, a comunicação utiliza o nome do serviço `postgres` e a porta interna `5432`.

### Persistência

Foram configurados volumes Docker para preservar os dados dos serviços:

- `postgres_data`: dados do PostgreSQL.
- `n8n_data`: dados e configurações persistentes do n8n.

Os volumes são independentes do ciclo de vida dos contêineres.

## 5. Problemas encontrados e soluções

### 5.1 Conflito na porta 5432

Na primeira inicialização, o Docker não conseguiu disponibilizar a porta `5432`.

A investigação com `Get-NetTCPConnection` identificou um processo `postgres` já utilizando essa porta no Windows.

**Solução:** alterar a publicação da porta do PostgreSQL para:

`127.0.0.1:5433:5432`

Dessa forma, a porta externa passou a ser `5433`, mantendo a porta interna do contêiner em `5432`.

### 5.2 Conflito na porta 5678

O n8n também apresentou erro ao tentar disponibilizar a porta `5678`.

Após as verificações, optou-se por utilizar outra porta externa.

**Solução:**

`127.0.0.1:5679:5678`

O acesso ao n8n passou a ser realizado pela porta `5679`.

### 5.3 Falta de resposta do Docker Engine

Durante os testes de inicialização, os comandos Docker deixaram de responder normalmente, embora o Docker Desktop apresentasse o estado `Engine running`.

A comunicação foi recuperada após encerrar e abrir novamente o Docker Desktop.

Após a recuperação, os contêineres e volumes existentes foram preservados.

### 5.4 Inicialização do n8n

Após a correção das portas, os dois serviços iniciaram corretamente.

A validação apresentou:

- PostgreSQL: `healthy`.
- n8n: `running`.

Os logs do n8n confirmaram a inicialização do editor.

## 6. Validações realizadas

Comandos utilizados:

```powershell
docker version
docker compose config
docker compose up -d
docker compose ps
docker compose logs --tail=100 n8n
docker ps -a
```

O comando `docker compose ps` confirmou os dois contêineres ativos.

O PostgreSQL passou pela verificação de saúde configurada no Docker Compose.

O n8n apresentou a mensagem de disponibilização do editor e permitiu concluir a configuração da conta proprietária.

## 7. Segurança e boas práticas

- Credenciais devem permanecer no arquivo `.env`.
- O arquivo `.env` não deve ser versionado.
- O arquivo `.env.example` pode ser versionado, sem credenciais reais.
- Os volumes persistentes não devem ser removidos durante reinicializações comuns.
- O ambiente permanece local, sem exposição pública dos serviços.
- A chave de criptografia do n8n deve ser preservada, pois é necessária para acessar credenciais armazenadas.

## 8. Situação atual

- [x] Node.js instalado.
- [x] npm instalado.
- [x] Git instalado.
- [x] Docker Desktop instalado.
- [x] Docker Compose disponível.
- [x] WSL 2 validado.
- [x] Teste `hello-world` executado.
- [x] PostgreSQL 18 iniciado.
- [x] n8n 3.7.7 iniciado.
- [x] Volumes persistentes configurados.
- [x] Conta proprietária criada.
- [x] Primeiro workflow criado e executado.

**Resultado:** ambiente local preparado e operacional para o desenvolvimento do AtendeAI.
