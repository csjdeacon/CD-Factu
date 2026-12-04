# Cambios de la versión 0.1.3 (integración)

- **Base del fork:** rama `servicios-balance-verifactu` @ **v0.1.2** (`b8852d3`)
- **Base comparada:** autor @ `a33f503` (**v0.1.2** del autor, serie de commits desde `6ccfd83`)
- **Fork:** `csjdeacon/CD-Factu`, rama `servicios-balance-verifactu` @ **v0.1.3** (pendiente de commit)
- **Pull Request:** [#1](https://github.com/davidcasascompetenciadigital-prog/CD-Factu/pull/1)
- **Fecha:** 2026-12-04

## Resumen

David publicó su propia **v0.1.2** con un sistema de facturas rectificativas R1–R5. Como el fork ya publicó
**v0.1.2** en su release anterior, esta integración se denomina **v0.1.3** para no reutilizar el tag del autor.
Se incorporan las rectificativas sin perder servicios, gastos, balances, retenciones IRPF, recargo de equivalencia
ni Verifactu del fork.

## Novedades incorporadas del autor (v0.1.2)

1. **Rectificativas R1–R5:** desde *Facturas emitidas* se elige motivo legal (R1 error fundado en derecho/art. 80
   LIVA, R2 concurso, R3 crédito incobrable, R4 resto, R5 factura simplificada), método por sustitución (S) o
   por diferencias (I) y un motivo libre. La factura original se carga editable en *Emitir factura*.
2. **Numeración y trazabilidad:** las rectificativas usan serie `R` y contador separado por año; guardan
   `factura_original_id`, `motivo_rectificacion`, `tipo_rectificativa` y `metodo_rectificativa`.
   La factura original pasa a estado `rectificada`.
3. **PDF y visor:** el PDF de la rectificativa indica tipo, método, número/fecha de la original y motivo.
   El visor de facturas muestra la relación en ambos sentidos (“Rectificativa de…” / “Rectificada por…”).
4. **Listado y filtros:** dos filas de botones; **Anular** y **Rectificar** separados, filtros **Todas /
   Rectificativas / Rectificadas**, estados “Rectificativa” y “Rectificada”.
5. **Correcciones del autor:** `descuento` se persiste en líneas al emitir y se migra en bases antiguas;
   `cargar_rectificativa` evita `IndexError` al no usar `.get()` sobre `sqlite3.Row`.

## Funcionalidad del fork que se conserva

- Servicios con descripción larga y salto de línea en PDF.
- Gastos, balance trimestral (modelo 303) y balance anual (modelo 390 + previsión de IRPF) en PDF/CSV.
- Retenciones IRPF del fork: selector 0/7/15/19/20/21 % al emitir y 0/1/2/7/15/19/20/21 % en gastos.
- Modelo canónico `retencion_irpf`, `retencion_pct`, `aplicar_retencion()` y `pendiente`; los alias del autor
  (`irpf_porcentaje`, `irpf_importe`, `total_a_pagar`) siguen sincronizados.
- Recargo de equivalencia por empresa/cliente y descuento por línea, con total de factura correcto.
- Verifactu local (hash encadenado, envío SOAP, vista previa y botón **Verifactu / AEAT**) y búsqueda inline.
- README Windows del fork con sección Linux/AppImage del autor.

## Adaptación realizada

- `app/db/schema.sql` y `app/db/database.py`: columnas `tipo_rectificativa` y `metodo_rectificativa` con migración
  para bases del fork y del autor; se conservan las migraciones de IRPF, recargo y descuento.
- `app/models/factura.py`: nuevos campos de rectificación junto al modelo del fork.
- `app/services/pdf_generator.py`: bloque de rectificativa con escapado de HTML y convivencia con recargo,
  retención, cobros y conceptos multilínea.
- `app/ui/tab_emitir.py`: estado de rectificativa, `cargar_rectificativa()`, numeración separada, serie `R`,
  registro Verifactu de tipo `rectificacion`, marcado de la original y persistencia de descuento/recargo/IRPF.
- `app/ui/tab_facturas.py`: botones en dos filas, filtros de rectificación, estado en la tabla, metadatos en el
  visor y flujo `rectificar()` con motivos y método.
- `README.md`: versión 0.1.3, funcionalidad y changelog; mantiene también el changelog de v0.1.2.
- `app/config.py` y `app/version.py`: versión 0.1.3.

## Validación realizada

- `python -m compileall -q app main.py`.
- Smoke test headless con base temporal: migraciones, columnas de rectificación, inserción de factura original
  y rectificativa, generación de PDF con bloque de rectificativa y existencia de los hooks de UI.
- Revisión visual del README y de `docs/screenshots`; commit de integración, tag anotado `v0.1.3`, push a `origin` y compilación del ejecutable portable.

## Aviso fiscal

Los códigos R1–R5 y el método S/I deben elegirse según la normativa y el criterio del asesor. La rectificativa
tiene efectos fiscales: usa el entorno de pruebas de Verifactu hasta validar el flujo. Software sin garantía.
