# ALEX 2.0 · v4.0 modo juego

Sistema personal de desarrollo integral. PWA para iPhone publicada con GitHub Pages.

## Instalar en iPhone
1. Abre la dirección de GitHub Pages en **Safari**.
2. **Compartir → Añadir a pantalla de inicio** → activa «Abrir como app web» → **Añadir**.

## Datos
- El progreso se guarda solo en este dispositivo (sin nube).
- Haz copias con **Copia de seguridad** (se abre el menú Compartir → Guardar en Archivos).
- Antes de restaurar una copia, la app guarda los datos actuales en `alex20_v2_state_before_import`.

## Cambios v3.1
- Los días se cuentan con la hora local de España (antes usaba UTC).
- Las actualizaciones llegan solas al abrir la app con conexión.
- Respeta la isla dinámica y la barra inferior del iPhone.
- Copias de seguridad más robustas; migra datos de la versión 1 si existen.
- La racha ya no marca 0 por no haber completado todavía el día de hoy.

## Cambios v4.0 · modo juego
- Nueva pantalla de juego: misión del día (aprender → recordar → aplicar), versión rápida de 2 min, repasos 1-3-7-14-30.
- Todo con toques, sin escribir: cartas, preguntas, escenarios, combos, cofre diario, reto semanal, logros.
- Misiones en la vida real y registro del gimnasio con un toque.
- Mapa de las 8 áreas con nivel por área y Arena contrarreloj de 60 s.
- Bonus por volver después de una pausa.
- El contenido está en `content.js` (fácil de ampliar). La versión anterior sigue en `classic.html` (Perfil → Modo clásico) con los mismos datos.

## Cambios v4.1
- Nueva pestaña **Notas**: notas «Para Claude» o «Recordatorio», con marcar como hecha y borrar.
- **Feedback** con tipo y prioridad (+5 XP); se comparte con el modo clásico.
- Botón «Enviar pendientes a Claude»: abre Compartir con el texto listo para pegar en el chat.
- **Biblioteca** (`books.js`): ideas clave de 76 libros de referencia (10 por área; 6 en Orientación). Cada misión diaria incluye una carta de libro.
- Logros «10 libros» y «50 libros», y progreso de la biblioteca en Perfil.
