# FluентAI — Déploiement Vercel

## Structure du projet
```
fluentai/
├── api/
│   └── chat.js        ← Serverless function (backend sécurisé)
├── public/
│   └── index.html     ← Frontend (landing page + chat)
├── vercel.json        ← Config Vercel
└── package.json
```

## Déploiement en 5 étapes

### 1. Crée un compte Vercel
→ https://vercel.com/signup (gratuit, connecte-toi avec GitHub)

### 2. Installe Vercel CLI
```bash
npm install -g vercel
```

### 3. Upload ce dossier sur GitHub
- Va sur https://github.com/new
- Crée un repo "fluentai"
- Glisse-dépose ce dossier

### 4. Déploie sur Vercel
```bash
cd fluentai
vercel
```
ou connecte ton repo GitHub directement sur vercel.com → "Add New Project"

### 5. Ajoute ta clé API Anthropic
Dans Vercel Dashboard → ton projet → **Settings** → **Environment Variables** :

| Name | Value |
|------|-------|
| `ANTHROPIC_API_KEY` | `sk-ant-api03-...` (ta clé depuis console.anthropic.com) |

Clique **Save** puis **Redeploy**.

---

## Obtenir ta clé API Anthropic
1. Va sur https://console.anthropic.com
2. **API Keys** → **Create Key**
3. Copie la clé (commence par `sk-ant-`)

---

## Ton site sera en ligne à :
`https://fluentai-xxx.vercel.app`

## Personnaliser le domaine (optionnel)
Dans Vercel → **Domains** → ajoute ton propre domaine (ex: `fluentai.ru`)
