# 🦈 Aquário Municipal — Análise de Dados com Python

**Estudo de caso acadêmico simulado** · Ciência de Dados · Python · Pandas · Estatística

Projeto educacional desenvolvido em equipe (**Rodrigo, Danilo, Pamela e João**), baseado no material do **Prof. Luyz Chiavini**. A análise investiga as relações entre temperatura da água, oxigênio dissolvido, amônia, ruído, visitação e ocorrências veterinárias em quatro recintos aquáticos.

> **Importante:** esta é uma simulação didática. Não se trata de auditoria realizada para um aquário real. Correlação estatística **não comprova causalidade**, nem confirma sozinha defeito em um equipamento.

## 🎥 Vídeo de apresentação

[▶ Assistir à apresentação do projeto (MP4)](apresentacao/Video_Aquario_Municipal.mp4)

## 📊 Principais resultados

| Relação analisada | Correlação de Pearson |
| --- | ---: |
| Temperatura × oxigênio dissolvido (TQ-01) | **−0,932** |
| Total de visitantes × ruído médio | **+0,990** |
| Total de visitantes × receita | **+0,996** |

Os resultados apontam uma associação muito forte entre temperatura elevada e menor oxigenação no tanque dos tubarões, além de uma relação muito forte entre fluxo de visitantes e ruído. É necessário investigar os registros operacionais para identificar causas efetivas.

## 📈 Visualizações

### 1. Heatmap — matriz de correlação no TQ-01
![Heatmap das variáveis físico-químicas](graficos/01_heatmap_correlacao.png)

### 2. Temperatura × oxigênio — dispersão e regressão
A linha tracejada indica **6,0 mg/L**, limite mínimo cadastrado para o tanque dos tubarões.

![Dispersão de temperatura e oxigênio](graficos/02_temperatura_oxigenio.png)

### 3. Média de visitantes × nível de ruído por dia da semana
![Barras e linha: visitantes e ruído por dia da semana](graficos/03_visitantes_ruido.png)

### 4. Boxplot de oxigênio por recinto
As marcas vermelhas indicam os **limites mínimos biológicos específicos** de cada recinto.

![Boxplot de oxigênio por tanque](graficos/04_boxplot_oxigenio.png)

## 📋 Relatório executivo

[📄 Abrir relatório em Word (DOCX)](relatorio/Relatorio_Executivo_Aquario.docx)

O documento está disponibilizado em formato Word para consulta. Uma versão PDF ainda não está hospedada neste repositório.

## 🧪 Notebook e metodologia

[📓 Abrir notebook — Auditoria_Aquario_Python.ipynb](notebooks/Auditoria_Aquario_Python.ipynb)

- Leitura de dados `CSV` e `JSON` com Pandas
- Estatística descritiva (`.describe()`), covariância (`.cov()`) e correlação de Pearson (`.corr()`)
- Visualização com Matplotlib e Seaborn
- Comparação de resultados com limites biológicos específicos de cada recinto
- Cruzamento de medições físico-químicas, visitação e registros clínicos

O notebook busca os arquivos originais diretamente da fonte educacional, sem duplicar as bases neste repositório.

**Como executar:** abra o notebook no Google Colab e escolha **Ambiente de execução → Executar tudo**. O notebook carrega automaticamente as quatro bases diretamente do repositório original do professor (é necessário acesso à internet). Se os quatro arquivos estiverem na pasta local `dados/` ou na pasta de execução, eles serão utilizados em vez dos URLs. Para uso local, instale as dependências com `pip install -r requirements.txt`.

## 🗂️ Estrutura do repositório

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
│   └── Relatorio_Executivo_Aquario.docx
├── requirements.txt
└── .gitignore
```

## 💡 Recomendações avaliadas no estudo

1. Investigar a capacidade e a redundância de refrigeração e examinar os registros dos chillers.
2. Monitorar continuamente o oxigênio dissolvido e avaliar aeração suplementar automatizada.
3. Atenuar a poluição sonora e distribuir melhor o fluxo de visitantes, mantendo a operação.

## 📚 Créditos

- **Autores da equipe:** Rodrigo, Danilo, Pamela e João.
- **Material de origem:** [Case Aquário — Prof. Luyz Chiavini](https://github.com/ChiaviniK/case-aquario-dados).
- **Portfólio:** [RodrigoCezarTech](https://github.com/RodrigoCezarTech).
