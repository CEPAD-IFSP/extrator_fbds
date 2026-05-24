# extrator_fbds

Pacote Python que faz scraping assíncrono de dados geoespaciais do **FBDS** (geo.fbds.org.br) + OCR em imagens de mapas para extrair `ANO_BASE` / `ANO_SIRGAS`. Repo `CEPAD-IFSP/extrator_fbds`, publicado no PyPI.

## Stack

- **HTTP async**: `httpx` (HTTP/2).
- **Parsing**: `BeautifulSoup4`.
- **OCR**: Tesseract (binário do sistema) + `pytesseract`.
- **Imagem**: Pillow.
- **Test**: pytest. **Lint/format**: black, ruff.
- **Python**: 3.8–3.12.

## Dependência externa **obrigatória**

```bash
sudo pacman -S tesseract tesseract-data-por  # Arch
# Debian: sudo apt-get install tesseract-ocr tesseract-ocr-por
```

OCR em português depende do pacote `tesseract-data-por` — `pip install` sozinho não basta.

## Estrutura

- `extrator_fbds/` — pacote com 8 módulos:
  - `fbds_core.py` — scraper async (`FBDSAsyncScraper`).
  - `fbds_ocr.py` — OCR de imagem única.
  - `run_fbds_ocr_batch.py` / `run_fbds_ocr_batch_mp.py` — batch (sequencial / multiprocess).
  - `fbds_async_scraper.py` — wrapper CLI.
- `examples/` — DAG Airflow.
- `tests/` — mínimos (CLI + versão).

## Rodar

```bash
pip install -e .
fbds-scraper     # CLI principal
fbds-ocr         # OCR single
fbds-ocr-mp      # OCR batch multiprocess
```

Ou importar como lib.

## CI/CD

- `.github/workflows/ci.yml` — lint + test + build.
- `release.yml` — bump versão + publish PyPI (precisa `PYPI_API_TOKEN` secret).

## Não-óbvio

- `exceptions.json` mantém estado de downloads falhos para retry.
- Saídas CSV têm texto normalizado (`\n`→espaço, aspas normalizadas).
- DAG Airflow em `examples/` mostra o padrão de uso em produção (CEPAD roda em Airflow).
