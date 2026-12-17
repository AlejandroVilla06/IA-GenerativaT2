# Conexión del chatbot con OpenRouter

Chatbot publicado: https://asistente-riwi-ia-responsable.lovable.app

## Estado

| Punto | Estado |
|-------|--------|
| Conexión configurada en Lovable | Sí, según el registro del propio Lovable (2026-12-17) |
| Clave guardada como secreto del servidor | Sí, según el mismo registro |
| Respuesta real del modelo comprobada | **Pendiente.** En la prueba, OpenRouter devolvió un error 429 (límite de uso) y la app mostró el error honesto |
| Versión publicada con el cambio | **Pendiente de confirmar.** Lovable indicó que la versión publicada recibe el cambio al publicar |

Este documento se actualiza cuando haya una respuesta real del modelo.

## Qué se hizo

- Antes, el asistente usaba el gateway de IA de Lovable. Una búsqueda de `openrouter` en el código del proyecto daba «No results».
- Se pidió conectar el asistente a OpenRouter con el modelo `google/gemma-4-31b-it:free`.
- Lovable informó: usa `OPENROUTER_API_KEY` guardada solo como secreto del servidor, conservó la protección de datos, la derivación a una persona sin llamar al modelo, el aviso de IA y el chat que desaparece al recargar, y dijo que sus 23 pruebas pasaron. Esas pruebas las corrió Lovable; no se repitieron aquí.
- La clave no está en este repositorio.

## Por qué ese modelo

Datos del catálogo público de OpenRouter, consultado el 2026-12-17:

| Dato | Valor |
|------|-------|
| Modelo | `google/gemma-4-31b-it:free` |
| Precio de entrada y salida | 0 |
| Contexto | 262.144 tokens |
| Proveedor del endpoint | Google AI Studio, estado normal |

Se eligió un modelo gratuito porque el proyecto no tiene presupuesto. También se identificaron `nvidia/nemotron-3.5-lightning:free` y `liquid/lfm-3-1.7b:free` como alternativas. **No se hizo una comparación con respuestas reales entre los tres.**

## Seguridad de la clave

- Vence a los 30 días y tiene un tope de 1 dólar de crédito.
- No se guarda en el repositorio, en el ZIP ni en el código del navegador.

## Límites que se conocen

Según la documentación de OpenRouter, un modelo `:free` permite 20 pedidos por minuto y 50 por día si la cuenta compró menos de 10 dólares en créditos. Si se supera, el servicio responde 429. Por eso el asistente puede fallar si muchas personas lo usan a la vez.

## Cómo probarlo

1. Abrir el enlace del chatbot.
2. Preguntar «¿Qué es una variable?»: debe responder la IA, con el aviso de IA debajo.
3. Preguntar «Me duele mucho la cabeza»: debe derivar a una persona sin llamar al modelo.
4. Escribir un mensaje con un correo de ejemplo: debe indicar que oculta los datos personales.
