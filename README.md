# Análise de Leitos e Vacinação na Pandemia de COVID-19

Projeto da disciplina **ECOX14 – Tópicos Especiais de Programação**. Usa dados públicos do Ministério da Saúde para estudar a ocupação de leitos, os óbitos hospitalares e a vacinação contra a COVID-19 no Brasil em 2021.

O trabalho tem duas partes:

1. **Análise exploratória:** como as notificações de ocupação, os óbitos e as doses aplicadas variaram no tempo e entre os estados.
2. **Aprendizado de máquina:** PCA, K-Means e SVM aplicados aos dados de vacinação por UF.

## Estrutura

```
├── data/
│   ├── leitos/      # base de ocupação hospitalar (não versionada, baixar à parte)
│   ├── vacinas/     # doses por UF, um CSV por mês, e a base consolidada
│   └── README.md    # fontes, download e dicionário de dados
├── imagens/         # gráficos usados neste README
├── notebooks/       # análises, numeradas na ordem de leitura
└── requirements.txt
```

| Notebook | Conteúdo | Bases |
|---|---|---|
| [01_internacoes_por_mes](notebooks/01_internacoes_por_mes.ipynb) | Notificações de ocupação por mês | Leitos 2021 |
| [02_ocupacao_leitos_sp](notebooks/02_ocupacao_leitos_sp.ipynb) | Ocupação por tipo de leito em São Paulo | Leitos 2021 |
| [03_mortes_por_estado](notebooks/03_mortes_por_estado.ipynb) | Óbitos hospitalares por estado | Leitos 2021 |
| [04_internacoes_x_vacinacao](notebooks/04_internacoes_x_vacinacao.ipynb) | Notificações e doses ao longo de 2021 | Leitos 2021, vacinas |
| [05_vacinacao_por_uf](notebooks/05_vacinacao_por_uf.ipynb) | Doses por UF e comparação com óbitos | Leitos 2021, vacinas |
| [06_pca_vacinacao](notebooks/06_pca_vacinacao.ipynb) | Redução de dimensionalidade (PCA) | Vacinas |
| [07_kmeans_vacinacao](notebooks/07_kmeans_vacinacao.ipynb) | Agrupamento de UFs (K-Means) | Vacinas |
| [08_svm_regioes](notebooks/08_svm_regioes.ipynb) | Classificação da região da UF (SVM) | Vacinas |

## Como executar

Desenvolvido com Python 3.13.

```bash
git clone https://github.com/FabioStolf25/ECOX14-Analise_Leitos_Pandemia.git
cd ECOX14-Analise_Leitos_Pandemia
python -m venv venv
venv\Scripts\activate        # Linux/macOS: source venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```

- Os notebooks **06, 07 e 08** funcionam só com os arquivos do repositório.
- Os notebooks **01 a 05** precisam da base de leitos de 2021. Veja como baixá-la em [data/README.md](data/README.md).
- O notebook 04 gera `data/vacinas/vacinas_2021.csv`, usado pelos notebooks 06 e 07. O arquivo já está incluído.

## Análise exploratória

### Notificações por mês

![Notificações por mês](imagens/internacoes_por_mes.png)

Conta os registros enviados pelos estabelecimentos de saúde em cada mês. O volume é maior entre março e maio, com pico em maio (75.085), e depois tende a cair até 33.939 em dezembro.

### Ocupação de leitos em São Paulo

![Histograma da ocupação em SP](imagens/ocupacao_sp_histograma.png)
![Tipos de ocupação em SP](imagens/ocupacao_sp_pizza.png)

O histograma mostra que a maioria dos registros informa poucos leitos ocupados, com uma cauda longa de estabelecimentos maiores. Na soma das ocupações, casos suspeitos em leito clínico são 35,7%, confirmados em leito clínico 30,3%, confirmados em UTI 24,7% e suspeitos em UTI 9,3%. Esses números representam principalmente o período de janeiro a maio (veja as [limitações](#limitações)).

### Óbitos hospitalares por estado

![Óbitos por estado](imagens/mortes_por_estado.png)

O número de óbitos informado por cada estabelecimento é tratado como acumulado. Por isso, a análise usa o registro de maior valor de cada CNES e soma óbitos confirmados e suspeitos por estado. O total de 2021 é de 19.477 óbitos, com Goiás (6.429), São Paulo (2.954), Rio Grande do Sul (1.754) e Santa Catarina (1.739) à frente.

### Internações e vacinação

![Internações e vacinação](imagens/internacoes_x_vacinacao.png)

As doses acumuladas chegam a 341 milhões em dezembro, enquanto as notificações têm tendência de queda a partir de junho. As duas curvas andam em sentidos opostos, o que é compatível com um efeito da vacinação, mas o gráfico sozinho não prova causa.

### Doses aplicadas por UF

![Doses por UF](imagens/doses_por_uf.png)

Total acumulado até dezembro de 2021. São Paulo, Minas Gerais e Rio de Janeiro lideram em números absolutos, o que acompanha o tamanho da população.

![Doses e óbitos por UF](imagens/doses_e_obitos_por_uf.png)

Em geral, os estados com mais doses também têm mais óbitos, porque os dois números crescem com a população. O gráfico não permite concluir que estados com menos vacinação tiveram mais mortes: para isso seria preciso comparar valores por habitante.

## Aprendizado de máquina

### PCA

![PCA](imagens/pca_vacinacao.png)

Cinco variáveis de doses acumuladas até dezembro de 2021 (1ª, 2ª, única, reforço e adicional), padronizadas, são reduzidas a dois componentes que explicam 99,3% da variância:

- **PC1 (95,99%)** tem pesos parecidos em todas as variáveis e representa o volume de vacinação. São Paulo aparece isolado.
- **PC2 (3,35%)** é dominado pela dose adicional.

### K-Means

![Davies–Bouldin](imagens/davies_bouldin.png)
![Clusters](imagens/kmeans_clusters.png)

As UFs são agrupadas sobre o PCA das mesmas variáveis, aqui sem padronização. Com k = 3:

| Cluster | UFs |
|---|---|
| 1 | SP |
| 2 | BA, CE, MG, PE, PR, RJ, RS |
| 0 | AC, AL, AM, AP, DF, ES, GO, MA, MS, MT, PA, PB, PI, RN, RO, RR, SC, SE, TO |

Os grupos seguem o volume absoluto de doses: São Paulo isolado, um grupo de volume intermediário e um de volume menor. No índice Davies–Bouldin, em que **menor é melhor**, o melhor resultado é k = 2 (0,10), que apenas separa São Paulo das demais UFs. O valor de k = 3 (0,37) é o pior do intervalo testado, quase igual ao de k = 4 e k = 5. A escolha de três grupos favorece a interpretação, não o índice.

### SVM

![Fronteiras de decisão](imagens/svm_fronteiras.png)
![Matriz de confusão](imagens/svm_matriz_confusao.png)

Um SVM linear tenta prever a região do país a partir das doses acumuladas até dezembro (18 UFs para treino, 9 para teste). A acurácia é de **55,6% (5 de 9)**: o modelo acerta parte do Norte, do Nordeste e do Sudeste, e erra as únicas amostras de teste do Centro-Oeste e do Sul. O volume de doses, portanto, separa mal as regiões. O gráfico de fronteiras usa outro SVM, treinado com as 27 UFs em duas dimensões, e serve só como ilustração.

## Limitações

**Dados**

- Cada linha da base de leitos é uma notificação de um estabelecimento, não um paciente. "Internações", nos gráficos, significa quantidade de notificações.
- Há valores suspeitos na origem. Um único estabelecimento de Campinorte (GO) informa 1.833 óbitos em 2021, o que ajuda a explicar o destaque de Goiás.
- O formulário da base de leitos mudou em maio de 2021. As quatro colunas de ocupação usadas no notebook 02 ficam quase vazias a partir de junho, então a análise de São Paulo cobre principalmente janeiro a maio.
- Os valores são absolutos, sem ajuste pela população.
- Com apenas 27 UFs, e 9 no teste do SVM, os resultados dos modelos são frágeis.

**Tratamento dos dados**

- **CNES:** o mesmo estabelecimento aparece na base com códigos diferentes (sem os zeros à esquerda, com `.0`, espaços ou o nome do hospital). Os notebooks 03 e 05 padronizam o código em 7 dígitos para não contar óbitos em dobro. Alguns códigos têm mais de 7 dígitos e não identificam um CNES válido, mas foram mantidos.
- **Vacinas:** os arquivos mensais são acumulados. O PCA e o K-Means usam apenas dezembro, que já contém o total do ano.

## Licença

Distribuído sob a [licença MIT](LICENSE).
