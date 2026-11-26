# Caxanga-Restaurante

Site do **Restaurante Caxangá – O melhor da Pipa** (Largo São Sebastião, 12 – Tibau do Sul/RN).

Site estático (HTML + CSS + JS puro), sem etapa de build.

## Estrutura

```
.
├── index.html        # página principal
├── assets/
│   └── img/          # fotos e logo
├── vercel.json       # configuração de deploy (cache, headers)
└── README.md
```

## Rodar localmente

```bash
python3 -m http.server 8000
# abrir http://localhost:8000
```

## Deploy no Vercel

1. Em <https://vercel.com/new>, importe o repositório `Caxanga-Restaurante`.
2. **Framework Preset:** `Other` · **Build Command:** vazio · **Output Directory:** vazio (raiz).
3. Clique em **Deploy**. Cada push na `main` gera um novo deploy automaticamente.

Ou pela CLI:

```bash
npm i -g vercel
vercel        # preview
vercel --prod # produção
```
