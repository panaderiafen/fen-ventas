# Caja v3.8.0 — Leche y syrups al vender un café

**Dónde va:** repo **fen-ventas** en GitHub (Add file → Upload files, los archivos del zip, Commit). Apps Script: sin cambios.
**Antes:** subir **Sistema Fën v0.140.0** y dejar listo Configuración → Tipos de leche y Cafés en la caja (ver su README).

## Qué cambia
- Al tocar un café, se abre **su propia línea** en el pedido. Debajo aparecen:
  - **Leche** (solo en los cafés cuya receta lleva leche): Entera, Descremada, Sin lactosa, Vegetal… La que tiene recargo lo muestra (Vegetal +$600).
  - **Syrup extra** (en todos los cafés): los syrups marcados en Sistema Fën, cada uno +$400. Se puede elegir más de uno.
- El precio de la línea suma los recargos y muestra el detalle, por ejemplo "$4.600 c/u ($3.600 + $1.000)".
- El "+" de la línea suma otro café **igual** (misma leche y syrups). Para uno distinto, se toca el café otra vez en la grilla.
- Se quitó el selector de leche de "+ Nota". El nombre del cliente y la nota siguen ahí, opcionales.
- La leche y los syrups salen en la **comanda** y quedan guardados en la venta (y en las mesas).
- Lecturas: las mismas de antes (todo viene de config/tiposLeche, que la caja ya leía al abrirse).
- Mientras Sistema Fën no arme la lista de cafés con leche, la caja muestra la leche en todos los cafés.

## Revisar después de subir
- [ ] La pantalla de entrada dice **Caja v3.8.0**.
- [ ] Un Latte: aparecen Leche y Syrup extra. Vegetal suma $600 y cada syrup $400.
- [ ] Un Americano: solo aparece Syrup extra.
- [ ] Dos lattes distintos quedan en dos líneas; el "+" de una suma uno igual.
- [ ] La comanda muestra, bajo el café, la leche y los syrups.
