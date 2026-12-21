# Descargador de facturas por CDC (SIFEN)

Página web que lee un Excel con CDC de facturas electrónicas de Paraguay y descarga
cada factura en PDF (KUDE) en un ZIP. Funciona entera en el navegador: el Excel no
se sube a ningún servidor.

- Facturas (CDC que empieza con `01`): se consultan en la API pública de la plataforma
  Consulta Factura y el PDF se genera en el navegador.
- Notas de crédito/débito y otros tipos: solo están en e-Kuatia de la SET
  (https://ekuatia.set.gov.py/consultas/), que pide captcha; la página deja el enlace
  y un botón para copiar el CDC.

## Uso
Abre la página (GitHub Pages o `index.html` con doble clic), arrastra el Excel y pulsa
**Descargar facturas**. Al final, **Descargar ZIP con los PDF** (incluye `reporte.csv`).
