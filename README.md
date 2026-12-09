# Segundo Cérebro — Python para Análise de Dados

Projeto do bootcamp **Accenture – Python para Análise e Automação de Dados** (DIO), criado em 09/12/2026 com o **NotebookLM (Gemini Notebook)**, a ferramenta de IA do Google que responde com base apenas nas fontes do notebook e cita cada informação.

> 🔗 **Notebook (acesso por link):** https://notebook.google.com/notebook/9a0145c8-5b0a-4205-b735-2253a609f98d

## 🎯 Tema e objetivo

Tema: **Python para Análise de Dados**.

Objetivo: construir um "segundo cérebro" — um espaço único de estudo em português, para quem está começando em análise de dados, reunindo fontes confiáveis, respostas citadas e materiais de estudo gerados por IA (mapa mental, slides, guia de estudos e resumo em áudio) sobre as três bibliotecas-base do ecossistema: **pandas**, **NumPy** e **Matplotlib**.

## 📚 Fontes utilizadas (8 fontes ativas)

As fontes foram escolhidas por serem documentação oficial ou tutoriais de referência, mantidos pelos próprios projetos ou por plataformas de ensino reconhecidas — por isso confio nelas:

| Fonte | Por que confio |
|---|---|
| [O tutorial do Python — Documentação Python 3.15.3](https://docs.python.org/pt-br/3/tutorial/) | Documentação oficial do Python, em português |
| [10 minutes to pandas — pandas 3.1.2 documentation](https://pandas.pydata.org/docs/user_guide/10min.html) | Documentação oficial do pandas |
| [NumPy: the absolute basics for beginners — NumPy v2.5 Manual](https://numpy.org/doc/stable/user/absolute_beginners.html) | Documentação oficial do NumPy |
| [Quick start guide — Matplotlib 3.11.2 documentation](https://matplotlib.org/stable/users/explain/quick_start.html) | Documentação oficial do Matplotlib |
| [Learn Python — Kaggle](https://www.kaggle.com/learn/python) | Curso gratuito da Kaggle, plataforma de dados reconhecida |
| Complete Python Pandas Data Science Tutorial! (2025 Updated Edition) — vídeo no YouTube | Tutorial prático atualizado de pandas |
| Pandas para Iniciantes: Como Analisar Dados em Python em 20 MINUTOS — vídeo no YouTube | Tutorial introdutório em português |
| Aprenda Análise de Dados com Python em 10min (para Iniciantes) — vídeo no YouTube | Tutorial rápido em português |

> ⚠️ A fonte Real Python (https://realpython.com/python-data-analysis/) foi tentada, mas o NotebookLM não conseguiu importá-la ("Não foi possível importar esta página da Web devido a restrições de fonte"), por isso ela **não** faz parte das fontes ativas.

## 🧭 Diretriz dada ao notebook

> "Comporte-se como um especialista em Python para análise de dados. Responda sempre em português, com base apenas nas fontes deste notebook, citando a fonte de cada informação. Explique com exemplos práticos de código Python usando pandas, NumPy e Matplotlib, e organize as respostas de forma didática para quem está começando em análise de dados."

## 💬 Perguntas feitas e respostas (resumo)

Todas as respostas foram dadas pelo notebook com citações das fontes acima.

### 1. Visão geral das bibliotecas

O notebook apresentou as três bibliotecas principais: **NumPy** (arrays e cálculos científicos de alta performance), **pandas** (tabelas — Series e DataFrames — para manipulação de dados) e **Matplotlib** (gráficos a partir de Figure e Axes), além de opções para programar sem instalar nada, como o Google Colab e o Jupyter Notebook.

*Fontes: Learn Python (Kaggle); Complete Python Pandas Data Science Tutorial; Pandas para Iniciantes; NumPy: the absolute basics for beginners; 10 minutes to pandas; Quick start guide — Matplotlib.*

### 2. Como carregar dados de um arquivo CSV com pandas?

```python
import pandas as pd

df = pd.read_csv("foo.csv")  # arquivo na mesma pasta do código
tabela = pd.read_csv("clientesbanco.csv", encoding="latin1")  # corrige acentos em arquivos em português
dados = pd.read_csv("music.csv", header=0)  # define a primeira linha como cabeçalho
display(tabela)  # exibe a tabela em notebooks
```

Também é possível carregar só algumas colunas (`usecols`), carregar direto de uma URL e depois limpar os dados com `dropna()` / `fillna()`.

*Fontes: Aprenda Análise de Dados com Python em 10min; Complete Python Pandas Data Science Tutorial; Pandas para Iniciantes.*

### 3. Como criar e manipular arrays no NumPy?

A estrutura central é o `ndarray`, criado com `np.array()`, `np.zeros()`, `np.ones()` ou `np.random.default_rng()`. Atributos como `ndim`, `shape` e `size` descrevem o array; indexação e slicing funcionam a partir do índice 0 — com atenção: o slicing retorna uma **view** (alterar a fatia altera o original; use `.copy()` para uma cópia independente). Há ainda `reshape()`, `transpose()`, `sort()`, `np.concatenate()`, broadcasting e agregações como `sum()`, `mean()` e `max()` por eixo.

*Fonte: NumPy: the absolute basics for beginners — NumPy v2.5 Manual.*

### 4. Como fazer gráficos com Matplotlib?

Todo gráfico é construído a partir de uma `Figure` (a figura inteira) que contém um ou mais `Axes` (a área onde os dados são desenhados), com `Axis` e `Artist` completando a estrutura. O estilo recomendado é o orientado a objetos:

```python
import matplotlib.pyplot as plt
import numpy as np

fig, ax = plt.subplots()   # cria Figure com um Axes
ax.plot([1, 2, 3, 4])      # desenha uma linha
plt.show()
```

O guia cobre personalização (cores, marcadores, títulos, legendas, grade), outros tipos de gráfico (`ax.hist`, `ax.bar`, `ax.scatter`), subplots (`plt.subplots(2, 2)`, `plt.subplot_mosaic`) e a integração com NumPy e com o `.plot()` do pandas.

*Fontes: Quick start guide — Matplotlib 3.11.2 documentation; NumPy: the absolute basics for beginners; 10 minutes to pandas.*

## 🧰 Materiais gerados no Estúdio

| Material | Arquivo / link |
|---|---|
| Mapa mental "Análise Dados Mapa Mental" | [`materiais/mapa-mental.png`](materiais/mapa-mental.png) |
| Apresentação de slides "A Refinaria de Dados" (13 slides) | [`materiais/browser-download-20261209T205700.267602276Z-1-A_Refinaria_de_Dados.pdf`](materiais/browser-download-20261209T205700.267602276Z-1-A_Refinaria_de_Dados.pdf) |
| Guia de estudos completo | [Google Docs — Guia de Estudos Completo: Análise de Dados e Computação Científica com Python, Pandas e NumPy](https://docs.google.com/document/d/1migXqnzoKeoAVMoygtDN_HDMZQkMaUguomrNmTe2u54/edit) |
| Resumo em Áudio "Como sair das planilhas travadas com Python" (28:48, Deep Dive) | [`materiais/browser-download-20261209T212117.856934662Z-3-Como_sair_das_planilhas_travadas_com_Python.m4a`](materiais/browser-download-20261209T212117.856934662Z-3-Como_sair_das_planilhas_travadas_com_Python.m4a) |

## 📁 Estrutura do repositório

```
.
├── README.md
└── materiais/
    ├── mapa-mental.png
    ├── browser-download-20261209T205700.267602276Z-1-A_Refinaria_de_Dados.pdf
    └── browser-download-20261209T212117.856934662Z-3-Como_sair_das_planilhas_travadas_com_Python.m4a
```

---

*Projeto do bootcamp Accenture – Python para Análise e Automação de Dados (DIO) · Desafio "Acelere sua aprendizagem com IA: explore o poder do NotebookLM" · Dezembro/2026.*
