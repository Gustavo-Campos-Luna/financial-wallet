# Financial Wallet

Herramienta de línea de comandos para descargar, comparar y analizar datos
históricos de acciones usando [yfinance](https://pypi.org/project/yfinance/).

## Qué hace

- Descarga precios históricos de uno o más tickers (o índices: DJI, S&P 500, NASDAQ).
- Compara el precio de cierre entre dos o más tickers.
- Calcula y grafica la distribución de retornos diarios.
- Calcula volatilidad anualizada.
- Exporta los datos descargados a CSV.

## Instalación

```bash
git clone https://github.com/Gustavo-Campos-Luna/financial-wallet.git
cd financial-wallet
pip install -r requirements.txt
```

## Uso

Modo interactivo (pide tickers y fechas por consola):

```bash
python -m financial_wallet.wallet
```

Modo programático:

```python
from financial_wallet import FinancialWallet

wallet = FinancialWallet()
wallet.ticks = ["AAPL", "MSFT"]
wallet.start = "2024-01-01"
wallet.end = "2024-12-31"

wallet.download_info()
wallet.compare_ticks()
wallet.analyze_volatility()
```

Más ejemplos en [`financial_wallet/examples/basic_usage.py`](financial_wallet/examples/basic_usage.py).

## Estructura

```
financial_wallet/
  wallet.py          FinancialWallet: descarga, comparación, retornos, volatilidad, export
  examples/
    basic_usage.py   6 ejemplos de uso (interactivo, programático, índices, exportación)
```

## Limitaciones

- Sin tests automatizados — es una herramienta de análisis exploratorio, no un
  motor con lógica que amerite cobertura formal por ahora.
- La interfaz interactiva usa `input()` por consola; para uso en scripts,
  configura los atributos (`ticks`, `start`, `end`) directamente en vez de
  llamar a `set_ticks()`/`set_dates()`.
- Depende de la disponibilidad de datos en Yahoo Finance vía `yfinance`.

## Notas de desarrollo

Basado en un tutorial del canal [Zero2Hero](https://www.youtube.com/watch?v=n3XS3Wrp1bc),
usado para practicar análisis de series financieras en Python. Con asistencia
de IA se refactorizó a estructura de paquete, se agregó manejo de errores,
docstrings y validación de entradas sobre la base del tutorial original.

## Licencia

[MIT](LICENSE)
