# Segundo cérebro: Python e análise de dados

Este repositório guarda o meu material de estudo de Python para análise de dados. A ideia é simples: sair das planilhas travadas e passar a resolver as coisas com código.

Aqui tem 7 notebooks, do básico até a análise completa de um conjunto de dados, os scripts em Python com as mesmas análises e os arquivos de dados usados nos exercícios.

## O que eu estudei

Os notebooks seguem esta ordem:

- `00_primeiros_passos_pandas.ipynb` — primeiros passos com pandas e como ler um CSV
- `01_limpeza_dados.ipynb` — limpeza de dados: datas, valores, valores em branco e duplicados
- `02_groupby_pivot.ipynb` — groupby, tabelas dinâmicas e perguntas com dados
- `03_visualizacao_dados.ipynb` — gráficos com matplotlib e seaborn
- `04_analise_kaggle_dataset.ipynb` — análise com um dataset da Kaggle
- `05_analise_dataset_repositorio.ipynb` — análise com um dataset do repositório
- `06_analise_completa_projeto.ipynb` — análise completa, do começo ao fim

Os scripts `00_primeiros_passos.py` até `06_analise_completa.py` fazem a mesma coisa que os notebooks, mas em Python puro, para rodar direto no terminal.

## Dados

- `datasets/vendas_supermercado.csv` — 1000 vendas do supermercado
- `datasets/vendas_ecommerce.csv` — 1000 vendas de e-commerce
- `relatorio_vendas_inconsistentes.csv` — 28 problemas encontrados na limpeza dos dados

## Áudio

Também tem um áudio, "Como sair das planilhas travadas com Python", em `materiais/Como-sair-das-planilhas-travadas-com-Python.m4a`.

Ele foi gerado por IA no NotebookLM, com vozes sintéticas, e não é a minha voz. Deixei ele aqui como material de estudo.

[Ouvir o áudio](materiais/Como-sair-das-planilhas-travadas-com-Python.m4a)

## Como rodar

Precisa de Python 3.10 ou mais novo.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

No Windows, o comando para ativar o ambiente é `.venv\Scripts\activate`.

Para abrir os notebooks:

```bash
jupyter notebook
```

Para rodar um script direto no terminal:

```bash
python scripts/00_primeiros_passos.py
```

## Tecnologias

- Python 3.10+
- pandas, NumPy, matplotlib, seaborn e openpyxl
- Jupyter Notebook

## O que eu aprendi

Estou aprendendo Python e análise de dados. Neste projeto, pratiquei leitura e limpeza de dados, groupby, tabelas dinâmicas e gráficos. Também aprendi a organizar o trabalho em notebooks e scripts, e a documentar o que foi feito.
