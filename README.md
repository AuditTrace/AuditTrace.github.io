# AuditTrace — Site Público

Este repositório publica o frontend do **AuditTrace** na raiz oficial do GitHub Pages, **<https://audittrace.github.io/>**, por meio de GitHub Actions.

- **Código-fonte:** [`AuditTrace/core`](https://github.com/AuditTrace/core) (branch `main`). Este repositório não contém o código da aplicação: o workflow faz o checkout da `main` do core a cada publicação.
- **Publicação automática:** merges e pushes na `main` do `AuditTrace/core` disparam o workflow `Deploy AuditTrace to GitHub Pages` deste repositório, por meio do workflow `deploy-pages.yml` do core.
- **Publicação manual (alternativa):** quando necessário, abra **Actions → Deploy AuditTrace to GitHub Pages → Run workflow**, na branch `main`.
- **API demonstrativa:** hospedada no Render, em modo demonstrativo em memória. O build usa a variável `VITE_API_BASE_URL` deste repositório.

Mais detalhes sobre a infraestrutura de publicação estão no [README do AuditTrace/core](https://github.com/AuditTrace/core#demonstração-online-e-publicação).
