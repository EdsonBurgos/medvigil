# MedVigil

App Android para programar alarmas y recordatorios de tratamientos médicos. Funciona 100 % sin conexión.

![Estado: funcional, en proceso de publicación en Google Play](https://img.shields.io/badge/estado-funcional%20%C2%B7%20en%20proceso%20de%20publicaci%C3%B3n%20en%20Google%20Play-2e7d32)
![Plataforma: Android 8.0+](https://img.shields.io/badge/Android-8.0%2B-3ddc84)
![Kotlin + Jetpack Compose](https://img.shields.io/badge/Kotlin-Jetpack%20Compose-7f52ff)

> El código fuente es privado. Este repositorio presenta la app y aloja su [política de privacidad](https://edsonburgos.github.io/medvigil/privacy-policy.html).

---

## El problema

Seguir un tratamiento parece sencillo hasta que se complica: un antibiótico cada 8 horas durante 7 días, un esteroide que se reduce por etapas ("1 tableta 10 días, ½ 5 días, ¼ 5 días"), los medicamentos de un familiar, una cita con el especialista y una receta por renovar. Las alarmas del reloj no entienden de tratamientos. Muchas apps de recordatorios piden cuenta, mandan los datos a un servidor o dejan de avisar cuando el fabricante del teléfono cierra apps en segundo plano para ahorrar batería.

MedVigil se enfoca en tres cosas:

- **Registrar un tratamiento en pocos pasos.** El alta típica son 3 pasos. Lo demás es opcional y está colapsado en "Más opciones".
- **Que el aviso llegue.** La app está pensada para que la alarma suene a su hora aunque el teléfono esté bloqueado, en reposo o recién reiniciado.
- **Que los datos de salud no salgan del teléfono.** La app no pide el permiso de internet.

## Funciones principales

**Tratamientos**
- Alta en 3 pasos: medicamento, horario y duración.
- Cada X horas, u horas fijas con días de la semana. Duración de 5, 7 o 10 días, hasta una fecha o sin fin.
- Varios medicamentos en un mismo tratamiento.
- **Dosis escalonada por etapas**, como viene en la receta, con fracciones (¼, ½, ¾ o escritas como "1 1/2").
- Instrucciones y aviso previo opcionales. La primera toma puede ser en el pasado si el tratamiento ya había empezado.
- Editar "desde ahora" sin alterar el historial. Pausar, reanudar, archivar y eliminar.

**Hoy**
- Tarjeta con la próxima toma y la lista del resto del día.
- Tomar y Deshacer, y tomas parciales cuando un tratamiento lleva varios medicamentos.
- Citas de las próximas 48 horas.

**Avisos**
- Notificación con acciones (Tomar, Posponer, No pude) que también funcionan en la pantalla de bloqueo.
- Por persona: sonido (tonos propios o del sistema), patrón de vibración, modo insistente y opción de saltar No molestar.
- **Modo alarma opcional:** pantalla completa sobre el bloqueo, sin desbloquear el teléfono.
- Linterna intermitente opcional (experimental).
- Botón "Probar el aviso" para comprobar cómo suena antes de depender de él.

**Personas**
- Perfiles con nombre y color para llevar los tratamientos de la familia en un solo teléfono.
- Filtro por persona en Hoy, Tratamientos, Citas e Historial. Las notificaciones dicen de quién es la toma.

**Historial y reporte**
- Vista semanal y mensual. Cada estado tiene forma, color y leyenda, no solo color.
- Corrección de tomas pasadas con un registro que no se borra ("Registrada después").
- Bitácora de síntomas por tratamiento, con intensidad opcional.
- **Reporte PDF** por persona y periodo, con la dosis real de cada etapa, el detalle por día, la bitácora y las citas. Se ve antes de compartir o imprimir.

**Citas y recetas**
- Citas con especialidad, médico, lugar, nota y varios avisos previos.
- Agregar al calendario del teléfono sin pedir permisos de calendario.
- Aviso para renovar la receta unos días antes de que termine el tratamiento.

**Confiabilidad y ajustes**
- Bienvenida que pide los permisos necesarios y explica para qué es cada uno.
- Guía de batería según el fabricante (Xiaomi, Samsung, etc.).
- Autodiagnóstico de avisos con un semáforo en Ajustes.
- 3 temas de color con modo claro, oscuro o del sistema. Idioma por app (español; inglés en progreso).

## Capturas

<table>
  <tr>
    <td align="center"><img src="docs/img/01-hoy.png" width="240" alt="Hoy"><br><sub>Hoy</sub></td>
    <td align="center"><img src="docs/img/02-alta-tratamiento.png" width="240" alt="Alta de tratamiento"><br><sub>Alta de tratamiento</sub></td>
    <td align="center"><img src="docs/img/03-dosis-escalonada.png" width="240" alt="Dosis escalonada"><br><sub>Dosis escalonada</sub></td>
  </tr>
</table>

<table>
  <tr>
    <td align="center"><img src="docs/img/04-notificacion.png" width="240" alt="Notificación"><br><sub>Notificación</sub></td>
    <td align="center"><img src="docs/img/08-citas.png" width="240" alt="Citas"><br><sub>Citas</sub></td>
    <td align="center"><img src="docs/img/09-avisos-bateria.png" width="240" alt="Avisos y batería"><br><sub>Avisos y batería</sub></td>
  </tr>
</table>

<!-- Pendientes: descomentar cuando existan las capturas (ver docs/img/LEEME.md)
<table>
  <tr>
    <td align="center"><img src="docs/img/05-modo-alarma.png" width="240" alt="Modo alarma"><br><sub>Modo alarma</sub></td>
    <td align="center"><img src="docs/img/06-historial.png" width="240" alt="Historial"><br><sub>Historial</sub></td>
    <td align="center"><img src="docs/img/07-reporte.png" width="240" alt="Reporte PDF"><br><sub>Reporte PDF</sub></td>
  </tr>
</table>
-->

_Datos ficticios. Capturas de un Xiaomi Redmi 9 (Android 12)._

## Stack

| Área | Tecnología |
|---|---|
| Lenguaje | Kotlin |
| UI | Jetpack Compose, Material 3, Navigation Compose |
| Datos | Room (SQLite) con esquema versionado y tests de migración; DataStore para preferencias de interfaz |
| Avisos | AlarmManager (`setAlarmClock`), BroadcastReceivers, canales de notificación |
| Tareas de fondo | WorkManager (re-planificación periódica) |
| Reporte | `PdfDocument` de Android, FileProvider y PrintManager |
| Build | Gradle Kotlin DSL con catálogo de versiones, R8 en release |
| Compatibilidad | `minSdk 26` (Android 8.0), `targetSdk 36` |
| Dependencias | Solo AndroidX y Kotlin. Sin Firebase, analíticas, anuncios ni SDKs de terceros |

## Arquitectura

Tres módulos Gradle con inyección de dependencias manual (un contenedor de la app compartido por la UI, los receivers y los workers). La UI observa flujos (`Flow`) del repositorio, así que cualquier cambio de datos se refleja solo en pantalla y vuelve a planificar las alarmas.

```mermaid
flowchart TB
    subgraph APP[":app · Android"]
        UI["UI<br/>Jetpack Compose + Material 3"]
        REM["Recordatorios<br/>AlarmManager · Receivers · Notificaciones · WorkManager"]
        PDF["Reporte PDF<br/>compartir e imprimir"]
    end
    subgraph DATA[":core:data · Android"]
        REPO["Repositorio<br/>(Flow)"]
        DB[("Room / SQLite")]
    end
    subgraph SCHED[":core:schedule · Kotlin puro"]
        PLAN["Motor de horarios<br/>planificador · ocurrencias · historial · citas"]
    end
    UI --> REPO
    REM --> REPO
    PDF --> REPO
    REPO --> DB
    UI --> PLAN
    REM --> PLAN
    PDF --> PLAN
    DATA --> SCHED
```

- **`:core:schedule`** no depende de Android. Calcula cuándo toca cada dosis, qué alarmas armar, el estado del día, el historial y los avisos de citas. Tiene 81 tests unitarios que corren en segundos en la JVM.
- **`:core:data`** contiene las entidades, los DAOs y el repositorio sobre Room.
- **`:app`** tiene la UI, el sistema de avisos y el reporte.

## Decisiones técnicas

- **Sin conexión por diseño, no por promesa.** El manifest no declara `INTERNET`, así que la app no puede enviar datos aunque quisiera. Además no hay analíticas ni crash reporting de terceros, y el código no escribe datos de salud en los logs.
- **`setAlarmClock` para cada aviso con hora.** Antes de escribir la app hice un spike técnico en teléfonos reales (Xiaomi con HyperOS y Samsung con One UI) que comparó las formas de programar alarmas, con el teléfono bloqueado, en reposo (Doze) y con el proceso muerto. `setAlarmClock` llegó a tiempo en todas las pruebas con el teléfono dormido (24 de 24). En cambio, `setExactAndAllowWhileIdle` en HyperOS se retrasó de 15 segundos a 30 minutos y perdió un aviso.
- **Las alarmas se vuelven a armar solas.** Pasa al reiniciar, al actualizar la app, al cambiar la hora o la zona horaria y cuando el usuario concede o retira el permiso de alarmas exactas. Un worker cada 12 horas sirve de red de seguridad.
- **Presupuesto de alarmas.** Android 12+ limita las alarmas por app. El planificador arma como máximo 250, las más próximas, dentro de una ventana deslizante. Si el teléfono estuvo apagado, al encenderlo no lanza una ráfaga de avisos vencidos.
- **Receivers cortos.** El spike mostró que Android entrega en serie los disparos de un mismo receiver. Por eso el receiver de alarmas solo registra y publica la notificación, y cualquier trabajo largo (como el parpadeo de la linterna) corre fuera de su turno. Así un aviso no retrasa al siguiente.
- **El historial no se reescribe.** Editar un horario crea una versión nueva vigente "desde ahora". Corregir una toma pasada deja rastro en una bitácora inmutable, y el reporte lo muestra aparte.
- **Canales de notificación versionados por persona.** Android no deja cambiar el sonido de un canal ya creado, así que cada cambio de sonido o vibración crea una versión nueva del canal y la app elimina las anteriores.
- **Diseñada para el teléfono real.** Incluye una guía de batería por fabricante, un autodiagnóstico de avisos y la detección de canales silenciados por el sistema, con la opción de reactivarlos.
- **Accesibilidad como requisito.** Los estados llevan ícono y texto, nunca solo color. El texto se escala con el sistema, las áreas táctiles miden al menos 48 dp y los temas están diseñados para contraste AA.
- **Release con R8** y reglas para que el ofuscado no rompa los valores guardados en la base de datos entre versiones.

## Cómo se construyó

Desarrollé MedVigil con apoyo de IA (Claude Code). Yo definí el producto, la arquitectura y las decisiones técnicas. Claude Code escribió buena parte del código bajo esa dirección, y yo revisé y probé cada entrega.

El proceso fue por fases:

1. **Spike técnico (F0)** en teléfonos reales para elegir cómo programar las alarmas antes de escribir la app.
2. **Fases cortas (F1 a F8)**, cada una con una lista de pruebas propia, un build instalado en un teléfono físico y mi visto bueno antes de seguir.
3. **Pruebas en hardware real** (Xiaomi Poco X6, Xiaomi Redmi 9, Samsung Galaxy A36), con uso diario: los tratamientos reales de mi familia.

Esta es la segunda versión. La primera, híbrida (Vue + Capacitor), sirvió para validar la idea. La v2 se reescribió desde cero en Kotlin nativo para tener control completo de las alarmas y la confiabilidad.

## Roadmap

- [ ] Publicación en Google Play (pruebas cerradas y luego producción).
- [ ] Widgets de pantalla de inicio y tile de ajustes rápidos para registrar una toma sin abrir la app.
- [ ] Bloqueo de la app con huella o el PIN del teléfono.
- [ ] Exportar e importar los datos con un respaldo cifrado.
- [ ] Revisión completa de accesibilidad con texto al 200 % e interfaz completa en inglés.

## Código fuente

El código de MedVigil es privado. Con gusto lo muestro y explico en una entrevista o llamada.

## Contacto

**Edson Burgos Macedo** · Desarrollador fullstack

- Correo: [edsonburgosmacedo@gmail.com](mailto:edsonburgosmacedo@gmail.com)
- WhatsApp: [wa.me/525643578356](https://wa.me/525643578356)

---

© Edson Burgos Macedo. Todos los derechos reservados.
