# Caja v3.8.1 — el cierre automático ya no cierra la caja del día

**Dónde va:** repo **fen-ventas** (Add file → Upload files: `caja.js`, `index.html` y este README, Commit).

## Qué pasó (5 dic 2026, Barros Arana)
La caja tiene un "cierre automático de medianoche" para las cajas que quedan abiertas. Calculaba "hoy" al momento de
dispararse: si el equipo estaba suspendido en la noche, se disparaba en la mañana y cerraba la caja recién abierta.
La tablet no se enteraba y seguía vendiendo en una caja cerrada; al cerrar el turno decía "esa caja ya está cerrada".

## Qué cambia
- El cierre automático solo cierra cajas **de días anteriores** que siguen abiertas. Nunca la del día.
- Si la caja abierta en un equipo aparece cerrada (otro equipo, Sistema Fën o automático), la caja avisa y vuelve a
  "Abrir caja": no se registran ventas en una caja cerrada.

## Revisar después de subir
- [ ] Abajo dice **Caja v3.8.1** (recargar la página en cada equipo: tablet de Barros, Ainavillo y computadores).
- [ ] Vender y cerrar normal funciona igual.
