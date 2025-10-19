# Pipeline de Tratamento de Dados — Seguro de Carros

Autora: Raiane Araujo Brandão

## Descrição

Este projeto tem como objetivo construir um pipeline de tratamento de dados para o conjunto de informações sobre seguros de carros. O foco está em garantir a qualidade, consistência e padronização dos dados antes da etapa de análise exploratória (EDA) e modelagem preditiva.

O processo segue uma abordagem estruturada de tratamento, envolvendo desde a inspeção inicial até a geração e salvamento das bases finais limpas.

## Etapas do Pipeline
1. Carregamento dos Dados

Os arquivos CSV originais são importados da camada Bronze, que contém os dados brutos.
Foram inspecionados tipos de variáveis, estrutura das colunas e presença de inconsistências.

2. Limpeza e Padronização

Normalização dos nomes das colunas para letras minúsculas e underscores.

Tratamento de valores nulos conforme o tipo de dado (média, mediana ou categoria padrão).

Remoção de duplicatas e correção de registros inconsistentes.

Conversão de tipos de dados e padronização de unidades.

3. Engenharia de Dados

Criação de variáveis derivadas, como a idade do carro a partir do ano de fabricação.

Ajuste de escalas e conversões numéricas quando necessário.

4. Salvamento das Bases

Silver: versão intermediária com os dados tratados e prontos para análise exploratória.

Gold: versão final, com o conjunto de treino e teste prontos para modelagem.

## Metodologia

A metodologia aplicada segue boas práticas de engenharia de dados, priorizando:

Reprodutibilidade das etapas.

Transparência no tratamento aplicado.

Separação clara entre dados brutos, tratados e modeláveis.

## Estrutura de Pastas
```
project_root/
│
├── database/
│   ├── bronze/        # Dados originais (CSV brutos)
│   ├── silver/        # Dados tratados e padronizados
│   └── gold/          # Dados finais prontos para modelagem
│
├── docs/              # Documentação do projeto
└── pipeline_tratamento_dados.ipynb
```

## Tecnologias Utilizadas

Python 3.13

Pandas

NumPy

Matplotlib / Seaborn

Jupyter Notebook

## Resultado Final

Ao final do processo, o pipeline gera bases de dados consistentes, limpas e prontas para uso em análises exploratórias e algoritmos de aprendizado de máquina, assegurando qualidade e rastreabilidade em todas as etapas.