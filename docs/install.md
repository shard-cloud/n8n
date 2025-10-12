# Instalação do n8n

## 🎯 Instalação Simplificada

Este template está **pronto para usar** imediatamente! O n8n funciona out-of-the-box sem necessidade de configurações complexas.

## 📋 O que Vem Configurado

✅ **Já Incluído e Configurado:**
- n8n v1.114.4 instalado
- Porta HTTP: 80 (configurada via `N8N_PORT`)
- Armazenamento SQLite local (automático)
- 1024MB de RAM alocada
- Comando de start otimizado

**Você NÃO precisa**:
- Configurar banco de dados
- Configurar variáveis de ambiente (exceto porta, já configurada)
- Instalar dependências
- Configurar autenticação (opcional)

## 🚀 Como Usar

### 1. Clone o Template

Clone este template através da interface da plataforma. O processo automaticamente:
- Instala o n8n e dependências
- Configura armazenamento local SQLite  
- Inicia o servidor na porta 80

### 2. Acesse a Interface

1. **Abra a URL** da sua aplicação no navegador
2. **Primeiro acesso**: O n8n pedirá para criar um usuário owner
3. Preencha o formulário:
   - **E-mail**: Seu e-mail  
   - **Nome**: Seu nome
   - **Senha**: Crie uma senha forte
4. Clique em **"Get started"**
5. Pronto! Você terá acesso ao editor de workflows

### 3. Verificação Rápida

✅ **Teste Básico:**

1. Você verá a tela de boas-vindas do n8n
2. Clique em **"Create new workflow"** ou escolha um template
3. Arraste um node **"Manual Trigger"** para o canvas
4. Adicione um node **"Edit Fields (Set)"**
5. Conecte os dois nodes
6. Clique em **"Test workflow"**
7. Verifique a execução bem-sucedida ✅
8. Salve o workflow

### 4. Próximos Passos

Agora você pode:

✨ **Explorar Templates Prontos**
- Navegue em [n8n.io/workflows](https://n8n.io/workflows)
- Centenas de workflows prontos para usar
- Importe diretamente para seu n8n

✨ **Configurar Integrações**
- Menu → **Credentials**  
- Adicione API keys dos serviços que usará (Slack, Google, GitHub, etc.)
- Configure OAuth quando disponível

✨ **Criar Seu Primeiro Workflow**
- Use webhooks para receber dados
- Configure agendamentos (cron jobs)
- Conecte suas aplicações favoritas
- Automatize processos repetitivos

## 🔧 Configurações Opcionais

O n8n funciona perfeitamente sem configurações adicionais, mas você pode personalizar:

### Autenticação Básica (Opcional)

Se quiser adicionar autenticação básica além do usuário owner:

```bash
N8N_BASIC_AUTH_ACTIVE=true
N8N_BASIC_AUTH_USER=seu_usuario
N8N_BASIC_AUTH_PASSWORD=SuaSenhaForte123!
```

### Webhooks (Opcional)

Para usar webhooks com URL customizada:

```bash
WEBHOOK_URL=https://seu-app.exemplo.com/
N8N_HOST=seu-app.exemplo.com
```

**URL dos webhooks:**
```
https://seu-app.exemplo.com/webhook/SEU_WORKFLOW_ID
```

### Timezone (Opcional)

Para ajustar o fuso horário:

```bash
TIMEZONE=America/Sao_Paulo
GENERIC_TIMEZONE=America/Sao_Paulo
```

### Log Level (Opcional)

Para mais detalhes nos logs:

```bash
N8N_LOG_LEVEL=info    # Opções: error, warn, info, debug, verbose
```

## 💡 Como Funciona

**Porta:**
- O template configura `N8N_PORT=80` para acesso HTTP padrão
- Porta padrão do n8n é 5678, mas aqui usa 80 para facilitar

**Armazenamento:**
- Dados salvos em SQLite local (`~/.n8n/database.sqlite`)
- Workflows, credenciais e execuções persistem automaticamente
- Sem necessidade de configurar banco de dados externo

**Segurança:**
- Primeiro acesso cria usuário "owner" obrigatório
- Credenciais são criptografadas automaticamente
- Dados ficam no seu servidor

## 🎉 Pronto!

Seu n8n está funcionando! Basta acessar a URL e começar a criar workflows.

**Recursos úteis:**
- 📚 [Documentação oficial](https://docs.n8n.io/)
- 🎓 [Video courses](https://docs.n8n.io/getting-started/video-courses/)
- 🔗 [400+ Integrações](https://n8n.io/integrations)
- 💬 [Community Forum](https://community.n8n.io/)
- 🎥 [YouTube Tutorials](https://www.youtube.com/c/n8n-io)

## ❓ Problemas?

**Interface não carrega:**
- Verifique se a aplicação está rodando nos logs
- Confirme que a porta 80 está acessível
- Aguarde 30-60 segundos após o deploy

**Workflows não salvam:**
- Verifique espaço em disco disponível
- Veja os logs para erros de I/O

**Mais ajuda:**
- Consulte o [Troubleshooting](troubleshooting.md)
- Veja a [Configuração Avançada](config.md)

---

**Próximo passo:** Explore a [Configuração](config.md) para personalizações avançadas ou comece a criar workflows!
