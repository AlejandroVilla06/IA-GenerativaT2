# IA Generativa — Trayecto 2

Entregables del módulo de IA del Trayecto 2 en Riwi (Cohorte C8, Medellín).
Célula Odin, clan Tesla.

El macro reto del módulo es un **asistente de conocimiento** para los coders de Riwi: ayuda con dudas de JavaScript, HTML y CSS. Cada semana suma una pieza.

| Semana | Tema | Dónde |
|--------|------|-------|
| 1 | Taller de experiencia de usuario para una aplicación con IA | [`S2-ia-responsable/index.html`](S2-ia-responsable/index.html) (maqueta) y [`comparativa.html`](S2-ia-responsable/comparativa.html) |
| 2 | IA responsable desde el inicio | [`S2-ia-responsable/decisiones-uso-responsable.md`](S2-ia-responsable/decisiones-uso-responsable.md), [`script.js`](S2-ia-responsable/script.js) y [`pruebas.js`](S2-ia-responsable/pruebas.js) |
| 2 | Bitácora personal | [`bitacora-personal-S2.md`](bitacora-personal-S2.md) |

## Estructura

```
IA-GenerativaT2/
├── README.md
├── bitacora-personal-S2.md
└── S2-ia-responsable/
    ├── index.html                      # maqueta navegable del asistente
    ├── comparativa.html                # comparación con la célula Orquídea
    ├── decisiones-uso-responsable.md   # decisiones, reglas y prueba con otro equipo
    ├── script.js                       # las reglas en código
    └── pruebas.js                      # 12 pruebas
```

## Dónde se ve cada punto de la rúbrica

**Semana 1, maqueta del asistente**

| Criterio | Dónde |
|----------|-------|
| Conversación de ejemplo: pregunta, respuesta con fuente y error honesto | `index.html`, chat de la sección «Simulación» |
| Estados de la interfaz: vacío, cargando, respuesta y error | `index.html`: saludo inicial, «Pensando…», respuesta y error con «Reintentar» (escribir `error`) |
| Aviso de límites a la vista | `index.html`, aviso dentro del chat |
| Salida para hablar con una persona | `index.html`, botón «Hablar con un coach» |
| Prueba con otro equipo y lo que se corrigió | `decisiones-uso-responsable.md` (sección «Prueba con otro equipo») y `comparativa.html` |

**Semana 2, uso responsable**

| Criterio | Dónde |
|----------|-------|
| Dato privado | `decisiones-uso-responsable.md`, situación 1, y `protegerDatos()` |
| Respuesta sesgada | situación 2, y `pruebaDeSesgo()` |
| Recomendación de alto impacto | situación 3, y `requiereHumano()` |
| Decisiones concretas y comprobables | `script.js` y `pruebas.js` |
| Aplicada al asistente | `index.html` y la app de Lovable |

## Maqueta y app de Lovable

| Pieza | Qué es | Dónde |
|-------|--------|-------|
| Maqueta | Diseño del asistente con respuestas preparadas, las reglas en código y sus pruebas | Este repo, carpeta [`S2-ia-responsable/`](S2-ia-responsable/) |
| Asistente con IA real | El mismo asistente llevado a Lovable, conectado a un modelo | [asistente-riwi-ia-responsable.lovable.app](https://asistente-riwi-ia-responsable.lovable.app) |

La maqueta de este repo usa respuestas preparadas para mostrar el flujo y las reglas. Sus funciones locales son:

1. **Protección de datos:** `protegerDatos()` oculta correos, celulares y documentos según los patrones implementados.
2. **Alto impacto:** `requiereHumano()` detecta los temas de salud, notas, permanencia o dinero y deriva a una persona.
3. **Aviso:** `aviso()` construye el texto que indica que la respuesta la generó una IA y cita las fuentes.
4. **Sesgo:** `pruebaDeSesgo()` repite la misma pregunta cambiando un solo dato personal y compara las respuestas.

El código de la app de Lovable no está en este repo. Las 12 pruebas comprueban estas funciones locales, no la app publicada. Las pruebas que se hicieron a mano en la app están contadas en la bitácora.

## Cómo ejecutar

```bash
cd S2-ia-responsable
node pruebas.js        # 12 pruebas: 7 checks del laboratorio de Moodle + 5 propios
xdg-open index.html    # maqueta del asistente y evidencia en el navegador
```

Requiere Node.js. No usa dependencias externas.

Los entregables del Trayecto 1 están en el repo [IA-Generativa](https://github.com/AlejandroVilla06/IA-Generativa).
