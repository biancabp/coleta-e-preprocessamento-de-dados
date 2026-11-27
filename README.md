# Coleta e pré-processamento de dados

Atividades práticas de coleta, integração, limpeza e transformação de dados com Python e pandas, feitas na disciplina de **Coleta e Raspagem de Dados (IMD/UFRN)**. Cada notebook usa uma fonte de dados pública diferente.

| Notebook | Fonte | O que faz |
|---|---|---|
| [01_consumo_api_requests](01_consumo_api_requests.ipynb) | Rick and Morty API | Requisições `GET` com `requests`, filtros por parâmetros de consulta, tratamento de resposta vazia e conversão de JSON aninhado em `DataFrame` |
| [02_integracao_dados_ibama](02_integracao_dados_ibama.ipynb) | Dados Abertos do IBAMA | Download de um `.zip` com um CSV por estado, leitura dos dados do RN e da PB, integração com `pd.merge` (118 mil registros) e verificação de completude antes e depois da integração |
| [03_limpeza_de_dados_titanic](03_limpeza_de_dados_titanic.ipynb) | Titanic (Kaggle) | Classe `DataCleaning` com métodos encadeáveis: padronização de nulos, conversão de números em texto, relatório de ausentes, padronização de texto e validação de categorias |
| [04_outliers_e_transformacao_adult](04_outliers_e_transformacao_adult.ipynb) | Adult / Census Income (UCI) | Remoção de duplicatas e instâncias contraditórias, imputação de ausentes, outliers por IQR com *capping*, *one-hot encoding*, agrupamento de categorias raras e padronização, com a justificativa de cada técnica |

Nas saídas do notebook 02, nomes e CPF/CNPJ das pessoas autuadas foram mascarados antes da publicação, embora os dados sejam públicos.

## Tecnologias

Python · pandas · NumPy · requests · scikit-learn · Matplotlib

## Como executar

Os notebooks baixam os dados direto das fontes. Rode localmente com Jupyter ou no Google Colab:

```bash
pip install pandas numpy requests scikit-learn matplotlib
```
