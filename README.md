# Interpretación técnica — Part 01 Matching

## 1. Qué cambia

El archivo original `prompt(1).txt` define un **Matching Generator** para Exam Engine 2.0 basado en generación automática mediante IA, arquitectura React/TypeScript, proveedores de IA, Supabase y exportaciones múltiples. El documento establece como objetivo generar ejercicios automáticamente y permitir su edición y regeneración. fileciteturn1file0L39-L61

La nueva versión elimina ese modelo y convierte el módulo en un **simulador de práctica local**.

## 2. Eliminaciones

Se eliminan completamente:

- API Keys.
- Modal de configuración de API.
- Pollinations.
- OpenAI, Claude, Gemini, OpenRouter y Ollama.
- Supabase y autenticación.
- Backend.
- Generación automática de preguntas.
- Generación automática de palabras.
- Generación automática de definiciones.
- Generación automática de distractores.
- Generación automática de imágenes.
- Paneles relacionados con IA.
- Regeneración mediante IA.

## 3. Nuevo modelo de funcionamiento

La aplicación ya no crea ejercicios.

El banco de ejercicios queda previamente construido dentro del proyecto y la APP solamente:

1. selecciona un examen;
2. presenta las descripciones;
3. presenta el banco de palabras;
4. recibe las respuestas;
5. bloquea las respuestas;
6. calcula el resultado;
7. muestra retroalimentación;
8. genera el reporte PDF.

## 4. Banco de contenido

El banco queda fijado en **50 exámenes y 50 temas**.

Cada examen tiene:

- 6 descripciones numeradas 0–5;
- 8 palabras A–H;
- Example 0;
- 5 preguntas calificables;
- explicaciones;
- respuestas correctas.

La estructura de banco común de ocho palabras procede del documento original, que establece siete respuestas y un distractor. fileciteturn1file0L305-L317

La modificación añade una regla específica: **H siempre corresponde al Example 0** y quedan **dos opciones sobrantes** para las preguntas 1–5.

## 5. Evaluación

El Example 0 es demostrativo y no se califica.

Las preguntas 1–5 constituyen el ejercicio evaluable.

Por tanto:

**5 puntos máximos por examen.**

El porcentaje se calcula sobre esas cinco preguntas.

## 6. Cronómetro

Se establece un límite fijo de **5 minutos**.

La APP debe avisar visualmente cuando el tiempo sea reducido y finalizar automáticamente cuando llegue a cero.

## 7. Progreso

La barra de progreso solamente contabiliza las cinco preguntas calificables.

El Example 0 no incrementa el porcentaje de avance.

## 8. PDF

La exportación queda reducida a un reporte de resultados mediante jsPDF.

El PDF debe contener el examen, tema, fecha, resultados, tiempo y revisión de respuestas.

## 9. Offline

El contenido debe estar incluido localmente.

La única dependencia de red permitida por esta especificación es la carga inicial mediante CDN de:

- jsPDF;
- Lucide Icons.

No debe existir ninguna llamada posterior a servicios de generación o almacenamiento remoto.

## 10. Arquitectura

Aunque el documento original propone una arquitectura mucho más compleja con capas de generación, validación, persistencia y proveedores de IA, la nueva versión simplifica el sistema.

La arquitectura esencial queda:

```text
Exam Data
   ↓
Exam Selector
   ↓
Matching Renderer
   ↓
Answer Manager
   ↓
Scoring
   ↓
Feedback
   ↓
Result Report
   ↓
PDF
```

Esto reduce considerablemente la complejidad y elimina puntos de fallo asociados a servicios externos.

## 11. Diferencia fundamental

El documento original buscaba un **generador de contenido**.

La nueva especificación busca un **motor de práctica y evaluación**.

### Antes

```text
Usuario
 ↓
IA
 ↓
Generación
 ↓
Validación
 ↓
ExamJSON
 ↓
Renderizado
```

### Ahora

```text
Banco local
 ↓
Selección
 ↓
Renderizado
 ↓
Respuestas
 ↓
Evaluación
 ↓
Resultados
 ↓
PDF
```

## 12. Resultado esperado

El producto final debe ser una APP educativa estable y predecible, con 50 exámenes locales, que pueda utilizarse sin API Key ni servicios de IA.

La lógica de Matching conserva el principio original de un banco común de palabras y un Example 0 no calificable. fileciteturn1file0L321-L337

**En síntesis:** esta versión deja de ser un “Matching Generator” y pasa a ser un **Part 01 Matching Offline Simulator**, con contenido previamente elaborado y una experiencia centrada en práctica, evaluación y retroalimentación.
