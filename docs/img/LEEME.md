# Capturas para el README

Guarda aquí las 9 capturas con estos nombres exactos (el README ya las referencia).

## Antes de tomarlas

- **Datos ficticios.** Nada de los tratamientos reales de tu familia. Usa personas como "Yo" y "Mamá" y medicamentos comunes (Amoxicilina, Paracetamol, Prednisona).
- **Build release** (nombre "MedVigil", no "MedVigil Dev"), en español y con el mismo tema en todas (recomendado: Azul claro).
- **Barra de estado limpia** con el modo demo de Android:
  ```powershell
  adb shell settings put global sysui_demo_allowed 1
  adb shell am broadcast -a com.android.systemui.demo -e command clock -e hhmm 0900
  adb shell am broadcast -a com.android.systemui.demo -e command battery -e level 100 -e plugged false
  adb shell am broadcast -a com.android.systemui.demo -e command notifications -e visible false
  # al terminar:
  adb shell am broadcast -a com.android.systemui.demo -e command exit
  ```
  (En HyperOS el modo demo puede no aplicar; si no, deja la hora y la batería en valores neutros.)
- **Captura:** `adb exec-out screencap -p > 01-hoy.png`, PNG en vertical a la resolución nativa del teléfono.
- **Tamaño de texto normal** del sistema.

## Lista

| Archivo | Pantalla | Estado |
|---|---|---|
| `01-hoy.png` | Hoy | Tarjeta de próxima toma visible, 2 o 3 tomas en "Resto del día" (al menos una ya tomada) y una cita en las próximas 48 h. Con 2 personas, para que se vean los chips |
| `02-alta-tratamiento.png` | Alta de tratamiento, paso de horario | Un antibiótico "cada 8 horas" con la primera toma elegida. Mejor si se ve el progreso de 3 pasos |
| `03-dosis-escalonada.png` | Alta, duración escalonada | Una receta tipo "1 tableta 10 días → ½ 5 días → ¼ 5 días" con las etapas, sus fechas y el total |
| `04-notificacion.png` | Panel de notificaciones (o pantalla de bloqueo) | Aviso expandido con Tomar / Posponer / No pude. Usa "Probar el aviso" o programa una toma a un minuto |
| `05-modo-alarma.png` | Modo alarma a pantalla completa | Con el teléfono bloqueado, mostrando Tomar / Posponer 10 min / No pude |
| `06-historial.png` | Historial | Tira semanal con marcadores variados (a tiempo, tarde, no pude) y la leyenda de adherencia. Necesita algunos días de datos de prueba |
| `07-reporte.png` | Reporte | Vista previa del PDF de una persona, periodo de 7 o 30 días |
| `08-citas.png` | Citas | "Próximas" con 2 o 3 citas de distinta especialidad, y si se puede, la tarjeta de renovar receta |
| `09-avisos-bateria.png` | Ajustes → Avisos y batería | El semáforo en verde, con los permisos concedidos |

## Opcionales (para la ficha de Play o el README)

- `10-tema-oscuro.png`: Hoy en tema oscuro.
- `11-personas.png`: Ajustes → Personas con 2 o 3 personas de colores distintos.
- `12-bienvenida.png`: el primer paso de la Bienvenida.

> Este archivo no se publica en GitHub Pages (está excluido en `docs/_config.yml`). Puedes borrarlo cuando tengas las capturas.
