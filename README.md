# 🦈 Auditoria de Dados — Aquário Municipal

**Estudo de caso acadêmico simulado** | Python • Pandas • Estatística • Visualização de Dados

Este projeto investiga a relação entre qualidade da água, temperatura, oxigênio dissolvido, visitação, ruído e bem-estar animal em quatro recintos aquáticos. O objetivo é aplicar análise exploratória de dados, estatística e visualização para apoiar a tomada de decisão.

> **Importante:** este é um **estudo de caso acadêmico simulado**. Não representa uma auditoria contratada nem dados reais de uma instituição específica.

## 🎥 Vídeo de apresentação

- [Assistir ao vídeo da apresentação](apresentacao/Video_Aquario_Municipal.mp4)

## 📄 Relatório executivo

- [Abrir relatório em PDF](relatorio/Relatorio_Executivo_Aquario.pdf)

## 📊 Principais resultados

| Relação analisada | Correlação de Pearson |
|---|---:|
| Temperatura × Oxigênio dissolvido (TQ-01) | -0,932 |
| Visitantes × Ruído médio | +0,990 |
| Visitantes × Receita | +0,996 |

A associação entre aquecimento e redução do oxigênio reforça a prioridade de investigar refrigeração e aeração. A relação entre visitação e ruído também é forte e pode representar um fator agravante de estresse.

## 🖼️ Gráficos do projeto

### 1) Heatmap de correlação
![Heatmap de correlação](graficos/01_heatmap_correlacao.png)

### 2) Temperatura x Oxigênio dissolvido
![Temperatura x Oxigênio](graficos/02_temperatura_oxigenio.png)

### 3) Impacto da visitação no ruído acústico
![Visitantes x Ruído](graficos/03_visitantes_ruido.png)

### 4) Boxplot de oxigênio por recinto
![Boxplot de Oxigênio](graficos/04_boxplot_oxigenio.png)

## 🧠 Tecnologias utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook / Google Colab

## 📁 Estrutura do projeto

```text
aquario-data-analytics/
├── README.md
├── notebooks/
│   └── Auditoria_Aquario_Python.ipynb
├── graficos/
│   ├── 01_heatmap_correlacao.png
│   ├── 02_temperatura_oxigenio.png
│   ├── 03_visitantes_ruido.png
│   └── 04_boxplot_oxigenio.png
├── apresentacao/
│   └── Video_Aquario_Municipal.mp4
├── relatorio/
│   └── Relatorio_Executivo_Aquario.pdf
├── requirements.txt
└── .gitignore
```

## ▶️ Como executar

1. Crie um ambiente Python ou abra no Google Colab.
2. Instale as dependências:

```bash
pip install -r requirements.txt
```

3. Abra o notebook em `notebooks/Auditoria_Aquario_Python.ipynb`.

## 👨‍💻 Autoria

Projeto desenvolvido por **RodrigoCezarTech** e equipe, com foco em portfólio de análise de dados.

GitHub: https://github.com/RodrigoCezarTech
