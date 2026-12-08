---
title: Política de privacidad
lang: es
---

# Política de privacidad de MedVigil

[English version](privacy-policy-en.html)

**Vigente desde:** [FECHA-DE-PUBLICACIÓN]

Esta política explica qué datos maneja **MedVigil** (app para Android, `com.medvigil.app`), dónde se guardan y cómo puedes borrarlos.

**Responsable:** Edson Burgos Macedo, desarrollador independiente, México.
**Contacto:** [edsonburgosmacedo@gmail.com](mailto:edsonburgosmacedo@gmail.com)

## Resumen

- MedVigil funciona **sin internet**. La app no tiene el permiso de acceso a internet, así que no puede enviar tus datos a ningún servidor.
- **No hay cuentas, anuncios, analíticas ni herramientas de terceros** que recopilen información.
- Tus datos se guardan **en tu teléfono**. El desarrollador no tiene acceso a ellos.
- Tus datos solo salen del teléfono si **tú** decides compartir un reporte o agregar una cita a tu calendario, o si tienes activa la **copia de seguridad de Android** (ver la sección 3).

## 1. Datos que guarda la app

MedVigil guarda en el almacenamiento privado de la app, en tu teléfono, la información que tú registras:

| Tipo | Qué incluye |
|---|---|
| Personas | Nombre y color de cada persona cuyos tratamientos registras |
| Tratamientos | Nombre del medicamento, dosis, horarios, duración, etapas de la dosis, pausas e instrucciones opcionales |
| Registro de tomas | Si cada toma se tomó, se tomó tarde o no se pudo tomar; la hora; y las correcciones que hagas, con su fecha |
| Bitácora | Las notas que escribas sobre un tratamiento (por ejemplo, síntomas) y su intensidad opcional |
| Citas | Fecha y hora, especialidad o motivo, médico, lugar, nota y avisos; y los recordatorios para renovar recetas |
| Preferencias | Tema, idioma, sonido, vibración y demás ajustes de los avisos |
| Datos técnicos | Las alarmas programadas en el teléfono, para que suenen a su hora |

Parte de esta información es **información de salud**. Por eso no se envía a ningún lado y no se escribe en los registros (logs) de la app.

La app **no** accede a tus contactos, ubicación, fotos, micrófono, cámara ni a tu calendario. La linterna opcional del modo alarma usa el flash sin acceso a la cámara.

## 2. Qué no hace MedVigil

- No recopila, vende ni comparte tus datos con el desarrollador ni con terceros.
- No muestra publicidad.
- No usa analíticas, reportes de fallos de terceros ni identificadores de publicidad.
- No requiere crear una cuenta ni iniciar sesión.

## 3. Cuándo pueden salir datos del teléfono

Solo en estos casos, y nunca hacia el desarrollador:

**a) Copia de seguridad de Android.** Si tienes activa la copia de seguridad de tu teléfono, Android puede incluir los datos de MedVigil en la copia de tu cuenta de Google y restaurarlos al configurar un teléfono nuevo o transferir datos de un teléfono a otro. Ese servicio lo prestan Google y Android bajo la [política de privacidad de Google](https://policies.google.com/privacy); MedVigil no tiene acceso a esa copia. Según la documentación de Android, desde Android 9 la copia se cifra con el bloqueo de pantalla de tu teléfono si tienes uno configurado. Puedes desactivar la copia en los ajustes del teléfono (normalmente *Ajustes → Google → Copia de seguridad*; la ruta cambia según el fabricante).

**b) Reporte PDF.** Cuando generas un reporte, el PDF se crea en tu teléfono. Si eliges *Compartir*, se envía a la app que tú selecciones (correo, mensajería, etc.). Si eliges *Imprimir*, va al servicio de impresión que uses. MedVigil guarda temporalmente solo el último reporte generado y lo reemplaza al generar otro.

**c) Agregar una cita al calendario.** Esta opción abre tu app de calendario con el título, la fecha y hora, el lugar, el médico y la nota de la cita ya escritos. La cita se guarda solo si tú la confirmas en esa app. MedVigil no lee tu calendario.

Una vez que compartes información con otra app o servicio, su uso queda sujeto a la política de privacidad de ese tercero.

## 4. Permisos y para qué se usan

| Permiso | Uso |
|---|---|
| Notificaciones (`POST_NOTIFICATIONS`) | Mostrar los avisos de tomas, citas y recetas |
| Alarmas exactas (`SCHEDULE_EXACT_ALARM`) | Que los avisos suenen a la hora exacta |
| Ejecutar al iniciar (`RECEIVE_BOOT_COMPLETED`) | Volver a programar los avisos después de reiniciar el teléfono |
| Vibración (`VIBRATE`) | Usar el patrón de vibración que elijas para los avisos |
| Pantalla completa (`USE_FULL_SCREEN_INTENT`) | Mostrar el modo alarma sobre la pantalla de bloqueo, solo si lo activas |
| Acceso a No molestar (`ACCESS_NOTIFICATION_POLICY`) | Que los avisos suenen con No molestar activo, solo si lo activas y concedes el acceso |
| `WAKE_LOCK`, `FOREGROUND_SERVICE`, `ACCESS_NETWORK_STATE` | Los agrega la librería WorkManager de Android, que la app usa para revisar periódicamente que los avisos sigan programados. La app no se conecta a internet |

Puedes retirar cualquier permiso en los ajustes del teléfono. Si retiras uno, los avisos relacionados pueden dejar de funcionar o llegar tarde.

## 5. Notificaciones en la pantalla de bloqueo

Los avisos muestran el nombre del medicamento y, si registras varias personas, de quién es la toma. MedVigil marca sus avisos como contenido privado. Si en los ajustes de tu teléfono eliges ocultar el contenido sensible en la pantalla de bloqueo, ahí solo se verá el título del aviso (por ejemplo, "Hora de tu medicamento") y no los nombres de los medicamentos. El modo alarma, si lo activas, muestra la toma completa sobre la pantalla de bloqueo.

## 6. Cuánto tiempo se guardan y cómo borrarlos

Los datos se quedan en tu teléfono hasta que los borres:

- **Dentro de la app:** puedes eliminar tratamientos (también se borra su historial), citas y notas de la bitácora. Al quitar a una persona, su historial se conserva; para borrarlo, usa una de las opciones siguientes.
- **Todo de una vez:** en *Ajustes del teléfono → Apps → MedVigil → Almacenamiento → Borrar datos*, o desinstalando la app.
- **Copia de seguridad:** si Android respaldó los datos en tu cuenta de Google, puedes administrar o eliminar esa copia desde tu cuenta de Google (por ejemplo, en Google Drive, sección *Copias de seguridad*).

Como el desarrollador no recibe ni guarda tus datos, no hay datos tuyos que pueda consultar o borrar por solicitud.

## 7. Seguridad

Los datos se guardan en el almacenamiento privado de la app, al que Android no deja acceder a otras apps. Te recomendamos usar un bloqueo de pantalla en tu teléfono.

## 8. Menores de edad

MedVigil no está dirigida a menores de 13 años. Un adulto puede registrar los tratamientos de un menor a su cargo; esos datos se manejan igual que el resto: se quedan en el teléfono.

## 9. Cambios a esta política

Si la app cambia la forma en que maneja los datos, actualizaremos esta política **antes** de publicar ese cambio y modificaremos la fecha de vigencia.

## 10. Contacto

Para cualquier duda sobre esta política o sobre tus datos:
**Edson Burgos Macedo**, [edsonburgosmacedo@gmail.com](mailto:edsonburgosmacedo@gmail.com)
