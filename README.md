# MVP — Análise de Dados e Boas Práticas
### Como os municípios brasileiros distribuem o gasto público? (exercício 2025)

**Autor:** Laerte Ribeiro · Pós-graduação em Ciência de Dados e Analytics — PUC-Rio · Sprint *Análise de Dados e Boas Práticas*

## 1. Objetivo
Análise exploratória e pré-processamento das **despesas liquidadas por função de governo** de uma amostra de municípios brasileiros em 2025, normalizadas pela receita total e pela população, para investigar como a composição do gasto varia com o porte do município.

| Hipótese | Pergunta |
|---|---|
| H1 | A participação de Saúde e Educação na receita é semelhante entre os portes? |
| H2 | Capitais e metrópoles comprometem mais receita com Previdência Social? |
| H3 | A despesa per capita diminui conforme a população aumenta? |

## 2. Como executar
1. Abra o notebook no Google Colab: **[MVP_Analise_Dados_Gastos_Municipais_v3.ipynb](https://colab.research.google.com/drive/1kJZfk9zaXJYvTpkcn7q9nNItqa5Rly0E)** (ou o arquivo `.ipynb` deste repositório).
2. Menu **Ambiente de execução → Executar tudo**.
3. Os dados são lidos diretamente deste repositório (URLs *raw*); não há credenciais nem instalação adicional (pandas, numpy, matplotlib e seaborn já vêm no Colab).

## 3. Dados
| Arquivo | Linhas | Conteúdo |
|---|---|---|
| `Data/bronze_despesas.csv` | 7.849 | Despesa liquidada por município × função de governo (SICONFI/DCA 2025) |
| `Data/bronze_receitas.csv` | 486 | Receita bruta realizada, exceto intraorçamentária (SICONFI/DCA 2025) |
| `Data/bronze_municipios_amostra.csv` | 5.571 | Cadastro IBGE: UF, região, população estimada 2025, porte e capital |

**Fontes:** Tesouro Nacional — SICONFI (API de dados abertos) e IBGE — Estimativas da População 2025. Dados públicos, sem informação pessoal.
**Origem:** camada Bronze do pipeline construído no MVP de Engenharia de Dados ([repositório](https://github.com/laerteRibeiro/mvp-engenharia-dados-gastos-municipais)), exportada do Databricks.
**Amostra:** 486 municípios estratificados por porte × região, incluindo todas as capitais e metrópoles; 478 após o tratamento (D1).

## 4. Estrutura do notebook
1. Problema e perguntas · 2. Fonte e dicionário de variáveis · 3. Ambiente e carregamento · 4. Análise exploratória (qualidade, estatísticas, 5 figuras) · 5. Pré-processamento e decisões D1–D3 · 6. Conclusão · 7. Checklist · 8. Referências e declaração de IA

## 5. Principais decisões de pré-processamento
| Decisão | Escolha |
|---|---|
| D1 — Municípios sem receita (8) | Exclusão (não têm despesas registradas) |
| D2 — Funções sem registro | Preenchimento com zero, comparado com manter ausente |
| D3 — Agregação regional e extremos | Média ponderada pela população e mediana, comparadas com média simples; extremos mantidos |

## 6. Estrutura do repositório
```
├── README.md
├── MVP_Analise_Dados_Gastos_Municipais_v3.ipynb
└── Data/
    ├── bronze_despesas.csv
    ├── bronze_receitas.csv
    └── bronze_municipios_amostra.csv
```
