# Configuração do n8n

## ✨ Zero Configuração Necessária

O n8n funciona **imediatamente** após o deploy, sem necessidade de configurar variáveis de ambiente. Este guia mostra configurações **opcionais** para personalizar seu n8n.

## 🔧 Variável Pré-Configurada

| Variável | Valor | Descrição |
|----------|-------|-----------|
| `N8N_PORT` | `80` | Porta HTTP (já configurada no template) |

Esta é a única variável configurada. O n8n cuida de todo o resto automaticamente!

## 🎨 Configurações Opcionais

Todas as configurações abaixo são **opcionais**. O n8n funciona perfeitamente sem elas.

### Autenticação Básica (Opcional)

O n8n já cria um usuário "owner" no primeiro acesso. Se quiser adicionar autenticação básica adicional:

| Variável | Exemplo | Descrição |
|----------|---------|-----------|
| `N8N_BASIC_AUTH_ACTIVE` | `true` | Ativa autenticação básica HTTP |
| `N8N_BASIC_AUTH_USER` | `admin` | Nome de usuário |
| `N8N_BASIC_AUTH_PASSWORD` | `SenhaForte123!` | Senha de acesso |

**Exemplo:**
```bash
N8N_BASIC_AUTH_ACTIVE=true
N8N_BASIC_AUTH_USER=meu_admin
N8N_BASIC_AUTH_PASSWORD=MinhaSenh@SuperForte2024!
```

### Webhooks (Opcional)

Configure apenas se usar webhooks e quiser URLs customizadas:

| Variável | Exemplo | Descrição |
|----------|---------|-----------|
| `WEBHOOK_URL` | `https://seu-app.com/` | URL base para webhooks |
| `N8N_HOST` | `seu-app.com` | Hostname da aplicação |
| `N8N_PROTOCOL` | `https` | Protocolo (http/https) |

### Timezone (Opcional)

| Variável | Exemplo | Descrição |
|----------|---------|-----------|
| `TIMEZONE` | `America/Sao_Paulo` | Fuso horário para agendamentos |
| `GENERIC_TIMEZONE` | `America/Sao_Paulo` | Fuso horário genérico |

**Timezones comuns:**
- `America/Sao_Paulo` - Brasília
- `America/New_York` - New York
- `Europe/London` - Londres
- `UTC` - Universal

### Execuções (Opcional)

| Variável | Padrão | Descrição |
|----------|--------|-----------|
| `EXECUTIONS_TIMEOUT` | `3600` | Timeout em segundos (1 hora) |
| `EXECUTIONS_TIMEOUT_MAX` | `7200` | Timeout máximo (2 horas) |
| `EXECUTIONS_DATA_SAVE_ON_ERROR` | `all` | Salvar dados com erro |
| `EXECUTIONS_DATA_SAVE_ON_SUCCESS` | `all` | Salvar dados bem-sucedidos |

### Logs (Opcional)

| Variável | Padrão | Opções |
|----------|--------|--------|
| `N8N_LOG_LEVEL` | `info` | `error`, `warn`, `info`, `debug`, `verbose` |

### Privacidade (Opcional)

Desabilite telemetria se desejar:

```bash
N8N_PERSONALIZATION_ENABLED=false
N8N_VERSION_NOTIFICATIONS_ENABLED=false
N8N_DIAGNOSTICS_ENABLED=false
N8N_HIRING_BANNER_ENABLED=false
```

## 🎯 Usando o n8n

### 1. Credenciais de Serviços

Configure credenciais para integrar com outros serviços:

**Passos:**
1. Menu lateral → **Credentials**
2. **+ New Credential**
3. Escolha o serviço (Google, Slack, Discord, etc.)
4. Preencha os dados solicitados
5. **Test** e **Save**

**Serviços populares:**
- **Google** (Sheets, Drive, Gmail): OAuth2
- **Slack**: Bot Token ou OAuth2
- **Discord**: Bot Token
- **GitHub**: Personal Access Token
- **HTTP APIs**: API Key, Bearer Token, Basic Auth

### 2. Criar Workflows

**Estrutura básica:**
```
Trigger → Process → Action
```

**Tipos de Triggers:**
- **Manual Trigger**: Executar manualmente
- **Webhook**: Receber HTTP requests
- **Schedule**: Cron jobs (ex: diário às 9h)
- **Polling**: Verificar mudanças em APIs

**Nodes comuns:**
- **HTTP Request**: Chamar APIs
- **Code**: JavaScript customizado
- **Edit Fields**: Modificar dados
- **If/Switch**: Lógica condicional
- **Merge**: Combinar dados

### 3. Exemplos de Workflows

#### Exemplo 1: API Simples
```
Webhook (POST)
  → Code (processar dados)
  → HTTP Request (enviar para API)
  → Respond to Webhook
```

#### Exemplo 2: Agendamento Diário
```
Schedule Trigger (cron: 0 9 * * *)
  → HTTP Request (buscar dados)
  → If (tem novos dados?)
    → Slack (notificar equipe)
```

#### Exemplo 3: Integração Multi-Serviço
```
Webhook
  → Google Sheets (registrar)
  → Slack (notificar)
  → HTTP Request (API externa)
```

### 4. Webhooks

**URL padrão:**
```
https://SEU_APP/webhook/WORKFLOW_ID
```

**Testar com curl:**
```bash
curl -X POST https://seu-app.com/webhook/test \
  -H "Content-Type: application/json" \
  -d '{"nome": "João", "valor": 100}'
```

**Métodos suportados:** GET, POST, PUT, DELETE, PATCH

### 5. JavaScript no Code Node

```javascript
// Acessar dados de entrada
const items = $input.all();

// Transformar dados
const result = items.map(item => ({
  json: {
    ...item.json,
    processed: true,
    timestamp: new Date().toISOString()
  }
}));

// Fazer HTTP request
const response = await this.helpers.httpRequest({
  method: 'GET',
  url: 'https://api.exemplo.com/dados',
  headers: { 'Authorization': 'Bearer TOKEN' }
});

return result;
```

## 🔒 Segurança

### Gestão de Credenciais

✅ **Boas práticas:**
- Use credenciais nomeadas e reutilizáveis
- Prefira OAuth2 quando disponível
- Nunca hardcode API keys em workflows
- Revise permissões regularmente

### Segurança de Webhooks

**Validar assinatura HMAC:**
```javascript
// Code node
const crypto = require('crypto');
const signature = $input.first().headers['x-signature'];
const payload = JSON.stringify($input.first().json);
const secret = 'SEU_SECRET';

const expected = crypto
  .createHmac('sha256', secret)
  .update(payload)
  .digest('hex');

if (signature !== expected) {
  throw new Error('Invalid signature');
}

return [$input.first()];
```

### Boas Práticas

1. **Nomenclatura**: Use nomes descritivos para workflows e nodes
2. **Documentação**: Adicione notas em workflows complexos
3. **Error Handling**: Configure tratamento de erros
4. **Testing**: Teste antes de ativar em produção
5. **Backup**: Exporte workflows importantes regularmente
6. **Versionamento**: Mantenha versões de workflows críticos

## 📊 Backup e Dados

### Localização dos Dados

```
~/.n8n/
├── database.sqlite       # Workflows, credenciais, execuções
└── [binary data files]   # Arquivos enviados/baixados
```

### Exportar Workflows

**Manual:**
1. Abra o workflow
2. Menu (⋮) → **Download**
3. Salve o JSON

**Via API:**
```bash
# Requer N8N_API_KEY configurada
curl -X GET https://seu-app.com/api/v1/workflows \
  -H "X-N8N-API-KEY: sua-chave"
```

### Importar Workflows

1. Menu **Workflows**
2. **Import from File** ou **Import from URL**
3. Selecione o arquivo JSON
4. Configure credenciais necessárias

## 🚀 Recursos Avançados

### Community Nodes

Instale extensões da comunidade:

1. **Settings** → **Community Nodes**
2. Procure por nome
3. Instale diretamente
4. Reinicie se necessário

### API do n8n

Habilite a API para automação:

```bash
N8N_API_KEY=sua-api-key-segura
```

**Exemplos de uso:**
```bash
# Listar workflows
curl https://seu-app.com/api/v1/workflows \
  -H "X-N8N-API-KEY: sua-chave"

# Executar workflow
curl -X POST https://seu-app.com/api/v1/workflows/:id/execute \
  -H "X-N8N-API-KEY: sua-chave"
```

### Performance

**Otimizações:**
- Use paginação em grandes volumes
- Configure timeouts apropriados
- Evite loops infinitos
- Use batching quando necessário
- Cache resultados quando possível

**Limites recomendados:**
```bash
EXECUTIONS_TIMEOUT=1800        # 30 min
EXECUTIONS_DATA_MAX_AGE=168    # 7 dias
```

## 📚 Recursos

- [n8n Documentation](https://docs.n8n.io/) - Documentação completa
- [Environment Variables](https://docs.n8n.io/hosting/environment-variables/) - Todas as variáveis disponíveis
- [Workflow Templates](https://n8n.io/workflows) - Templates prontos
- [Integrations](https://n8n.io/integrations) - 400+ integrações
- [Community Forum](https://community.n8n.io/) - Fórum de ajuda
- [YouTube Channel](https://www.youtube.com/c/n8n-io) - Tutoriais em vídeo

---

**Dúvidas?** Consulte o [Troubleshooting](troubleshooting.md) ou a [Visão Geral](README.md)!
