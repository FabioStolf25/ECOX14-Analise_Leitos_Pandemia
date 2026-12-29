# Dados

## `leitos/`: ocupação hospitalar

Fonte: [Registro de Ocupação Hospitalar COVID-19](https://opendatasus.saude.gov.br/dataset/registro-de-ocupacao-hospitalar-covid-19) (OpenDataSUS).

Os arquivos **não estão no repositório** porque passam do limite de 100 MB por arquivo do GitHub. Baixe os dois e salve nesta pasta com estes nomes:

```
data/leitos/esus-vepi.LeitoOcupacao_2020.csv    # notebooks 01, 02 e 03
data/leitos/esus-vepi.LeitoOcupacao_2021.csv    # notebooks 01 a 05
```

Cada linha é uma notificação de um estabelecimento de saúde. Colunas usadas:

| Coluna | Descrição |
|---|---|
| `dataNotificacao` | Data da notificação |
| `cnes` | Código do estabelecimento no Cadastro Nacional de Estabelecimentos de Saúde |
| `estado` | Estado do estabelecimento |
| `ocupacaoSuspeitoCli`, `ocupacaoSuspeitoUti` | Leitos clínicos e de UTI ocupados por casos suspeitos |
| `ocupacaoConfirmadoCli`, `ocupacaoConfirmadoUti` | Leitos clínicos e de UTI ocupados por casos confirmados |
| `saidaConfirmadaObitos`, `saidaSuspeitaObitos` | Óbitos de casos confirmados e suspeitos |

## `vacinas/`: doses aplicadas

Fonte: [painel de vacinação COVID-19](https://infoms.saude.gov.br/extensions/SEIDIGI_DEMAS_Vacina_C19/SEIDIGI_DEMAS_Vacina_C19.html) do Ministério da Saúde. Os dados foram filtrados por mês e baixados um a um.

- `vacina_jan.csv` a `vacina_dez.csv`: doses por UF e tipo de dose em 2021. Os valores são **acumulados** até o mês do arquivo. Codificação `latin-1`, com ponto como separador de milhar.
- `vacinas_2021.csv`: junção dos 12 arquivos, com a coluna `mes_origem`. É gerado pelo notebook 04, em UTF-8.

Para ler os arquivos mensais sem confundir o ponto de milhar com decimal:

```python
pd.read_csv('vacina_dez.csv', encoding='latin-1', thousands='.')
```
