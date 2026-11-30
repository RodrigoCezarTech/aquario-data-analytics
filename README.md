# 🦈 Aquário Municipal — Análise de Dados com Python

**Estudo de caso acadêmico simulado** · Ciência de Dados · Python · Pandas · Estatística

Projeto educacional desenvolvido em equipe (**Rodrigo, Danilo, Pamela e João**), baseado no material do **Prof. Luyz Chiavini**. A análise investiga as relações entre temperatura da água, oxigênio dissolvido, amônia, ruído, visitação e ocorrências veterinárias em quatro recintos aquáticos.

> **Importante:** esta é uma simulação didática. Não se trata de auditoria realizada para um aquário real. Correlação estatística **não comprova causalidade**, nem confirma sozinha defeito em um equipamento.

## 🎯 O problema e o objetivo da investigação

O estudo apresenta um cenário simulado em que tubarões e organismos de recifes exibem sinais de alteração no bem-estar, como letargia e recusa alimentar. A equipe foi desafiada a investigar **três hipóteses**: problemas de alimentação/filtragem, redução do oxigênio associada ao aquecimento da água e possível influência do ruído provocado pela visitação.

O objetivo foi **comparar essas hipóteses com dados**, identificar riscos por recinto e recomendar ações preventivas — e não declarar uma causa definitiva sem inspeções técnicas e avaliação veterinária.

## 🔎 Como analisamos as informações

Usamos **Python e Pandas** no Google Colab para carregar quatro fontes: **1.440 medições de qualidade da água, 180 registros diários de visitação, quatro cadastros de recintos e 208 ocorrências veterinárias**. Com `read_csv()` e `read_json()`, abrimos as tabelas; com `info()`, `isna()` e `describe()`, verificamos sua estrutura e fizemos a análise exploratória. Relacionamos os dados por **data** e **identificador do tanque** com `merge()`, aplicamos `cov()` e `corr()` e criamos visualizações com **Matplotlib e Seaborn**.

**O que descobrimos?** O tanque dos tubarões apresentou forte associação inversa entre temperatura e oxigênio; períodos de maior visitação estiveram associados a mais ruído; e os limites de oxigênio precisaram ser analisados separadamente para cada recinto. Os registros clínicos acrescentaram contexto, mas não permitiram atribuir uma causa única às ocorrências.

**Como o problema foi encaminhado?** A análise orientou recomendações de inspeção dos chillers, reforço da oxigenação e dos alertas, monitoramento acústico e investigação complementar da filtragem. **Essas medidas foram propostas, não implementadas ou comprovadamente resolvidas neste estudo.**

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

**Descoberta:** temperatura e oxigênio apresentaram forte associação inversa (r = −0,932). O gráfico também auxilia a observar relações de amônia e turbidez.

### 2. Temperatura × oxigênio — dispersão e regressão
A linha tracejada indica **6,0 mg/L**, limite mínimo cadastrado para o tanque dos tubarões.

![Dispersão de temperatura e oxigênio](graficos/02_temperatura_oxigenio.png)

**Descoberta:** 56 das 360 medições do TQ-01 ficaram abaixo do mínimo de oxigênio cadastrado. O padrão sugere investigar refrigeração e aeração, sem comprovar falha mecânica.

### 3. Média de visitantes × nível de ruído por dia da semana
![Barras e linha: visitantes e ruído por dia da semana](graficos/03_visitantes_ruido.png)

**Descoberta:** os dias de maior movimento, sobretudo fins de semana, tenderam a apresentar maior ruído (correlação diária r = +0,990). Esse é um sinal para investigar o efeito do fluxo de público e monitorar o ambiente.

### 4. Boxplot de oxigênio por recinto
As marcas vermelhas indicam os **limites mínimos biológicos específicos** de cada recinto.

![Boxplot de oxigênio por tanque](graficos/04_boxplot_oxigenio.png)

**Descoberta:** a distribuição do oxigênio varia entre os tanques; foram identificadas 196 medições fora das faixas cadastradas, das quais 78 no TQ-02 e 56 no TQ-01. Cada recinto exige seus próprios limites de referência.

## 📋 Relatório técnico

[📄 Abrir relatório executivo em PDF](relatorio/Relatorio_Executivo_Aquario_SP.pdf) · [📝 Abrir versão Word (DOCX)](relatorio/Relatorio_Executivo_Aquario_SP.docx)

Relatório da atividade disponibilizado em **PDF e Word**, com fonte Arial 12, os quatro gráficos e as respostas técnicas, preservando o modelo solicitado pelo professor.

## 🧪 Notebook e metodologia

[📓 Ver o notebook no GitHub](notebooks/Auditoria_Aquario_Python.ipynb) · [▶ Executar no Google Colab](https://colab.research.google.com/github/RodrigoCezarTech/aquario-data-analytics/blob/main/notebooks/Auditoria_Aquario_Python.ipynb)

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
├── Relatorio_Executivo_Aquario_SP.pdf
│   └── Relatorio_Executivo_Aquario_SP.docx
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
