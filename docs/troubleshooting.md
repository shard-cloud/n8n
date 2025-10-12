# Troubleshooting n8n

## 🔍 Problemas Comuns e Soluções

### 1. Problemas de Acesso

#### ❌ Não Consigo Acessar a Interface do n8n

**Sintomas:**
- Página não carrega
- "Connection refused" ou "ERR_CONNECTION_REFUSED"
- Timeout ao acessar a URL

**Soluções:**

✅ **Verifique se a aplicação está rodando:**
1. Acesse os logs na plataforma
2. Procure por mensagens como:
   ```
   Editor is now accessible via:
   http://localhost:80/
   ```
3. Se não encontrar, a aplicação pode não ter iniciado corretamente

✅ **Verifique a porta:**
1. Confirme que `N8N_PORT` está configurada corretamente (padrão: 80)
2. Verifique se a URL está usando a porta correta
3. Tente fazer redeploy da aplicação

✅ **Verifique os logs de erro:**
```
# Logs comuns de problemas:
- "Port 80 is already in use" → Porta em uso
- "EADDRINUSE" → Conflito de porta
- "Cannot connect" → Problema de networking
```

#### ❌ Login Não Funciona

**Sintomas:**
- Credenciais corretas não funcionam
- "Invalid credentials"
- Redirecionamento após login falha

**Soluções:**

✅ **Verifique as variáveis de autenticação:**
```bash
N8N_BASIC_AUTH_ACTIVE=true
N8N_BASIC_AUTH_USER=seu_usuario
N8N_BASIC_AUTH_PASSWORD=sua_senha
```

✅ **Senha não está funcionando:**
1. Verifique se não há espaços extras nas variáveis
2. Tente redefinir a senha
3. Faça redeploy após alterar as variáveis

✅ **Primeiro acesso sem autenticação:**
- Se não configurou `N8N_BASIC_AUTH_ACTIVE`, o n8n pedirá para criar um usuário
- Preencha o formulário de registro na primeira vez

### 2. Problemas com Workflows

#### ❌ Workflow Não Executa

**Sintomas:**
- Clico em "Execute" mas nada acontece
- Workflow fica "Running" indefinidamente
- Execução falha sem mensagem clara

**Soluções:**

✅ **Verifique o timeout:**
```bash
# Aumente o timeout se necessário
EXECUTIONS_TIMEOUT=3600        # 1 hora
EXECUTIONS_TIMEOUT_MAX=7200    # 2 horas
```

✅ **Verifique erros no workflow:**
1. Abra o workflow
2. Execute manualmente
3. Verifique cada node para erros (ícone vermelho)
4. Leia as mensagens de erro detalhadas

✅ **Verifique conexões entre nodes:**
- Todos os nodes devem estar conectados
- O primeiro node deve ser um Trigger ou Manual Trigger
- Verifique se há loops infinitos acidentais

#### ❌ Webhook Não Recebe Requisições

**Sintomas:**
- Webhook não responde
- 404 Not Found ao chamar webhook
- Timeout na requisição

**Soluções:**

✅ **Verifique a URL do webhook:**
```
https://SEU_APP/webhook/SEU_WORKFLOW_ID
```

✅ **Configure a variável WEBHOOK_URL:**
```bash
WEBHOOK_URL=https://seu-app.exemplo.com/
N8N_HOST=seu-app.exemplo.com
N8N_PROTOCOL=https
```

✅ **Ative o workflow:**
- Workflows com webhooks devem estar **ativos** (toggle no canto superior direito)
- Workflows inativos não recebem requisições

✅ **Teste com curl:**
```bash
curl -X POST https://seu-app.com/webhook/test \
  -H "Content-Type: application/json" \
  -d '{"test": "data"}' \
  -v
```

#### ❌ Workflow Não Salva

**Sintomas:**
- Mudanças não são persistidas
- Workflow desaparece após recarregar
- Erro ao salvar

**Soluções:**

✅ **Verifique o armazenamento:**
1. Confirme que o diretório `~/.n8n/` tem permissões de escrita
2. Verifique se há espaço em disco disponível
3. Veja os logs para erros de I/O

✅ **Salve manualmente:**
- Use **Ctrl+S** (⌘+S no Mac)
- Ou clique no botão "Save" no canto superior direito

✅ **Faça backup:**
- Exporte o workflow como JSON (**Download**)
- Guarde o arquivo localmente

### 3. Problemas de Performance

#### ❌ Interface Lenta ou Travando

**Sintomas:**
- Editor carrega devagar
- Navegação lenta entre workflows
- Browser congela

**Soluções:**

✅ **Limpe o histórico de execuções:**
1. Acesse **Settings** → **Executions**
2. Delete execuções antigas
3. Configure retenção automática:
```bash
EXECUTIONS_DATA_PRUNE=true
EXECUTIONS_DATA_MAX_AGE=168    # 7 dias
```

✅ **Reduza o log level:**
```bash
N8N_LOG_LEVEL=warn    # Em vez de 'debug' ou 'verbose'
```

✅ **Verifique a RAM:**
- Template usa 1024MB de RAM
- Workflows muito complexos podem precisar de mais
- Considere otimizar workflows pesados

#### ❌ Execuções Lentas

**Sintomas:**
- Workflows demoram muito para executar
- Timeouts frequentes
- Dados não processam completamente

**Soluções:**

✅ **Otimize o workflow:**
- Use **Split In Batches** para processar grandes volumes
- Evite requests desnecessários
- Cache resultados quando possível

✅ **Configure paginação:**
```javascript
// Node: Code - Paginar requisições
const pageSize = 100;
const totalPages = Math.ceil(totalItems / pageSize);

for (let page = 0; page < totalPages; page++) {
  // Processar página
}
```

✅ **Aumente o timeout:**
```bash
EXECUTIONS_TIMEOUT=3600    # 1 hora
```

### 4. Problemas com Credenciais

#### ❌ Credencial Não Funciona

**Sintomas:**
- "Authentication failed"
- "Invalid API key"
- "403 Forbidden"

**Soluções:**

✅ **Verifique a credencial:**
1. Menu → **Credentials**
2. Abra a credencial problemática
3. Clique em **Test**
4. Veja mensagens de erro específicas

✅ **Recrie a credencial:**
1. Delete a credencial antiga
2. Crie uma nova
3. Configure nos workflows
4. Teste novamente

✅ **Verifique permissões:**
- API key tem as permissões necessárias?
- Token não expirou?
- Serviço externo está funcionando?

#### ❌ Credencial Desaparece ou Fica Vazia

**Sintomas:**
- Credenciais configuradas somem
- Campos aparecem vazios
- Erro "Credentials not found"

**Soluções:**

✅ **Verifique a encryption key:**
```bash
N8N_ENCRYPTION_KEY=sua-chave-de-32-caracteres
```
⚠️ Se você mudou a `N8N_ENCRYPTION_KEY`, credenciais antigas não poderão ser recuperadas!

✅ **Reconfigure as credenciais:**
- Infelizmente, será necessário reconfigurar manualmente
- Mantenha a `N8N_ENCRYPTION_KEY` consistente

### 5. Problemas com Integrações Específicas

#### ❌ Google Sheets/Drive Não Conecta

**Soluções:**
1. Use OAuth2 em vez de API key
2. Verifique se ativou a API no Google Cloud Console
3. Adicione a URL de redirect do n8n nas configurações OAuth

#### ❌ Slack/Discord Bot Não Responde

**Soluções:**
1. Verifique se o bot tem as permissões/intents necessárias
2. Confirme que o bot está no servidor/canal
3. Teste a conexão nas credenciais

#### ❌ Erro "CORS" em Requisições HTTP

**Soluções:**
1. Use o node **HTTP Request** em vez de fazer requests do browser
2. Configure headers CORS no servidor de destino
3. Se necessário, use um proxy

### 6. Problemas de Deploy e Reinício

#### ❌ Aplicação Não Inicia Após Deploy

**Sintomas:**
- Logs mostram erros na inicialização
- Aplicação fica em estado "Starting" indefinidamente
- Crash loop

**Soluções:**

✅ **Verifique os logs:**
```
# Logs comuns:
- "MODULE_NOT_FOUND" → Dependências não instaladas
- "Cannot bind to port" → Problema de porta
- "Out of memory" → Sem RAM suficiente
```

✅ **Faça redeploy:**
1. Na plataforma, acesse a aplicação
2. Clique em **Redeploy** ou **Restart**
3. Aguarde a inicialização completa

✅ **Verifique variáveis de ambiente:**
- Todas as variáveis necessárias estão configuradas?
- Não há typos nos nomes das variáveis?
- Valores estão corretos (sem espaços extras)?

#### ❌ Workflows Param de Funcionar Após Redeploy

**Soluções:**

✅ **Reative workflows:**
1. Workflows com triggers (webhooks, cron) podem desativar
2. Abra cada workflow
3. Verifique se o toggle está ativo
4. Salve novamente se necessário

✅ **Verifique webhooks:**
- URLs de webhook podem ter mudado
- Reconfigure em serviços externos se necessário

## 📋 Checklist de Validação

Use este checklist quando algo não funcionar:

### Aplicação
- [ ] Aplicação está rodando (verifique logs)
- [ ] Porta configurada corretamente (`N8N_PORT`)
- [ ] URL acessível no browser
- [ ] Sem erros nos logs

### Autenticação
- [ ] Variáveis de autenticação configuradas
- [ ] Credenciais corretas
- [ ] Sem espaços extras nas variáveis

### Workflows
- [ ] Workflow salvo corretamente
- [ ] Todos os nodes conectados
- [ ] Sem erros nos nodes (ícones vermelhos)
- [ ] Credenciais configuradas nos nodes

### Webhooks
- [ ] `WEBHOOK_URL` configurada
- [ ] Workflow ativo (toggle ON)
- [ ] URL correta: `https://app/webhook/id`
- [ ] Método HTTP correto (GET/POST/etc)

### Performance
- [ ] Histórico de execuções não muito grande
- [ ] Log level apropriado
- [ ] Workflows otimizados
- [ ] RAM suficiente

## 🔧 Comandos Úteis para Debugging

### Testar Webhook
```bash
# Requisição simples
curl -X POST https://seu-app.com/webhook/test \
  -H "Content-Type: application/json" \
  -d '{"test": true}'

# Com headers customizados
curl -X POST https://seu-app.com/webhook/test \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer TOKEN" \
  -d '{"data": "value"}' \
  -v  # Modo verbose para ver detalhes
```

### Verificar Conectividade
```bash
# Verificar se a aplicação responde
curl -I https://seu-app.com/

# Testar latência
ping seu-app.com
```

## 🆘 Quando Pedir Ajuda

Se nenhuma solução acima funcionou:

1. **Colete informações:**
   - Mensagens de erro exatas dos logs
   - Versão do n8n (v1.114.4)
   - Variáveis de ambiente configuradas (SEM senhas/tokens)
   - Passos para reproduzir o problema

2. **Verifique recursos oficiais:**
   - [n8n Documentation](https://docs.n8n.io/)
   - [Community Forum](https://community.n8n.io/)
   - [GitHub Issues](https://github.com/n8n-io/n8n/issues)

3. **Faça backup:**
   - Exporte workflows importantes antes de mudanças drásticas
   - Documente configurações que funcionavam

## 📚 Recursos Adicionais

### Documentação Oficial
- [n8n Troubleshooting Guide](https://docs.n8n.io/hosting/troubleshooting/)
- [Environment Variables](https://docs.n8n.io/hosting/environment-variables/)
- [Common Errors](https://docs.n8n.io/hosting/common-errors/)

### Comunidade
- [Community Forum](https://community.n8n.io/) - Faça perguntas
- [Discord Server](https://discord.gg/n8n) - Chat em tempo real
- [GitHub Discussions](https://github.com/n8n-io/n8n/discussions)

### Tutoriais
- [YouTube Channel](https://www.youtube.com/c/n8n-io)
- [n8n Academy](https://docs.n8n.io/courses/)

---

**Problema resolvido?** Ótimo! Volte para a [Configuração](config.md) ou [Visão Geral](README.md) para continuar!

