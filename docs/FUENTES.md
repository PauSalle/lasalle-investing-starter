# Comparación de fuentes de datos

Fecha de consulta: 26 de noviembre de 2026.

El proyecto necesita cierres diarios históricos para calcular rendimientos y volatilidad. He comparado dos proveedores que documentan series de precios y datos de mercado.

| Criterio | Alpha Vantage | Financial Modeling Prep (FMP) |
|---|---|---|
| Datos de interés | Series OHLCV diarias y datos de acciones, ETF y fondos de inversión. | Precios históricos EOD con apertura, máximo, mínimo, cierre y volumen; también ofrece datos de empresas y ETF. |
| Histórico documentado | La documentación indica más de 25 años. La serie diaria gratuita devuelve por defecto las últimas 100 observaciones; el histórico completo requiere un plan Premium. | La documentación del plan gratuito indica hasta cinco años de datos bursátiles. El endpoint de precios históricos requiere una clave API. |
| Cobertura y frecuencia | Documenta cobertura global y series diarias, semanales y mensuales. Hay que comprobar cada símbolo y mercado antes de elegir el universo. | La documentación del plan gratuito señala cobertura de Estados Unidos. No asumir cobertura de bolsas europeas sin comprobar el símbolo y el plan. |
| Acceso y límites consultados | Necesita una clave. El servicio gratuito indica 25 peticiones al día; los proyectos educativos o de código abierto verificados pueden solicitar acceso ilimitado. | Necesita una clave. El plan gratuito indica 250 peticiones al día y límites de datos/endpoint. |
| Ajustes y datos | La serie `TIME_SERIES_DAILY` contiene cierres sin ajuste; `TIME_SERIES_DAILY_ADJUSTED` incluye cierre ajustado y eventos de dividendos y splits, como endpoint Premium. | El endpoint EOD documenta precios y volumen. Antes de mezclarlo con otra fuente, comprobar el tratamiento de splits, dividendos, zona horaria y moneda. |
| Adecuación a este proyecto | Buen candidato para probar acciones de varios mercados. El límite de 100 puntos gratuitos puede no alcanzar las 61 sesiones requeridas si el símbolo tiene ausencias. | Conveniente para ensayar un segundo proveedor con acciones de EE. UU.; el límite diario facilita probar varios tickers, pero no cubre de forma gratuita todos los mercados ni todo el histórico. |

## Decisión provisional

Mantendría el snapshot Yahoo incluido para reproducir el ETL obligatorio y no cambiaría todavía el adaptador. Para ampliar datos, probaría primero Alpha Vantage con tres símbolos del universo y verificaría que devuelve al menos 61 cierres válidos, las fechas esperadas y la moneda correcta. FMP sería una segunda opción para comparar precios de empresas estadounidenses. Ninguna comparación documental sustituye una descarga de muestra: antes de integrar una fuente hay que conservar su respuesta original en `lake/raw/<proveedor>/<descarga>/`, registrar URL, fecha y hash, y comprobar que la licencia y los límites permiten el uso previsto.

Los límites y prestaciones pueden cambiar. Esta tabla describe lo que indicaba la documentación oficial consultada en la fecha anotada; hay que volver a comprobarla antes de usar el servicio.

## Fuentes oficiales consultadas

- [Documentación de Alpha Vantage: series diarias y parámetros](https://www.alphavantage.co/documentation/)
- [Alpha Vantage: límites de uso de la API](https://www.alphavantage.co/support/api-key/)
- [FMP: documentación de precios históricos y endpoints](https://site.financialmodelingprep.com/developer/docs/quickstart)
- [FMP: características y límites del plan gratuito](https://site.financialmodelingprep.com/how-to/how-to-create-a-financial-modeling-prep-account)
