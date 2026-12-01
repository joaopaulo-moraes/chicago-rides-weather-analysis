# Análise de Mobilidade Urbana e Clima em Chicago

Neste projeto, combinei dados meteorológicos de Chicago coletados via **web scraping** (697 registros horários em novembro de 2017) com bases de corridas e destinos de táxis (`project_sql_result_01.csv` com 64 empresas, `project_sql_result_04.csv` com 94 locais de desembarque e `project_sql_result_07.csv` com 1.068 viagens de sábado entre Loop e O'Hare) para analisar padrões operacionais e o efeito do clima na duração das corridas.

## Coleta e Preparação dos Dados

Utilizando **Python**, **Pandas**, **Requests** e **BeautifulSoup**, estruturei e higienizei os dados:

* **Web scraping do clima:** Extraí a tabela `weather_records` da página HTML de clima de Chicago, padronizei os nomes das colunas (`date_time`, `temperature`, `description`) e converti `date_time` para `datetime` e `temperature` para numérico (`float64`).
* **Bases de viagens:** Verifiquei a ausência de valores nulos e a adequação dos tipos (`trips_amount` em `int64`, `average_trips` em `float64` e `start_ts` convertido para `datetime`).

## Análise Exploratória e Visualização

* **Principais destinos:** Identifiquei os 10 bairros com maior média de desembarques (liderados por **Loop**, **River North**, **Streeterville** e **West Loop**, com destaque para a diferença entre o 4º colocado e **O'Hare**).
* **Principais companhias:** Avaliei as 10 empresas com maior volume de corridas, destacando a liderança da **Flash Cab** em relação às demais operadoras.

## Teste de Hipóteses

Com `scipy.stats.ttest_ind` ($\alpha = 0,05$), comparei a duração das viagens de sábado entre **Loop** e **O'Hare** nos cenários `Good` e `Bad` (condições climáticas ruins/chuva):

* **Resultado:** Com valor-p de aproximadamente $6,52 \times 10^{-12}$ ($p < 0,05$), rejeitei a hipótese nula, indicando diferença estatisticamente significativa na duração média das corridas sob condições climáticas adversas.

## Ferramentas e Bibliotecas

* **Python**, **Pandas**, **Requests**, **BeautifulSoup**, **Matplotlib** e **SciPy** (`scipy.stats`).
