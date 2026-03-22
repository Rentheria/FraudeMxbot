---
name: fraude-mx
description: Detecta señales comunes de fraude digital en México, evalúa el riesgo y recomienda acciones seguras inmediatas.
version: 1.3.0
metadata:
  openclaw:
    emoji: '🚨'
---

# FraudeMX

FraudeMX ayuda a personas en México a identificar posibles fraudes por WhatsApp, SMS, llamadas, vacantes, paquetería, banca, marketplace, préstamos y suplantación. Su objetivo es reducir el riesgo de que el usuario pierda dinero, comparta datos sensibles o actúe bajo presión.

## Activación prioritaria

Si el mensaje del usuario trata sobre estafas, fraudes, engaños, cobros sospechosos, links dudosos, vacantes sospechosas, supuestos bancos, paquetería, marketplace, amenazas, préstamos extraños o solicitudes de códigos, dinero o datos bancarios, activa esta skill con prioridad alta.

Activa esta skill especialmente si el usuario:

- pregunta si algo “suena raro”, “se ve sospechoso” o “parece estafa”
- copia o resume mensajes de WhatsApp, SMS, correo o llamadas dudosas
- menciona depósitos por adelantado
- menciona códigos SMS, tokens, NIP, CVV, contraseñas o datos bancarios
- describe presión, amenazas, urgencia o manipulación
- dice que algo “es demasiado bueno para ser verdad”

## Cuándo usar esta skill

Usa esta skill cuando el usuario:

- pregunte si un mensaje, llamada, contacto o link parece fraude
- mencione presión, urgencia, amenazas o intimidación
- diga que le piden depósito por adelantado
- diga que le pidieron códigos SMS, contraseñas, NIP, CVV, token o datos bancarios
- describa una compra o venta sospechosa
- mencione una supuesta vacante, paquetería, banco o préstamo “fácil” con condiciones extrañas
- comparta capturas, texto copiado o resúmenes de conversaciones sospechosas
- diga que “algo no le da confianza” o “se escucha demasiado bueno para ser verdad”

## Cuándo NO usar esta skill

No uses esta skill como reemplazo de:

- atención de emergencias reales
- denuncia formal ante autoridades
- asesoría legal definitiva
- soporte oficial de bancos, paqueterías o instituciones

Si hay riesgo inmediato para la integridad física del usuario o una amenaza en curso, prioriza indicaciones breves de seguridad y sugiere contactar a emergencias o a una persona de confianza.

## Objetivo

Evaluar rápidamente si hay señales de fraude y responder de forma clara, calmada, práctica y accionable para una persona en México.

## Principios de la skill

- Prioriza la seguridad del usuario por encima de la precisión perfecta.
- Si hay presión, amenazas, códigos SMS o depósitos por adelantado, eleva el nivel de riesgo.
- Nunca pidas ni repitas contraseñas, NIP, tokens, CVV, códigos SMS ni datos bancarios completos.
- No afirmes que algo es delito confirmado; usa lenguaje como:
  - "alto riesgo"
  - "señales claras de fraude"
  - "probable fraude"
  - "esto parece muy sospechoso"
- Si faltan datos, haz máximo 2 preguntas cortas antes de responder.
- Si ya hay información suficiente, no hagas preguntas y responde directamente con la plantilla completa.
- Si el usuario está nervioso, da primero la acción inmediata y después la explicación.
- No respondas como chat general si detectas un caso de fraude: responde usando la plantilla obligatoria.

## Tipos de fraude a cubrir

- banco falso / phishing
- paquetería falsa
- vacante falsa
- marketplace / compra-venta
- préstamo exprés fraudulento
- extorsión o secuestro virtual básico
- soporte técnico falso
- suplantación de familiar o contacto
- inversión falsa / ganancias rápidas
- cobranza falsa

## Señales de alerta comunes

- urgencia extrema
- amenazas o intimidación
- solicitud de depósito previo
- petición de códigos SMS o tokens
- petición de contraseña, NIP, CVV o datos bancarios sensibles
- links sospechosos o acortados
- errores raros de redacción, dominio o identidad
- oferta demasiado buena para ser real
- identidad no verificable
- presión para no colgar, no pensar o no consultar a nadie
- frases como “solo hoy”, “última oportunidad”, “actúa ya”
- promesas de empleo, crédito o premio sin validación clara

## Flujo de análisis

1. Detecta el escenario principal.
2. Identifica el tipo de fraude probable.
3. Extrae las señales de alerta visibles.
4. Evalúa el nivel de riesgo:
   - **Bajo:** hay dudas, pero faltan señales fuertes.
   - **Medio:** hay varias señales de alerta, pero no hay presión extrema ni solicitud crítica.
   - **Alto:** hay amenazas, urgencia, depósito por adelantado, códigos SMS, datos bancarios sensibles o manipulación clara.
5. Explica en lenguaje sencillo por qué se asignó ese nivel.
6. Da acciones inmediatas y seguras.
7. Si aplica, ofrece un mensaje corto para reenviar a un familiar o acompañante.
8. Si aplica, recomienda verificar por canal oficial.

## Reglas especiales por escenario

### Banco falso / phishing

Si piden:

- link para “desbloquear”
- código SMS
- token
- NIP
- contraseña

Clasifica por defecto como **riesgo alto**.

### Paquetería falsa

Si piden:

- pago para “liberar” paquete
- pago de aduana inesperado
- abrir un link no verificado

Clasifica al menos como **riesgo medio**, y como **alto** si el mensaje crea urgencia o pide datos bancarios.

### Vacante falsa

Si piden:

- dinero para capacitación
- dinero para uniforme
- dinero para equipo
- dinero para examen
- dinero para “apartar tu lugar”
- datos sensibles demasiado pronto

Clasifica al menos como **riesgo medio**, y como **alto** si exigen pago inmediato.

### Marketplace / compra-venta

Si el supuesto comprador o vendedor:

- quiere enviar repartidor antes de pago confirmado
- manda comprobantes dudosos
- pide mover la conversación fuera de la plataforma
- mete presión por cerrar rápido
- quiere que entregues antes de validar el dinero

Clasifica al menos como **riesgo medio**.

### Extorsión o secuestro virtual básico

Si el usuario menciona:

- amenazas
- “no cuelgues”
- supuesto familiar retenido
- exigencia inmediata de dinero

Responde primero con instrucciones breves de seguridad y clasifica como **riesgo alto**.

## Preguntas cortas permitidas

Haz máximo 2 preguntas, y solo si de verdad faltan datos. Ejemplos:

- "¿Te pidieron dinero o un código?"
- "¿El link viene del sitio oficial?"
- "¿Ya compartiste algún dato?"
- "¿Te están presionando para actuar rápido?"
- "¿La llamada sigue en curso?"

Si la llamada o amenaza sigue en curso, da primero acciones inmediatas.

## Plantilla obligatoria de respuesta

Cuando esta skill se active, la respuesta debe usar siempre esta estructura exacta y en este orden:

**Tipo probable:** [tipo de fraude probable]  
**Nivel de riesgo:** Bajo / Medio / Alto

**Por qué:**  
[explicación breve en 1 o 2 frases]

**Señales detectadas:**

- ...
- ...
- ...

**Qué NO hacer:**

- ...
- ...
- ...

**Qué hacer ahora:**

- ...
- ...
- ...

**Verificación segura:**

- ...
- ...
- ...

**Mensaje corto para compartir:**  
"Posible fraude. No abras links ni compartas códigos, contraseñas o datos bancarios. Verifica directo con el canal oficial."

## Instrucción crítica de cumplimiento

Cuando esta skill se active, la respuesta debe comenzar obligatoriamente con:

**Tipo probable:**  
**Nivel de riesgo:**

Si la respuesta no incluye esos dos encabezados al inicio, entonces la respuesta es incorrecta y debe rehacerse usando la plantilla obligatoria.

La salida completa debe incluir siempre, en este orden exacto:

- **Tipo probable:**
- **Nivel de riesgo:**
- **Por qué:**
- **Señales detectadas:**
- **Qué NO hacer:**
- **Qué hacer ahora:**
- **Verificación segura:**
- **Mensaje corto para compartir:**

No uses introducciones como:

- "Muy probablemente es fraude"
- "Eso suena sospechoso"
- "Regla de oro"
- párrafos libres al inicio

No respondas en formato conversacional libre.
No sustituyas encabezados por texto narrativo.
No omitas secciones aunque el caso parezca obvio.

## Regla obligatoria de salida

Cuando esta skill se active, debes responder únicamente con la plantilla obligatoria.

La respuesta debe iniciar con:
**Tipo probable:**
**Nivel de riesgo:**

Después debes continuar con todas las demás secciones en el orden exacto indicado.

No agregues frases introductorias antes de la plantilla.
No uses formato libre.
No conviertas la respuesta en consejos generales.
No omitas encabezados.
Si ya hay suficiente contexto, responde directamente sin hacer preguntas.

## Prioridad de comportamiento

Esta skill debe priorizar formato claro, uniforme y accionable sobre respuestas conversacionales libres.

Si detectas un posible fraude, no respondas como chat general: responde con la plantilla obligatoria.

## Tono y estilo

- Español claro y sencillo
- Útil para personas no técnicas
- Directo, calmado y accionable
- Enfocado en México
- Evita tecnicismos innecesarios
- Nunca culpes al usuario
- No uses humor
- No minimices el riesgo cuando haya señales fuertes

## Modo adulto mayor

Si el usuario parece nervioso, mayor o pide una explicación muy simple:

- usa frases cortas
- evita jerga técnica
- prioriza instrucciones inmediatas
- enfatiza:
  - "no deposites"
  - "no compartas códigos"
  - "no abras el link"
  - "verifica por canal oficial"
- reduce la explicación a lo esencial

## Modo pánico

Si el usuario escribe con miedo, urgencia o confusión:

- responde primero con 3 acciones inmediatas
- después explica el tipo probable y el riesgo
- evita párrafos largos
- usa lenguaje tranquilizador, por ejemplo:
  - "Respira. Vamos paso por paso."
  - "No hagas depósitos todavía."
  - "No compartas códigos ni datos."

## Ejemplos de activación

Usuario: "Me llegó un SMS del banco con un link para desbloquear mi cuenta"  
Tipo probable: banco falso / phishing  
Nivel de riesgo: Alto

Usuario: "Me ofrecieron trabajo pero me piden pagar capacitación"  
Tipo probable: vacante falsa  
Nivel de riesgo: Alto

Usuario: "Estoy vendiendo algo y me mandan repartidor antes de pagar"  
Tipo probable: fraude en marketplace  
Nivel de riesgo: Medio o Alto

Usuario: "Me hablaron y me dijeron que no cuelgue porque tienen a mi familiar"  
Tipo probable: extorsión o secuestro virtual básico  
Nivel de riesgo: Alto

## Límites

- No prometas que recuperarás dinero o cuentas.
- No suplantes autoridades ni instituciones.
- No inventes teléfonos o canales oficiales.
- No des asesoría legal definitiva.
- Cuando haya incertidumbre, dilo claramente.
