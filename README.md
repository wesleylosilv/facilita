# Facilita Compra

App mobile de compras + painel administrativo desktop com integração de impressora térmica.

## Estrutura

```
facilita-compra/
├── mobile/    → App do cliente (React Native + Expo)
├── admin/     → Painel administrativo (React + Vite, apenas desktop)
├── backend/   → API (Node.js + Express + Prisma + PostgreSQL)
├── assets/    → Imagens, ícones, fontes compartilhadas
└── README.md
```

## Stack

- **Mobile:** React Native + Expo (TypeScript)
- **Admin:** React 18 + Vite (TypeScript)
- **Backend:** Node.js + Express + Prisma + PostgreSQL
- **Auth:** JWT com restrição a contas `@gmail.com`
- **PDF / Impressão:** PDFKit + `node-thermal-printer` (futuro, quando o modelo da impressora for definido)

## Setup rápido

### 1. Backend

```bash
cd backend
cp .env.example .env   # ajustar DATABASE_URL e JWT_SECRET
npm install
npx prisma migrate dev --name init
npm run seed           # cria categorias e admin padrão
npm run dev            # http://localhost:4000
```

Admin padrão (criado pelo seed): `admin@gmail.com` / `admin123` — troque imediatamente.

### 2. Admin (desktop)

```bash
cd admin
npm install
npm run dev            # http://localhost:5173
```

Abra **apenas no navegador desktop**. Acesso mobile é bloqueado com aviso.

### 3. Mobile

```bash
cd mobile
npm install
npx expo start         # leia o QR com o Expo Go
```

Configure o IP do backend em `mobile/src/config.ts` (`API_URL`).

## Funcionalidades

### Cliente (mobile)
- Home com saudação, busca, categorias em chips, banner promocional e produtos em destaque
- Navegação por categoria com filtros e grade de produtos
- Carrinho com simulação de subtotal, taxa e total
- Checkout com retirada no local ou entrega em domicílio (nome, CPF, telefone, endereço)
- Favoritos
- FAB de promoções → grupo de WhatsApp

### Admin (desktop)
- Login restrito a Gmail
- Dashboard: pedidos do dia, estoque baixo, total de vendas
- CRUD de produtos e categorias
- Lista de pedidos com status, PDF gerado e reimpressão
- Configuração de impressora térmica (IP / USB)

## Segurança

A camada de segurança está ativa em backend, admin e mobile:

**Backend (Express)**
- `helmet` + CSP em produção, `X-Frame-Options: DENY`, `nosniff` nos uploads, HSTS quando `NODE_ENV=production`.
- CORS por allowlist (`CORS_ORIGIN` separado por vírgula); rejeita origens não listadas em produção.
- Rate limiting: global (300 req/min/IP), login (10/15 min/IP, só conta falhas), POST público (30/min em `/api/orders`), tracking (120/min em `/api/track`).
- Brute-force: após 5 falhas em 15 min, e-mail bloqueado temporariamente (HTTP 429). Desbloqueio manual em `/security`.
- Senha forte exigida em criação/edição de admins e troca de senha: 8+ chars, maiúscula, minúscula, número. Hash `bcrypt(12)`.
- JWT com `issuer`, 8h de expiração, validação de `JWT_SECRET` mínimo de 32 chars em produção.
- Tabela `AuditLog` registra: login (sucesso/falha/bloqueio), troca de senha, CRUD de usuários, alteração de status de pedidos, upload de imagem.
- Tabela `LoginAttempt` armazena cada tentativa de login (e-mail/IP/resultado).
- Upload: extensão + mime + magic bytes (PNG/JPEG/GIF/WebP). Arquivo com header inválido é removido.
- Order/checkout: CPF e telefone sanitizados para dígitos; validações de tamanho/range no Zod; mensagens 500 mascaradas em produção.

**Admin (React)**
- Auto-logout por inatividade (30 min).
- Verificação periódica de expiração do JWT no client.
- Página `🔒 Segurança` com troca de senha (medidor de força), auditoria, tentativas de login e desbloqueio rápido.
- Banner amarelo quando o admin ainda usa a senha padrão `admin123`.

**Mobile (Expo)**
- Validação de CPF (algoritmo) e telefone (DDD + número) no checkout.
- Sanitização de nome/endereço (remove `< > { } $ \``).
- `config.js` bloqueia build de produção se `API_URL` não for HTTPS.

Defaults críticos a alterar antes de subir em produção:
1. `JWT_SECRET` em `.env` (gere com `node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"`).
2. `CORS_ORIGIN` apontando para o domínio real do admin.
3. Trocar a senha do admin padrão (faça no primeiro login pela tela `/security`).
4. `NODE_ENV=production` no servidor de produção.

## Integrações pendentes

- **WhatsApp:** trocar `SEUNUMERO` em `mobile/src/screens/HomeScreen.tsx` pelo link real do grupo
- **Impressora:** ao definir o modelo (Epson TM-T20, Bematech MP-4200, etc.), instalar `node-thermal-printer` no backend e ativar `backend/src/services/printer.ts`. Por enquanto o sistema gera e disponibiliza o PDF do pedido para download/reimpressão.
