# Configuração do ambiente de desenvolvimento

## 1. Sistema e ferramentas

Ambiente de desenvolvimento configurado em Windows, utilizando PowerShell.

| Ferramenta | Versão|
|--------------------|
| Node.js | v24.13.0 |
| npm | v11.6.2 |
| Git | 2.47.1.windows.2 |
| Docker | 29.10.2 |
| Docker Compose | v5.8.1 |

## 2. Virtualização

A virtualização de hardware foi verificada no Gerenciador de Tarefas do Windows e está habilitada.

## 3. Validação do Docker

Foi executado o comando:

```powershell
docker run hello-world
```

### Resultado

O Docker baixou a imagem `hello-world`, criou um contêiner e executou o programa de teste.

A mensagem `Hello from Docker!` confirmou o funcionamento correto da instalação.

## 4. Conceitos aprendidos

- **Imagem:** modelo utilizado para criar contêineres.
- **Contêiner:** instância executável de uma imagem.
- **Docker Engine:** mecanismo responsável pela execução dos contêineres.
- **Docker Compose:** ferramenta para definir e executar aplicações compostas por um ou mais serviços.

## 5. Situação atual

- [x] Node.js instalado.
- [x] npm instalado.
- [x] Git instalado.
- [x] Docker Desktop instalado.
- [x] Docker Compose disponível.
- [x] Teste `hello-world` executado com sucesso.
- [ ] n8n configurado.
- [ ] Ambiente do AtendeAI completamente preparado.