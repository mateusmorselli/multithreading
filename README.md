# multithreading

# 🎬 IMDb Popular Movies Scraper

Este projeto é um **web scraper em Python** que coleta informações sobre os filmes mais populares no [IMDb](https://www.imdb.com/chart/moviemeter/).  
Os dados extraídos são armazenados em um arquivo CSV para fácil análise posterior.

---

## 🚀 Funcionalidades
- Coleta os **100 filmes mais populares** do IMDb.
- Extrai automaticamente:
  - 🎥 **Título**
  - 📅 **Data de lançamento**
  - ⭐ **Nota (rating)**
  - 📝 **Sinopse**
- Utiliza **multithreading** para acelerar o processo.
- Insere os resultados em um arquivo **`movies.csv`**.
- Inclui pequenas pausas aleatórias para simular um comportamento humano e evitar bloqueios do servidor.

---

## 🛠️ Tecnologias utilizadas
- [Python 3](https://www.python.org/)
- [Requests](https://docs.python-requests.org/)
- [BeautifulSoup (bs4)](https://www.crummy.com/software/BeautifulSoup/)
- [Concurrent Futures](https://docs.python.org/3/library/concurrent.futures.html)
- CSV (módulo nativo do Python)

## Funções principais
- extract_movie_details(movie_link)
    - Recebe o link de um filme no IMDb.
    - Faz uma pequena pausa aleatória (time.sleep(random.uniform(0, 0.2))) para não sobrecarregar o servidor.
    - Abre a página do filme e usa o BeautifulSoup para extrair:
        - Título (h1 > span).
        - Data de lançamento (link com releaseinfo).
        - Nota (rating) (div com data-testid='hero-rating-bar__aggregate-rating__score').
        - Sinopse (span com data-testid='plot-xs_to_m').
    - Se conseguir todos esses dados, grava no arquivo movies.csv e imprime no console.

- extract_movies(soup)
    - A partir da página principal de filmes populares, encontra a lista de filmes (ul dentro do chart-layout-main-column).
    - Coleta os links individuais dos filmes (https://imdb.com + href).
    - Cria um pool de threads (ThreadPoolExecutor) para processar cada link em paralelo chamando extract_movie_details.