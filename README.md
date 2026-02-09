# 🚀 UNIAUTO - Automação Multi-Plataforma

App Android completo + Painel Web + Backend API para automação de:
- ✅ WhatsApp (Accessibility Service)
- ✅ Instagram (Graph API oficial)
- ✅ Facebook (Graph API oficial)

Com integração de 4 IAs (GPT-4o, Claude 3.5 Sonnet, Gemini Pro, GPT-4 Vision).

---

## 📋 Escopo do Projeto

### Plataformas Automatizadas

| Plataforma | Automação | API | Status |
|-----------|-----------|-----|--------|
| **WhatsApp** | ✅ Accessibility Service | Local (pywhatkit) | ✅ Viável |
| **Instagram** | ✅ Graph API | Instagram Basic Display API | ✅ Viável |
| **Facebook** | ✅ Graph API | Facebook Graph API | ✅ Viável |
| **TikTok** | ❌ Sem API | N/A | ⏸ Manual/WebView experimental |
| **Kwai** | ❌ Sem API | N/A | ⏸ Manual/WebView experimental |

**Total Automatizado:** 3 plataformas (WhatsApp, Instagram, Facebook)

---

## 🏗️ Arquitetura do Projeto

```
┌─────────────────────────────────┐
│     PAINEL WEB (React)          │
│  - Dashboard completo             │
│  - Upload de conteúdo            │
│  - Agendamentos multi-plataforma │
│  - IA para sugerir horários       │
│  - Multi-tenant (vender pra outros) │
│  - Analytics e relatórios        │
└─────────────────────────────────┘
                 ↓ WebSocket
┌─────────────────────────────────┐
│     BACKEND (Node.js)            │
│  - API WebSocket                │
│  - Banco de dados (PostgreSQL)   │
│  - IA para otimização            │
│  - Autenticação JWT             │
│  - APIs de integração (Insta/FB)  │
└─────────────────────────────────┘
                 ↓ WebSocket
┌─────────────────────────────────┐
│     APP ANDROID (Kotlin)        │
│  - WhatsApp (Accessibility)   │
│  - Instagram (Graph API)          │
│  - Facebook (Graph API)          │
│  - Background Service 24/7         │
│  - IA para otimizar postagens    │
│  - WebSocket Client              │
└─────────────────────────────────┘
      ↓         ↓           ↓
WhatsApp   Instagram   Facebook
```

---

## 🚀 Repositório

**Nome:** uniauto-multiplataforma
**URL:** https://github.com/Sirigueijo-OpenClaw/uniauto-multiplataforma
**Cliente:** Braz Alexandre (UniTV)
**Orçamento:** R$15.000 (APROVADO)
**Cronograma:** 9-11 semanas

---

## 🤖 Integração de IAs

| IA | Uso | Custo | Endpoint |
|----|-----|-------|----------|
| **GPT-4o** | Geração de código, legendas, descrições | ~$20/mês | https://api.openai.com/v1/chat/completions |
| **Claude 3.5 Sonnet** | Code review, arquitetura | ~$15/mês | https://api.anthropic.com/v1/messages |
| **Gemini Pro** | Moderação, spam, NSFW | ~$10/mês | https://ai.google.dev/gemini-api/docs |
| **GPT-4 Vision** | Análise de imagens, thumbnails | ~$30/mês | https://api.openai.com/v1/chat/completions |

---

## 📊 Cronograma de Desenvolvimento (9-11 semanas)

### FASE 1: Fundação (Semanas 1-2) - EM BREVE
- [ ] Setup do ambiente (Android Studio, Node.js, React)
- [ ] Estrutura de monorepo
- [ ] Design do sistema (UI/UX)
- [ ] Configuração de bancos de dados

### FASE 2: App Android MVP (Semanas 3-5)
- [ ] MainActivity + Setup inicial
- [ ] WhatsApp Accessibility Service
- [ ] Background Service 24/7
- [ ] WebSocket Client
- [ ] Database local (Room)
- [ ] Testes unitários

### FASE 3: Painel Web MVP (Semanas 4-6)
- [ ] Setup React + Vite + Tailwind
- [ ] Dashboard principal
- [ ] Upload de conteúdo
- [ ] Sistema de agendamentos
- [ ] Multi-plataforma selector

### FASE 4: Backend API (Semanas 5-7)
- [ ] Setup Node.js + Express
- [ ] WebSocket Server (Socket.io)
- [ ] REST API completa
- [ ] Autenticação JWT
- [ ] Database (PostgreSQL)

### FASE 5: Integração Instagram (Semanas 6-8)
- [ ] Instagram Basic Display API
- [ ] Upload de media
- [ ] Postar no feed
- [ ] Postar stories

### FASE 6: Integração Facebook (Semanas 7-8)
- [ ] Facebook Graph API
- [ ] Upload de media
- [ ] Postar no feed da página
- [ ] Postar stories

### FASE 7: Integração IAs (Semanas 8-9)
- [ ] OpenAI GPT-4o (legendas, descrições)
- [ ] Claude 3.5 Sonnet (code review)
- [ ] Gemini Pro (moderação)
- [ ] GPT-4 Vision (análise de imagens)

### FASE 8: Multi-Plataforma (Semanas 9-10)
- [ ] Selector de plataformas
- [ ] Unificação de workflows
- [ ] Dashboard consolidado
- [ ] Analytics unificado

### FASE 9: Deploy e Infraestrutura (Semana 11)
- [ ] Docker setup
- [ ] CI/CD pipeline
- [ ] Deploy na VPS
- [ ] Configuração SSL/Cloudflare

### FASE 10: Testes e QA (Semanas 10-11)
- [ ] Testes E2E (Cypress/Playwright)
- [ ] Performance testing
- [ ] Load testing
- [ ] Bug fixes

### FASE 11: Documentação Final (Semana 11)
- [ ] READMEs completos
- [ ] Documentação da API (Swagger/OpenAPI)
- [ ] Guia de integração IAs
- [ ] Vídeos de setup (5 vídeos)

---

## 🎁 Entregáveis

### App Android (APK + Código Fonte)

✅ **Funcionalidades Principais**
- Automatização completa de WhatsApp (Accessibility Service)
- Integração nativa com Instagram (Graph API)
- Integração nativa com Facebook (Graph API)
- Background Service 24/7 (não mata app)
- Dashboard local (primeira configuração)
- Upload de conteúdo via painel
- Agendamento de posts
- Histórico completo de postagens
- Otimização de bateria e memória

### Painel Web (URL pública)

✅ **Funcionalidades**
- Dashboard com estatísticas em tempo real
- Upload de conteúdo (imagens/videos)
- Sistema de agendamento (calendar)
- Multi-plataforma (WhatsApp/Instagram/Facebook)
- Múltiplos usuários (multi-tenant)
- Relatórios de performance
- Analytics de engajamento
- Modo escuro/claro
- Design responsivo (mobile/desktop)
- PWA (installable)

### Backend API (Documentação Swagger)

✅ **Endpoints**
- WebSocket (comunicação app ↔ servidor)
- REST API completa (CRUD de posts, usuários, etc.)
- Autenticação JWT
- Integração Instagram Graph API
- Integração Facebook Graph API
- File Upload (S3-compatible)
- Background jobs (agendamentos)
- Webhooks (notificações de sucesso/erro)

### Infraestrutura

✅ **Configurado em sua VPS**
- Nginx com SSL (Cloudflare)
- PostgreSQL + backups automáticos
- CI/CD (GitHub Actions)
- Monitoramento 24/7
- Logs centralizados

### Documentação Completa

✅ **Materiais**
- READMEs de instalação (app, painel, backend)
- Documentação API (Swagger/OpenAPI)
- Guia de integração IAs
- Vídeos de setup (30 dias de suporte)

---

## 💰 Modelo de Negócio SaaS

### Planos de Assinatura

| Plano | Preço/mês | Plataformas | Usuários |
|--------|-------------|------------|-----------|
| **Básico** | R$29 | WhatsApp apenas | 1 |
| **Pro** | R$39 | WhatsApp + Instagram | 3 |
| **Premium** | R$49 | WhatsApp + Instagram + Facebook | 5 |
| **Empresarial** | R$99 | Tudo + Kwai/TikTok (manual) | 10 |

### Projeção de Lucro (1º ano)

| Mês | Usuários | Receita (R$) | Custo (R$) | Lucro (R$) |
|------|-----------|---------------|--------------|-------------|
| **1** | 10 | 390 | 50 | 340 |
| **3** | 30 | 1.170 | 50 | 1.120 |
| **6** | 60 | 2.340 | 50 | 2.290 |
| **9** | 100 | 3.900 | 50 | 3.850 |
| **12** | 150 | 5.850 | 50 | 5.800 |

**Custo mensal:** VPS (R$50) + APIs (R$60) = R$110
**ROI:** Break-even no 3º mês, lucro R$5.800/mês no 1º ano

---

## 🔗 Links Externos

### APIs Gratuitas (Zero Custo)
- **Instagram Basic Display API:** https://developers.facebook.com/docs/instagram-basic-display-api/
- **Facebook Graph API:** https://developers.facebook.com/docs/graph-api/
- **OpenAI GPT-4o:** https://platform.openai.com/docs/models/gpt-4o
- **Claude 3.5 Sonnet:** https://docs.anthropic.com/claude-3-5-sonnet
- **Gemini Pro:** https://ai.google.dev/gemini-api/docs

---

## 🎯 Próximos Passos

### Para Iniciar

1. **Fornecer Tokens de API** (Cliente fornece)
   - Instagram Basic Display API Token (grátis via Facebook Developer)
   - Facebook Page Access Token (grátis via Facebook Developer)
   - (Opcional) OpenAI API Key (GPT-4o)
   - (Opcional) Anthropic API Key (Claude)
   - (Opcional) Google API Key (Gemini)

2. **Comprar Celular Dedicado**
   - Recomendado: Xiaomi Redmi A1/A2, Samsung Galaxy A03s, Moto G13
   - Orçamento: R$600 - 900 (compra única)

3. **Kickoff Meeting**
   - Alinhar expectativas
   - Definir prazos (9-11 semanas)
   - Setup de comunicação (Telegram/WhatsApp)

---

## 📞 Suporte Durante Desenvolvimento

- **Canais:** Telegram + WhatsApp
- **Horário:** 9h-18h (Seg-Sex)
- **Resposta:** Até 24h
- **Reuniões:** Agendadas com 24h de antecedência
- **Updates:** Diários via grupo/WhatsApp

---

## 📄 Licença

**Copyright © 2026 UniTV - Todos os direitos reservados**

Este projeto está sendo desenvolvido para Braz Alexandre (UniTV) como parte do orçamento R$15.000 aprovado.

---

## 🚀 Iniciando Desenvolvimento!

**Status:** Repositório criado, pronto para começar FASE 1 (Fundação)

**Próxima Atividade:**
- Setup do ambiente de desenvolvimento
- Estrutura de monorepo
- Design do sistema (UI/UX)

---

**Desenvolvido com 🦀 por Sirigueijo-OpenClaw**
