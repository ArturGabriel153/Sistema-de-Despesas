> Sistema descontinuado em 2026; as funções foram absorvidas pelo Trajeto.

<div align="center">

# ✈ Travellogg — Showcase

**Gestão de despesas de viagens corporativas para a diretoria**  
Viagem como entidade central — orçamento em tempo real, gastos por categoria, comprovantes anexados, gráficos de evolução e exportação em PDF para prestação de contas.

<br/>

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![GSAP](https://img.shields.io/badge/GSAP_3-88CE02?style=for-the-badge&logo=greensock&logoColor=white)

![Zero Build](https://img.shields.io/badge/zero_build-required-4ade80?flat-square)
![CDN only](https://img.shields.io/badge/CDN_only-no_npm-60a5fa?flat-square)
![Dark Mode](https://img.shields.io/badge/dark_mode-supported-a78bfa?flat-square)
![Responsive](https://img.shields.io/badge/responsive-yes-34d399?flat-square)

</div>

---

## 💼 Visão de Negócio

> **Problema** — Diretoria realizando viagens corporativas sem uma ferramenta unificada de controle: recibos em papel, planilhas separadas por pessoa, prestação de contas demorada e propensa a inconsistências.
>
> **Solução** — Sistema com viagem como entidade central. Cria-se a viagem (origem, destino, orçamento), registram-se os gastos com até 5 fotos de comprovante, e o dashboard mostra evolução por categoria, alerta de orçamento e barra de progresso visual.
>
> **Resultado** — Prestação de contas exportada em PDF estruturado, comprovantes organizados por viagem, dashboard com gráficos por categoria e barra de orçamento com alerta de cor (verde/âmbar/vermelho).

| | |
|---|---|
| **Contexto** | Diretoria da Comercial Maranguape — uso coletivo |
| **Usuários** | 5 (diretoria) |
| **Substitui** | Recibos em papel + planilhas avulsas |
| **Status** | Em produção há mais de 1 mês |

---

## 📸 Preview

![Preview do Site](preview.png)

## 🎯 Sobre Este Repositório

Este repositório contém **apenas o site de apresentação** (showcase) do Travellogg. O código-fonte original do sistema (backend + frontend React) não está incluído — este projeto serve como vitrine pública explicando a arquitetura, decisões técnicas e funcionamento do sistema.

### O que o showcase apresenta

| Seção | Conteúdo |
|---|---|
| **Hero** | Apresentação animada com mockup interativo do dashboard |
| **Sobre** | Problema resolvido, dashboard por viagem, armazenamento local |
| **Funcionalidades** | 6 módulos: Viagens, Gastos, Dashboard, Orçamento, Comprovantes, PDF |
| **Fluxo de Uso** | 4 etapas: Criar Viagem → Registrar Gastos → Dashboard → Exportar PDF |
| **Stack Técnica** | Frontend, Backend e Infraestrutura com descrições técnicas |
| **Arquitetura** | Diagrama em camadas: Client → Express API → Supabase |
| **Destaques de Código** | 4 snippets reais: Auth Middleware, Dashboard, Upload Paralelo, Export PDF |

---

## 🚀 Como Rodar

**Sem nenhuma dependência ou instalação.** Basta abrir o arquivo:

```bash
# Opção 1 — abrir direto no navegador
index.html  →  duplo clique ou arrastar para o browser

# Opção 2 — servidor local simples (recomendado para evitar CORS)
npx serve .
# ou
python -m http.server 8080
# ou
npx live-server
```

> Requer conexão com internet para carregar as CDNs (GSAP, highlight.js, Google Fonts).

---

## 🗂️ Estrutura do Projeto

```
Sistema de Despesas/
├── index.html       # Estrutura HTML completa — todas as seções
├── style.css        # Estilos, tema escuro/claro, responsividade
├── main.js          # Todas as animações GSAP + interatividade
└── README.md        # Este arquivo
```

**Zero dependências de build.** Nenhum `package.json`, `node_modules` ou passo de compilação.

---

## ⚙️ Tecnologias do Showcase

| Tecnologia | Versão | Uso |
|---|---|---|
| **GSAP 3** | 3.12.5 | Animações de entrada, stagger, ScrollTrigger, timeline do hero |
| **ScrollTrigger** | plugin GSAP | Revelação de seções ao rolar |
| **highlight.js** | 11.9.0 | Syntax highlighting nos snippets de código |
| **Google Fonts** | — | Outfit (texto) + JetBrains Mono (código) |
| **HTML5 / CSS3** | — | Variáveis CSS, grid, flexbox, dark mode via `data-theme` |
| **Vanilla JS** | ES2020+ | Tabs, scroll, tema, eventos |

### Como o GSAP é utilizado

```javascript
// 1. Timeline sequencial no hero (entrada ao carregar a página)
const tl = gsap.timeline({ defaults: { ease: 'power3.out' } });
tl
  .fromTo('#heroBadge',  { opacity: 0, y: -14 }, { opacity: 1, y: 0, duration: 0.45 })
  .fromTo('.hero-title', { opacity: 0, y: 28  }, { opacity: 1, y: 0, duration: 0.55 }, '-=0.20')
  .fromTo('#heroMockup', { opacity: 0, x: 36  }, { opacity: 1, x: 0, duration: 0.70 }, '-=0.40');

// 2. ScrollTrigger — revela seções ao entrar na viewport
ScrollTrigger.create({
  trigger: el, start: 'top 88%', once: true,
  onEnter: () => gsap.fromTo(el,
    { opacity: 0, y: 34, scale: 0.96 },
    { opacity: 1, y: 0,  scale: 1, duration: 0.65, ease: 'power3.out' }
  ),
});

// 3. Stagger em cards — cada item entra com delay acumulado
gsap.fromTo('.arch-box',
  { opacity: 0, scale: 0.85 },
  { opacity: 1, scale: 1, stagger: 0.08, duration: 0.42, ease: 'back.out(1.4)' }
);
```

> **Nota técnica:** todos os tweens usam `fromTo()` (não `from()`) porque os elementos começam com `opacity: 0` no CSS. O `gsap.from()` leria o valor atual do CSS como destino — resultando em animação de 0 → 0 (invisível). O `fromTo()` especifica explicitamente os dois estados.

---

## 🏗️ O Sistema Original

O showcase explica um sistema full-stack real com a seguinte stack:

### Frontend
- **React 18** + **CRA** — SPA com React Router v6
- **Firebase 10** — Autenticação client-side (email e Google)
- **Recharts 2** — `PieChart` + `BarChart` com `ResponsiveContainer`
- **jsPDF + AutoTable** — Exportação de relatórios PDF no cliente
- **React Hook Form** — Formulários com validação performática
- **date-fns + Axios** — Datas e cliente HTTP com interceptor de token
- **React Hot Toast** — Notificações de feedback

### Backend
- **Node.js** + **Express** — API REST modular (3 routers: trips, expenses, profile)
- **Firebase Admin SDK** — Verificação de ID tokens no servidor
- **Supabase JS SDK** — PostgreSQL + Storage via API REST
- **Multer** — Upload multipart em memória (5 MB por arquivo, até 5 por gasto)
- **Helmet + CORS** — Headers de segurança e origens permitidas

### Banco de Dados / Infraestrutura
- **Firebase Auth** — Identity provider com JWT nativo
- **Supabase (PostgreSQL)** — Tabelas `trips` + `expenses` com RLS
- **Supabase Storage** — Bucket `receipts` para comprovantes organizados por usuário
- **Vercel** — Deploy frontend (`travellogg`)
- **Render** — Deploy backend Node.js (health check em `/health`)

---

## 🔄 Fluxo de Uso

```
  [Usuário]
     │
     ▼
Cria Viagem
(origem, destino, datas, veículo, orçamento)
     │
     ▼
Registra Gastos ──────► categoria + valor + meio de pagamento
     │                   + até 5 fotos de comprovante
     │
     ▼
Acompanha Dashboard
├── PieChart por categoria
├── BarChart últimos 7 dias (ou período customizado)
├── Barra de orçamento com alerta de cor
│     ├── Verde  : < 80% do orçamento
│     ├── Amarelo: 80–99%
│     └── Vermelho: excedido
└── Resumo por meio de pagamento
     │
     ▼
Encerra Viagem
     │
     ▼
Exporta PDF ──────────► Tabela de gastos por categoria
                         + Resumo do dashboard (opcional)
                         + Comprovantes (opcional)
                         + Campo de observações para assinatura
```

### Status de Viagem

```
active  →  completed  (encerrada manualmente pelo usuário)
active  →  cancelled  (cancelada — fica visível, pode ser excluída)
```

---

## 🔒 Middleware de Autenticação Firebase

```javascript
// backend/src/middleware/auth.js
// Verifica o Firebase ID Token e injeta req.userId + req.userName

const admin = require('../config/firebase');

module.exports = async (req, res, next) => {
  const authHeader = req.headers.authorization;

  if (!authHeader?.startsWith('Bearer ')) {
    return res.status(401).json({ error: 'Token de autenticação não fornecido.' });
  }

  try {
    const token   = authHeader.split('Bearer ')[1];
    const decoded = await admin.auth().verifyIdToken(token);
    req.userId   = decoded.uid;
    req.userName = decoded.name || decoded.email?.split('@')[0] || decoded.uid;
    next();
  } catch {
    res.status(401).json({ error: 'Token inválido ou expirado.' });
  }
};

// Uso nas rotas — todos os endpoints protegidos:
router.use(auth);                      // trips, expenses, profile
router.get('/',  async (req, res) => { /* req.userId disponível */ });
router.post('/', async (req, res) => { /* req.userId + req.userName */ });
```

---

## 📊 Dashboard — Lógica de Orçamento e Gráficos

```javascript
// src/components/expenses/DashboardPage.jsx

// Percentual do orçamento e cor dinâmica
const pct    = Math.min((grandTotal / budget) * 100, 100);
const barColor = pct >= 100 ? '#ef4444'   // vermelho — excedido
               : pct >= 80  ? '#f59e0b'   // amarelo  — alerta
               :              '#10b981';  // verde    — ok

// Totais por categoria para o PieChart (Recharts)
const byCategory = CATEGORIES.map((cat) => {
  const total = filteredExpenses
    .filter((e) => e.category === cat.value)
    .reduce((sum, e) => sum + Number(e.amount), 0);
  return { ...cat, total };
}).filter((c) => c.total > 0);

// BarChart — últimos 7 dias
const barData = Array.from({ length: 7 }, (_, i) => {
  const d = new Date();
  d.setDate(d.getDate() - (6 - i));
  const key   = d.toISOString().split('T')[0];
  const label = d.toLocaleDateString('pt-BR', { weekday: 'short' });
  const total = expenses
    .filter((e) => e.date === key)
    .reduce((s, e) => s + Number(e.amount), 0);
  return { label, total };
});
```

---

## 📐 Arquitetura do Sistema

```
┌──────────────────────────────────────────────────┐
│                  CLIENT LAYER                    │
│                                                  │
│   React 18 (CRA)    React Router v6              │
│   Firebase 10 SDK   Recharts 2                   │
│   jsPDF + AutoTable Axios     React Hook Form    │
└────────────────────┬─────────────────────────────┘
                     │ HTTPS + Firebase ID Token (Bearer)
┌────────────────────▼─────────────────────────────┐
│               API LAYER (Express)                │
│                                                  │
│   Firebase Admin Middleware (verifyIdToken)      │
│   req.userId ← decoded.uid                       │
│                                                  │
│   /api/trips       /api/expenses                 │
│   /api/profile     Multer Upload (5 MB × 5)      │
│   Helmet           CORS (whitelist)              │
└────────────────────┬─────────────────────────────┘
                     │ Supabase JS SDK
┌────────────────────▼─────────────────────────────┐
│            DATA LAYER (Supabase)                 │
│                                                  │
│   PostgreSQL — trips      (status, budget, route)│
│   PostgreSQL — expenses   (amount, category, ...) │
│   Storage    — receipts   (fotos organizadas por │
│                            nome de usuário)      │
│   RLS policies (Row Level Security)              │
└──────────────────────────────────────────────────┘

Deploy:
  Frontend ──► Vercel  (travellogg, auto-deploy)
  Backend  ──► Render  (via render.yaml, /health check)
  Database ──► Supabase Cloud
```

---

## 🎨 Design System

| Token | Valor | Uso |
|---|---|---|
| `--azul` | `#6366f1` | Cor primária, botões, links ativos |
| `--azul-dark` | `#4f46e5` | Hover nos botões primários |
| `--amarelo` | `#f59e0b` | Destaque, gradiente do título hero |
| `--bg` | `#f8f9fc` | Fundo da página |
| `--text` | `#1e293b` | Texto principal |
| `--success` | `#10b981` | Orçamento ok, status concluído |
| `--warn` | `#f59e0b` | Orçamento ≥ 80%, alertas |
| `--danger` | `#ef4444` | Orçamento excedido |

**Dark mode** via `data-theme="dark"` no `<html>` com todas as variáveis redefinidas. Persistido em `localStorage`.

---

## 📄 Licença

Este projeto de showcase é de código aberto. O sistema original (Travellogg) é proprietário.

---

<div align="center">
  <sub>Showcase estático · GSAP 3 + HTML/CSS/JS puro · Sem build necessário</sub>
</div>
