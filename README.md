# Dashboard público — Caso 01 (dados sintéticos)

Dashboard estático, autocontido e sem dependências externas, gerado a partir do
fixture sintético `evals/case-01-reactivacao/data/pedidos.csv`.

| Arquivo | Conteúdo |
| --- | --- |
| `index.html` | painel principal: KPIs, funil, orçamento, reconciliação, outlier e série mensal |
| `reports.html` | relatórios executivo, gerencial e técnico |
| `data.json` | todos os números usados pelo painel, para auditoria |

## Por que é público e seguro

- Dados 100% sintéticos; não há PII real.
- Nenhum e-mail é exibido; o painel mostra apenas `id_cliente`, inatividade,
  pedidos, receita e ticket.
- Gerado por `scripts/build_dashboard.py`; os números fecham com
  `evals/case-01-reactivacao/expected.json`.

## Reproduzir

```bash
uv run scripts/build_dashboard.py
uv run evals/case-01-reactivacao/verify_fixture.py
```

Publicação: GitHub Pages a partir da branch `main`, raiz do repositório público
`AlexandreLCY/projeto-padrao-dashboard`.
