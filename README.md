# Análise exploratória das suspeitas de fraudes no Pix e da recuperação de valores por meio do MED no Brasil

## 1. Identificação do projeto

- **Autora:** Andreia Pedro da Silva
- **Instituição:** PUC-Rio
- **Curso:** Pós-graduação em Ciência de Dados e Analytics
- **Disciplina:** Análise de Dados e Boas Práticas
- **Projeto:** Minimum Viable Product (MVP)
- **Ano:** 2026

## Acesso ao notebook

- [Visualizar o notebook no GitHub](./MVP_Analise_Exploratoria_Pix_MED_Publico.ipynb)
- [Abrir e executar no Google Colab](https://colab.research.google.com/github/andreiapedro35-rgb/mvp-analise-exploratoria-pix-med/blob/main/MVP_Analise_Exploratoria_Pix_MED_Publico.ipynb)

## 2. Contexto e objetivo

Com a utilização do Pix como meio de pagamento no Brasil, considero importante compreender as suspeitas de fraudes relacionadas a essas transações e os mecanismos utilizados para a recuperação dos valores.

Neste projeto, meu objetivo é realizar uma análise exploratória dos dados disponibilizados pelo Banco Central do Brasil, buscando compreender a evolução das transações Pix contestadas, a recuperação dos valores por meio do Mecanismo Especial de Devolução (MED) e os principais motivos para a não devolução.

Optei por desenvolver um projeto de caráter descritivo e exploratório, sem a utilização de modelos preditivos de aprendizado de máquina.

## 3. Perguntas de pesquisa

Para direcionar minha análise, defini as seguintes perguntas:

- **H1:** Como evoluiu a quantidade de transações Pix contestadas ao longo do período analisado?
- **H2:** Qual proporção dos valores das contestações aceitas é recuperada por meio do MED?
- **H3:** Quais são os principais motivos para a não devolução dos valores?

## 4. Fonte e características dos dados

| Característica | Descrição |
|---|---|
| Fonte | Banco Central do Brasil |
| Dataset | Estatísticas do Pix |
| Recurso | Estatísticas de suspeitas de fraudes no Pix (MED) |
| Data de obtenção | 18/12/2026 |
| Período analisado | Janeiro de 2022 a outubro de 2026 |
| Periodicidade | Mensal |
| Unidade de observação | Mês de referência |
| Quantidade de registros | 58 |
| Quantidade de variáveis originais | 24 |
| Formato de origem | JSON |
| Formato de armazenamento | CSV |
| Licença da base de dados | [Open Data Commons Open Database License (ODbL)](https://opendatacommons.org/licenses/odbl/1-0/) |

**Fonte original:**

[Portal de Dados Abertos do Banco Central do Brasil](https://dadosabertos.bcb.gov.br/dataset/pix/resource/7eb5efdd-d4dd-47da-a74a-d93ce68ea185)

## 5. Tecnologias utilizadas

- Python
- Google Colab
- Pandas
- Matplotlib
- Seaborn
- Requests (coleta original dos dados)
- GitHub

## 6. Etapas do projeto

Organizei o desenvolvimento do projeto nas seguintes etapas:

1. Definição do problema e das perguntas de pesquisa.
2. Identificação da fonte e elaboração do dicionário das variáveis.
3. Coleta, preservação e carregamento dos dados.
4. Análise exploratória e avaliação da qualidade dos dados.
5. Aplicação de estatísticas descritivas.
6. Visualização das distribuições e relações entre as variáveis.
7. Pré-processamento e validação dos dados.
8. Respostas às perguntas de pesquisa e elaboração das conclusões.
9. Documentação e versionamento do projeto.

## 7. Coleta original dos dados

Realizei a coleta inicial utilizando a API de Dados Abertos do Banco Central do Brasil, por meio da plataforma Olinda.

O código abaixo documenta o procedimento utilizado para obter e preservar a base original.

```python
import requests
import pandas as pd

url = "https://olinda.bcb.gov.br/olinda/servico/Pix_DadosAbertos/versao/v1/odata/EstatisticasFraudesPix(Database=@Database)"

parametros = {
    "@Database": "'202201'",
    "$top": 100,
    "$format": "json"
}

resposta = requests.get(
    url,
    params=parametros,
    timeout=60
)

resposta.raise_for_status()

dados = resposta.json()

df_original = pd.DataFrame(dados["value"])

df = df_original[
    df_original["AnoMes"].between(202201, 202610)
].copy()

df_original.to_csv(
    "pix_med_original.csv",
    index=False,
    encoding="utf-8"
)
```

Como a API do Banco Central pode receber atualizações, preservei uma cópia da base original utilizada no projeto.

## 8. Preservação e versionamento dos dados

Disponibilizei a base original em formato CSV neste repositório, utilizando um endereço vinculado a uma versão específica do arquivo.

Antes de substituir o carregamento pela API pelo carregamento do CSV, realizei uma comparação entre as bases utilizando a função `equals()` da biblioteca Pandas, confirmando a equivalência dos dados.

**Arquivo original:**

[pix_med_original.csv](https://raw.githubusercontent.com/andreiapedro35-rgb/mvp-analise-exploratoria-pix-med/a997dcbb0c824147101eee80473d46c8872a688b/pix_med_original.csv)

## 9. Estrutura do repositório

```text
mvp-analise-exploratoria-pix-med/
│
├── README.md
└── pix_med_original.csv
```

| Arquivo | Descrição |
|---|---|
| README.md | Documentação e apresentação do projeto |
| pix_med_original.csv | Base original utilizada na análise |

## 10. Reprodutibilidade

Para garantir a reprodução dos resultados, utilizei o arquivo CSV versionado no GitHub como fonte de carregamento dos dados no notebook.

O carregamento pode ser realizado utilizando o seguinte código:

```python
import pandas as pd

url_csv = "https://raw.githubusercontent.com/andreiapedro35-rgb/mvp-analise-exploratoria-pix-med/a997dcbb0c824147101eee80473d46c8872a688b/pix_med_original.csv"

df_original = pd.read_csv(url_csv)

df = df_original[
    df_original["AnoMes"].between(202201, 202610)
].copy()

print(df.shape)
```

Dimensões esperadas da base:

- 58 registros.
- 24 variáveis.

A reprodução completa da análise deve ser realizada por meio da execução das células do notebook no Google Colab, na ordem apresentada.

Não é necessário realizar uma nova consulta à API ou baixar manualmente a base de dados.

## 11. Limitações

A base utilizada apresenta informações agregadas mensalmente, sem identificação individual dos usuários ou das transações.

Diante dessa limitação, não é possível identificar os responsáveis pelas suspeitas de fraude, analisar casos individuais ou considerar todas as transações contestadas como fraudes comprovadas.

O projeto possui caráter exploratório e descritivo, sem o objetivo de estabelecer relações de causalidade ou realizar previsões.

## 12. Referências

- [Banco Central do Brasil — Portal de Dados Abertos](https://dadosabertos.bcb.gov.br/)
- [Banco Central do Brasil — API de Dados Abertos](https://olinda.bcb.gov.br/olinda/servico/Pix_DadosAbertos/versao/v1/odata/)
- [Documentação Python](https://docs.python.org/3/)
- [Documentação Pandas](https://pandas.pydata.org/docs/)
- [Documentação Matplotlib](https://matplotlib.org/stable/)
- [Documentação Seaborn](https://seaborn.pydata.org/)
- [Documentação Requests](https://requests.readthedocs.io/)
- [Google Colab](https://colab.research.google.com/)

## 13. Declaração de uso de inteligência artificial

Durante o desenvolvimento deste projeto, utilizei o ChatGPT, da OpenAI, como ferramenta de apoio técnico e ao aprendizado, principalmente na elaboração dos códigos em Python, na geração dos gráficos, na aplicação dos métodos estatísticos e na correção de erros.

Optei por utilizar esse apoio por possuir maior familiaridade com SQL e ainda apresentar dificuldades com a linguagem Python.

Também utilizei a ferramenta para revisar a estrutura do projeto, verificar sua coerência com as orientações fornecidas pelo professor e auxiliar na correção ortográfica, organização e clareza dos meus textos.

Durante o desenvolvimento, recebi sugestões iniciais de interpretação, que posteriormente revisei a partir da minha própria análise dos dados. As interpretações revisadas, minhas percepções sobre os resultados e as propostas de investigações futuras foram desenvolvidas com base no meu próprio raciocínio crítico.


---

Projeto acadêmico desenvolvido para a Pós-graduação em Ciência de Dados e Analytics da PUC-Rio — 2026.
