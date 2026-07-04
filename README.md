# 🤖 Ecosistema de Automatización IA Autónomo para Negocios

**Pipeline Editorial de Contenido con IA — Bethesda Marketing**

Proyecto final del curso de Automatización IA. Sistema de generación de contenido para redes sociales que combina un orquestador (n8n), una base de datos dinámica (Airtable), un agente de IA con RAG (Google Gemini) y un canal de salida (Gmail), con validación humana obligatoria antes de publicar.

---

## 📋 Índice

- [Descripción del proyecto](#-descripción-del-proyecto)
- [Arquitectura](#-arquitectura)
- [Stack tecnológico](#-stack-tecnológico)
- [Cómo funciona el flujo](#-cómo-funciona-el-flujo)
- [Manejo de errores y resiliencia](#-manejo-de-errores-y-resiliencia)
- [Validación humana (HITL)](#-validación-humana-hitl)
- [Base de datos](#-base-de-datos)
- [Test de estrés / evidencias](#-test-de-estrés--evidencias)
- [Contenido del repositorio](#-contenido-del-repositorio)
- [Enlaces](#-enlaces)
- [Autor](#-autor)

---

## 📝 Descripción del proyecto

El sistema automatiza el ciclo completo de **generación de contenido editorial para redes sociales** de un cliente ficticio (Bethesda Marketing). A partir de una idea cargada en Airtable, un agente de IA redacta el copy final consultando una base de conocimiento propia de la marca (tono, servicios, CTA), y el contenido generado se somete a **aprobación humana por email** antes de marcarse como listo para publicar.

El objetivo es eliminar el trabajo manual de redacción y coordinación, sin perder el control humano sobre lo que finalmente se publica.

## 🏗️ Arquitectura

![Diagrama de Arquitectura](./Falla%20simulada%20ERROR%20N8N.png)

El flujo se divide en tres bloques funcionales:

1. **Disparo y generación** — Airtable Trigger → validación de datos → RAG → Agente de IA
2. **Validación humana (HITL)** — email de aprobación → espera de respuesta → verificación
3. **Cierre del ciclo** — confirmación en el mismo hilo de email → actualización de estado final

Cada bloque cuenta con su propia ruta de error, de forma que ningún fallo interrumpe el sistema sin dejar registro.

📄 El diagrama detallado y la explicación nodo por nodo están en [`Arquitectura_del_Pipeline.pdf`](./Arquitectura_del_Pipeline.pdf).

## ⚙️ Stack tecnológico

| Categoría | Herramienta | Función en el pipeline |
|---|---|---|
| **Orquestador** | n8n | Motor principal del flujo, conecta todos los servicios |
| **Base de datos** | Airtable | Memoria del sistema: estado, contenido, base de conocimiento |
| **Procesamiento IA** | Google Gemini (Agente + RAG + Memoria) | Genera el copy usando contexto de marca |
| **Canal de salida** | Gmail | Notificaciones HITL, alertas de error, confirmaciones |

> **Nota:** la consigna sugiere OpenAI (GPT) o Anthropic (Claude) como motor de IA. Se optó por Google Gemini dentro del nodo AI Agent de n8n, manteniendo la misma lógica de agente + RAG + memoria.

## 🔄 Cómo funciona el flujo

1. **Airtable Trigger** detecta un nuevo registro (o cambio) en la tabla `Clientes`, sin intervención manual.
2. **EXISTE USUARIO?** (If) valida que el registro tenga los datos mínimos antes de continuar.
3. **Get Base de Conocimiento** recupera de Airtable el contexto de marca (tono, CTA, servicios) — esta es la lógica RAG del sistema.
4. **AI Agent** (Google Gemini + Simple Memory) genera el copy final con variables dinámicas del registro y un límite de tokens de salida (`maxOutputTokens: 700`) para controlar costos.
5. El resultado se guarda en Airtable y dispara el email de **aprobación humana (HITL)**.
6. Según la respuesta del humano, el flujo actualiza el estado final y responde dentro del mismo hilo de correo.

## 🛡️ Manejo de errores y resiliencia

Se implementaron **tres rutas de error independientes**, una por cada punto de fallo posible del pipeline. Todas siguen el mismo patrón: `detectar → registrar estado en Airtable → notificar al equipo por email`, sin detener ni romper la ejecución del flujo.

| Punto de fallo | Disparador | Registro en Airtable | Notificación |
|---|---|---|---|
| **Datos incompletos** | Falta el campo Usuario (`EXISTE USUARIO?`) | `Estado = Datos Incompletos` | Email "Datos en tabla incompletos" |
| **Falla en consulta RAG** | Error en `Get Base de Conocimiento` (`onError: Continue Using Error Output`) | `Estado = Error` | 🚨 "[ERROR RAG] Falló la consulta a la Base de Conocimiento" |
| **Falla en generación IA** | Error en `AI Agent` (`onError: Continue Using Error Output`) | `Estado = Error` | "Notificar Error a Equipo" |

Este diseño garantiza que ante **cualquier dato faltante o fallo de API**, el sistema queda estabilizado: el registro nunca queda en un estado ambiguo y el equipo humano siempre se entera del problema sin revisar los logs de n8n.

## ✋ Validación humana (HITL)

- **HITL (Gmail):** envía un email de aprobación con la idea original, la plataforma y el contenido generado, pidiendo una respuesta de una sola palabra: `APROBADO` o `DESAPROBADO`.
- **Recepción de Email Post (Gmail Trigger):** filtro inteligente por remitente y por asunto (`subject:"Aprobacion Post"`), evitando procesar cualquier email ajeno al flujo o consumir operaciones de más.
- **APROBADO O NO? (If):** evalúa el texto de la respuesta con el operador `Starts With` sobre el snippet normalizado (`trim().toUpperCase()`), evitando el falso positivo de que "DESAPROBADO" matchee como "APROBADO".
- **POST APROBADO (Gmail — Reply):** responde dentro del mismo hilo de correo (usando el `Message ID` original), manteniendo la conversación organizada.

El flujo se **detiene por completo** en este punto hasta recibir la respuesta humana — ninguna acción de publicación ocurre sin esa validación explícita.

## 🗄️ Base de datos

La base cuenta con dos tablas relacionadas: **Clientes** (registro operativo de cada pieza de contenido) y **BaseConocimiento** (contexto de marca usado por el RAG).

| Campo | Valores posibles | Función |
|---|---|---|
| `Estado` | En Progreso · Enviado · Error · Datos Incompletos | Etapa general del registro en el pipeline |
| `APROBADO O NO` | APROBADO · DESAPROBADO | Resultado de la validación humana (HITL) |
| `Equipo Humano en...` | Sin Errores · Error al Enviar | Estado de la notificación al equipo |
| `DATOS...` | Sin Errores · Datos Incompletos | Marca si el registro llegó con información faltante |

🔗 Enlace en modo lectura: **[Ver base en Airtable](https://airtable.com/appXIPuS2l8spHCkk/shrIEr5CYny4wOpyq)**

## 🧪 Test de estrés / evidencias

Se ejecutó el flujo más de 5 veces, incluyendo el **"camino infeliz"** con datos incompletos y fallos simulados de API:

| # | Caso probado | Resultado |
|---|---|---|
| 1 | Aprobación (`APROBADO`) | ✅ Rama correcta, hilo de email respondido |
| 2 | Desaprobación (`DESAPROBADO`) | ✅ Rama correcta |
| 3 | Dato faltante (Usuario vacío) | ✅ Estado = Datos Incompletos + email de alerta |
| 4 | Falla simulada en consulta RAG | ✅ Estado = Error + email "[ERROR RAG]" |
| 5 | Falla simulada en el AI Agent | ✅ Estado = Error + email "Notificar Error a Equipo" |

| Evidencia | Archivo |
|---|---|
| Diagrama completo del flujo | [`Falla simulada ERROR N8N.png`](./Falla%20simulada%20ERROR%20N8N.png) |
| Alerta por falla en consulta RAG | [`Falla Simulada ERROR Envio Email.png`](./Falla%20Simulada%20ERROR%20Envio%20Email.png) |
| Dato incompleto (Usuario vacío) | [`Falla Simulada ERROR Airtable Usuario.png`](./Falla%20Simulada%20ERROR%20Airtable%20Usuario.png) |
| Aprobación humana (HITL) exitosa | [`HITL EJECUCION EXITOSA.png`](./HITL%20EJECUCION%20EXITOSA.png) |
| Resultado final sin errores | [`AIRTABLE EJECUCION EXITOSA.png`](./AIRTABLE%20EJECUCION%20EXITOSA.png) |
| Flujo completo corriendo sin errores | [`FLOW CORRIENDO SIN ERRORES.mp4`](./FLOW%20CORRIENDO%20SIN%20ERRORES.mp4) |

El detalle completo de cada caso está documentado en el PDF de arquitectura.

🎥 **Video demo:** mostrando el trigger, el procesamiento en el orquestador y el resultado final →
**[Ver video en Google Drive](https://drive.google.com/file/d/1pQO4R9KCuESeX7qpq9EWCQ3a5HodBmXG/view?usp=sharing)**

## 📁 Contenido del repositorio

```
├── README.md                                  # Este archivo
├── Arquitectura_del_Pipeline.pdf              # Documento de arquitectura completo
├── Arquitectura del Pipeline.json             # Workflow exportado de n8n
├── Falla simulada ERROR N8N.png               # Diagrama completo del flujo
├── Falla Simulada ERROR Envio Email.png       # Evidencia: alerta por falla en RAG
├── Falla Simulada ERROR Airtable Usuario.png  # Evidencia: dato incompleto
├── HITL EJECUCION EXITOSA.png                 # Evidencia: aprobación humana
├── AIRTABLE EJECUCION EXITOSA.png             # Evidencia: resultado final
└── FLOW CORRIENDO SIN ERRORES.mp4             # Video: flujo completo en ejecución
```

## 🔗 Enlaces

- 📄 **Documento de arquitectura:** [`Arquitectura_del_Pipeline.pdf`](./Arquitectura_del_Pipeline.pdf)
- ⚙️ **Blueprint del flujo (n8n):** [`Arquitectura del Pipeline.json`](./Arquitectura%20del%20Pipeline.json)
- 🗂️ **Base de datos (Airtable, modo lectura):** [airtable.com/appXIPuS2l8spHCkk/shrIEr5CYny4wOpyq](https://airtable.com/appXIPuS2l8spHCkk/shrIEr5CYny4wOpyq)
- 🎥 **Video demo:** [Ver en Google Drive](https://drive.google.com/file/d/1pQO4R9KCuESeX7qpq9EWCQ3a5HodBmXG/view?usp=sharing)

## 👤 Autor

**Eduardo Ahumada**
Proyecto final — Curso de Automatización IA · Julio 2026
# Entrega-Final-Ecosistema-de-Automatizaci-n-IA-Aut-nomo-para-Negocios---Eduardo-Ahumada
