# Administrativo del Estado C1 · App de estudio

App web para preparar la oposición al **Cuerpo General Administrativo de la Administración del Estado (subgrupo C1), ingreso libre**, de la convocatoria publicada en el BOE del 26 de noviembre de 2026 (BOE-A-2026-24839, anexo III).

Funciona en cualquier navegador, en el ordenador y en el móvil, sin instalar nada. Tu progreso se guarda en el propio navegador.

## Qué incluye

| Sección | Contenido |
|---|---|
| **Vídeo** | Resumen narrado de unos 3 minutos y medio: convocatoria, examen, temario y plan de estudio. |
| **Aprende** | Apuntes de los 45 temas del programa oficial (6 bloques), con un aviso «Ojo en el examen» en cada tema. |
| **Test** | 301 preguntas propias por tema o bloque, con filtros «Mi semana» y «Mis fallos». |
| **Fichas** | 81 fichas de plazos, mayorías, normas y atajos de ofimática. |
| **Clasifica** | 9 juegos para memorizar (mayorías, recursos, capítulos del presupuesto, situaciones administrativas…). |
| **Simulacro** | Examen con el formato oficial: 70 preguntas + supuesto práctico de 20 a elegir entre dos, 100 minutos, cada error resta 1/3. |
| **Oficiales** | Los 6 exámenes oficiales del INAP de ingreso libre (2023, 2024 y 2026, ordinarios y extraordinarios) con sus plantillas definitivas. Se pueden hacer como examen cronometrado o pregunta a pregunta. |
| **Plan** | 18 semanas de primera vuelta (unas 15 h/semana, pensado para quien trabaja), segunda vuelta y fase de simulacros. |

### Actualización normativa (diciembre de 2026)

Las preguntas de los exámenes oficiales afectadas por cambios normativos llevan una nota y, cuando la respuesta ha cambiado, la opción corregida:

- Permiso por nacimiento de 20 semanas (Real Decreto-ley 42/2026, de 24 de noviembre).
- Umbrales de contratos sujetos a regulación armonizada desde el 1 de enero de 2026 (5.404.000 € / 140.000 € / 216.000 €).
- V Plan de Gobierno Abierto 2025-2029.
- Denominación del Ministerio de Hacienda (desde noviembre de 2023).

Las preguntas sobre Windows 10 u Office 2019 de convocatorias anteriores se marcan con un aviso, porque el examen actual es sobre Windows 11 y Microsoft 365.

## Estructura

```
index.html        La app (HTML, CSS y JavaScript en un solo archivo)
data.js           Temas, preguntas, fichas, juegos, supuestos y plan semanal
oficiales.js      Exámenes oficiales del INAP con sus plantillas
c1-resumen.mp4    Vídeo resumen narrado
.nojekyll         Indica a GitHub Pages que sirva los archivos tal cual
```

## Publicarla con GitHub Pages

1. Crea un repositorio nuevo en GitHub (por ejemplo, `oposicion-administrativo-c1`). Puede ser público o, si tu cuenta lo permite, privado.
2. Sube todos los archivos de esta carpeta a la raíz del repositorio (botón **Add file → Upload files**, arrastra los archivos y pulsa **Commit changes**). Incluye `.nojekyll`; si no lo ves, activa la vista de archivos ocultos.
3. Ve a **Settings → Pages**. En **Source** elige **Deploy from a branch**, rama `main` y carpeta `/ (root)`, y pulsa **Save**.
4. En uno o dos minutos la app estará en `https://TU-USUARIO.github.io/oposicion-administrativo-c1/`.

Para actualizarla, sustituye los archivos en el repositorio: GitHub Pages publica los cambios solo.

## Para probarla en local

Abre `index.html` con doble clic en el navegador. Todo funciona sin servidor.

## Fuentes y avisos

- Estructura del examen y programa: Resolución de 24 de noviembre de 2026, de la Secretaría de Estado de Función Pública (BOE-A-2026-24839), anexo III.
- Exámenes oficiales y plantillas: publicados por el Instituto Nacional de Administración Pública (INAP).
- Los apuntes y las preguntas propias son de elaboración propia. Pueden contener errores: ante cualquier duda, manda el texto vigente de la norma en el BOE.
- La nota de los simulacros es orientativa. En el examen real, la Comisión Permanente de Selección fija la puntuación directa mínima de cada parte.
