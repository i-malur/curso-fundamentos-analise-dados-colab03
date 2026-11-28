# FUNDAMENTOS DE ANÁLISE DE DADOS E INTRODUÇÃO A IA - Análise de Dados — Plataforma de Streaming

Projeto desenvolvido durante o curso **Fundamentos de Inteligência Artificial e Análise de Dados**, do SENAI, com foco na utilização das bibliotecas NumPy e Pandas para manipulação, exploração e interpretação de dados.

A atividade simula o trabalho de uma pessoa analista de dados em uma plataforma fictícia de streaming musical, com o objetivo de compreender o comportamento dos usuários, identificar padrões de consumo e investigar o cancelamento de assinaturas (*churn*).

## 🎯 Objetivo

Explorar uma base de dados sintética com 1.000 usuários para responder perguntas relacionadas ao funcionamento da plataforma, como:

- Quais planos possuem mais assinantes?
- Quais usuários apresentam maior frequência de utilização?
- Como se comporta o consumo musical entre os diferentes planos?
- Qual grupo apresenta maior índice de cancelamento?
- Existe alguma relação entre a avaliação do aplicativo e o cancelamento?

## 🔍 Etapas desenvolvidas

- **Manipulação de arrays:** criação, conversão e operações matemáticas utilizando NumPy.
- **Estatística descritiva:** cálculo de soma, média, valores máximos e mínimos e desvio padrão.
- **Criação de DataFrames:** organização de informações em estruturas tabulares com Pandas.
- **Leitura de arquivos CSV:** importação e exploração de conjuntos de dados.
- **Seleção e filtragem:** identificação de registros de acordo com condições específicas.
- **Agrupamento de dados:** utilização de `groupby()` para comparar diferentes grupos de usuários.
- **Contagem e agregação:** aplicação de `value_counts()`, `count()`, `mean()` e outras funções.
- **Análise de churn:** investigação das taxas de cancelamento por plano de assinatura.
- **Interpretação dos resultados:** identificação de padrões e elaboração de conclusões a partir dos dados.

## 📊 Principais descobertas

A análise dos dados permitiu identificar alguns resultados interessantes:

| Indicador | Resultado |
|---|---:|
| Total de usuários | 1.000 |
| Usuários ativos (não cancelaram) | 941 |
| Usuários que cancelaram | 59 |
| Taxa geral de cancelamento | 5,9% |
| Plano mais utilizado | Individual |
| Participação do plano Individual | 38,1% |

### Taxa de cancelamento por plano

| Plano | Cancelamento |
|---|---:|
| Gratuito | 11,32% |
| Individual | 4,99% |
| Família | 4,18% |
| Estudante | 3,57% |

Os resultados mostram uma taxa de cancelamento mais elevada entre os usuários do plano gratuito, indicando um possível ponto de investigação para a plataforma.

Esses dados representam uma análise descritiva de uma base sintética e não permitem, isoladamente, determinar as causas dos cancelamentos.

## 🛠️ Tecnologias utilizadas

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)

## 📚 Principais conceitos praticados

**NumPy**
- Arrays e operações vetorizadas.
- Operações matemáticas.
- Média, soma, máximo e mínimo.
- Desvio padrão e dispersão dos dados.

**Pandas**
- Series e DataFrames.
- Importação de arquivos CSV.
- Seleção de colunas e linhas.
- Filtros condicionais.
- Agrupamentos com `groupby()`.
- Contagem com `value_counts()`.
- Cálculo de médias e porcentagens.

## 🎓 Sobre o desenvolvimento

Projeto desenvolvido como parte das atividades práticas do curso **Fundamentos de Inteligência Artificial e Análise de Dados — SENAI**.

O notebook tem finalidade educacional e utiliza dados sintéticos para exercitar conceitos fundamentais de análise e manipulação de dados.

## 👩‍💻 Autora

**Maria Luiza Fernandes**

[![GitHub](https://img.shields.io/badge/GitHub-i--malur-181717?style=for-the-badge&logo=github)](https://github.com/i-malur)

---

⭐ Projeto desenvolvido para consolidar conhecimentos em Python e Análise de Dados.
