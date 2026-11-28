# 🦈 Auditoria de Dados — Aquário Municipal

**Estudo de caso acadêmico simulado** | Python • Pandas • Estatística • Visualização de Dados

Investigação sobre a relação entre qualidade da água, temperatura, oxigênio dissolvido, visitação, ruído e bem-estar animal em quatro recintos aquáticos. Projeto educacional desenvolvido em equipe por Rodrigo e Danilo. **Não representa auditoria contratada ou dados reais de um aquário.**

## Principais achados

| Relação | Correlação de Pearson |
|---|---:|
| Temperatura × oxigênio dissolvido (TQ-01) | −0,932 |
| Visitantes × ruído médio | +0,990 |
| Visitantes × receita | +0,996 |

A associação entre aquecimento e redução de oxigênio apoia a investigação das condições de refrigeração e aeração. Visitação e ruído também apresentam forte associação. **Correlação não demonstra causalidade nem comprova falha de um chiller.**

## Ferramentas e competências

- Python, Pandas, NumPy, Matplotlib, Seaborn e Google Colab
- Importação CSV e JSON, `.describe()`, `.cov()`, `.corr()`
- Gráfico de calor, dispersão e regressão, comparação por dia da semana e boxplot
- Interpretação de indicadores e recomendações operacionais

## Arquivos

- [Notebook Python](notebooks/Auditoria_Aquario_Python.ipynb) — análise exploratória e gráficos.
- [requirements.txt](requirements.txt) — dependências de execução.

## Dados e reprodução

O material acadêmico original disponibiliza quatro bases: `qualidade_agua.csv`, `visitacao_diaria.csv`, `tanques_recintos.json` e `ocorrencias_veterinarias.json`.

**Fonte e créditos:** [Case Aquário — Prof. Luyz Chiavini](https://github.com/ChiaviniK/case-aquario-dados).

Os dados são obtidos diretamente do repositório de origem durante a execução do notebook. Evitamos republicar as bases e o template do professor enquanto não houver confirmação dos termos de redistribuição.

Abra o notebook no Google Colab ou use Jupyter e instale as dependências:

```bash
pip install -r requirements.txt
```

Depois execute todas as células. Os gráficos são gerados com as medições de origem.

## Recomendações operacionais

1. Avaliar capacidade e redundância de refrigeração, com verificação dos logs dos chillers.
2. Monitorar continuamente oxigênio e adotar aeração suplementar orientada por limites por recinto.
3. Reduzir ruído e distribuir o fluxo de visitantes sem interromper integralmente a operação.

## Sobre

Portfólio de [RodrigoCezarTech](https://github.com/RodrigoCezarTech), com foco em análise de dados e comunicação de resultados.