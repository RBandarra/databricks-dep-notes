# databricks-dep-notes

Caderno de estudo público para a certificação Databricks Certified Data Engineer Professional, gerado com [Zensical](https://zensical.org) e publicado no GitHub Pages.

## Correr localmente

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install zensical
zensical serve   # http://localhost:8000, com recarregamento automático
```

## Publicar

1. Cria o repositório no GitHub e faz push deste conteúdo para `main`.
2. Em **Settings → Pages**, escolhe **GitHub Actions** como fonte.

Cada push para `main` reconstrói e publica o site em `https://RBandarra.github.io/databricks-dep-notes/`.
