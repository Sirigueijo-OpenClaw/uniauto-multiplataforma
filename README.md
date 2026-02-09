# 🚀 UNIAUTO - Automação Multi-Plataforma

App Android completo + Painel Web + Backend API para automação de WhatsApp, Instagram e Facebook.

**Status:** 🔄 Em desenvolvimento
**Cliente:** Braz Alexandre (UniTV)
**Orçamento:** R$15.000

---

## 📋 Tecnologias

### Frontend
- React 18+
- TypeScript
- Vite
- Tailwind CSS
- shadcn/ui

### Backend
- Node.js 20+
- TypeScript
- Express
- Socket.io
- PostgreSQL
- Prisma ORM

### Android
- Kotlin
- Jetpack Compose
- Room Database
- WebSocket Client
- Coroutines

### DevOps
- Docker
- Docker Compose
- GitHub Actions
- Nginx
- Cloudflare SSL

---

## 🏗️ Arquitetura

```
┌─────────────────────────────────────┐
│     PAINEL WEB (React)           │
│  - Dashboard analytics            │
│  - Upload de conteúdo             │
│  - Agendamentos                  │
│  - Multi-plataforma               │
│  - Multi-tenant (SaaS)          │
└─────────────────────────────────────┘
                 ↓ WebSocket
┌─────────────────────────────────────┐
│     BACKEND (Node.js)            │
│  - API WebSocket                 │
│  - PostgreSQL                    │
│  - Autenticação JWT               │
│  - APIs de integração (Insta/FB)│
│  - Integração IAs                │
└─────────────────────────────────────┘
                 ↓ WebSocket
┌─────────────────────────────────────┐
│     APP ANDROID (Kotlin)         │
│  - WhatsApp (Accessibility)      │
│  - Instagram (Graph API)          │
│  - Facebook (Graph API)          │
│  - Background Service 24/7         │
│  - IA para otimização             │
└─────────────────────────────────────┘
      ↓         ↓           ↓
 WhatsApp   Instagram   Facebook
```

---

## 📦 Repositório Estrutura

```
uniauto/
├─ README.md
├─ LICENSE
├─ .github/
│  ├─ workflows/
│  │  ├─ backend-ci.yml
│  │  └─ webpanel-ci.yml
│  └─ ISSUE_TEMPLATE.md
├─ backend/
│  ├─ src/
│  │  ├─ controllers/
│  │  ├─ services/
│  │  ├─ models/
│  │  ├─ middlewares/
│  │  └─ routes/
│  ├─ prisma/
│  ├─ tests/
│  ├─ package.json
│  └─ tsconfig.json
├─ webpanel/
│  ├─ src/
│  │  ├─ components/
│  │  ├─ pages/
│  │  ├─ hooks/
│  │  └─ styles/
│  ├─ public/
│  ├─ package.json
│  └─ vite.config.ts
├─ android-app/
│  ├─ app/src/main/java/com/uniauto/
│  │  ├─ MainActivity.kt
│  │  ├─ services/
│  │  ├─ automation/
│  │  ├─ ui/
│  │  └─ websocket/
│  ├─ app/build.gradle.kts
│  └─ proguard-rules.pro
└─ docs/
   ├─ api/
   ├─ guias/
   └─ imagens/
```

---

## 🤖 Plataformas Suportadas

| Plataforma | Automação | API | Status |
|-----------|-----------|-----|--------|
| **WhatsApp** | Accessibility Service | Local (pywhatkit) | ✅ Viável |
| **Instagram** | Graph API | Instagram Basic Display API | ✅ Viável |
| **Facebook** | Graph API | Facebook Graph API | ✅ Viável |
| **TikTok** | Manual/WebView | N/A | ⏸ Manual |

---

## 🎯 Progresso

- [x] Estrutura do projeto
- [ ] Ambiente de desenvolvimento
- [ ] App Android MVP
- [ ] Painel Web
- [ ] Backend API
- [ ] Integração Instagram
- [ ] Integração Facebook
- [ ] Integração IAs
- [ ] Multi-plataforma
- [ ] Deploy

---

## 📞 Suporte

**Cliente:** Braz Alexandre
**WhatsApp:** +556799439161
**Projeto:** UniTV

---

**🚀 Desenvolvido com 🦀 por Sirigueijo**
