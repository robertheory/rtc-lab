# Contribuindo

Obrigado pelo interesse. Ao participar, siga o [Código de Conduta](CODE_OF_CONDUCT.md).

Cenários do catálogo: [docs/contribuindo.md](docs/contribuindo.md).

## Setup

Detalhes no [README](README.md#5-pré-requisitos). Resumo:

```bash
git clone --recurse-submodules https://github.com/robertheory/rtc-lab.git
cd rtc-lab
docker compose up --build
```

http://localhost

## Onde mexer

| Área | Caminho |
|---|---|
| Interface | `apps/web/` |
| Cenários | `apps/web/public/scenarios/` |
| Docs | `README.md`, `docs/` |
| Testes | `tests/` |
| Docker | `infrastructure/`, `docker-compose.yml` |

**Não altere** o código em `services/` (submodules dos motores oficiais). Bugs nesses motores → repositórios da Receita no [README](README.md#4-motores-oficiais).

## Pull request

1. Fork, branch a partir de `main`.
2. Commits no estilo Conventional Commits (`feat:`, `fix:`, `docs:`, …), em português.
3. Abra o PR com o template.

Checklist:

- [ ] Descrição clara no PR
- [ ] Sem mudanças em `services/`
- [ ] Cenários validados com `cd tests && npm ci && npm run integration` (se aplicável)
- [ ] Textos em português; sem dados pessoais

Vulnerabilidades: [SECURITY.md](SECURITY.md).
