# Introducción al Análisis y Diseño de Sistemas — Resumen

*Curso Análisis y Diseño de Sistemas — II Semestre 2026*

## 1. Análisis y Diseño de Sistemas

Es un **proceso organizacional complejo** a través del cual los sistemas de información basados en computadoras son **desarrollados y mantenidos**.

### El problema
- Existe una **brecha** entre la persona usuaria y quien analiza el sistema.
- El **usuario** habla de su **negocio**; el **analista** habla de **tecnología**.

### La respuesta
- **Transformar** las necesidades del negocio en **especificaciones, modelos y arquitecturas**.
- Lograr una **comunicación efectiva**.
- **Involucrar al usuario** en todas las etapas del proceso.

---

## 2. ¿Qué es un Sistema?

- Un sistema es un **conjunto de elementos o componentes** que **interactúan** para lograr **objetivos**.
- Todo sistema tiene: **entradas (input)**, **mecanismos de procesamiento (processing)**, **salidas (output)** y **retroalimentación (feedback)**.

**Ejemplo clásico:** un lavado de autos (car wash) — entra un auto sucio (input), pasa por el proceso de lavado (processing), sale un auto limpio (output), y el sistema puede recibir retroalimentación sobre el resultado (feedback).

---

## 3. Las Siete Características de un Sistema

*(Tomado de Valacich, J., 2012, p. 34)*

| # | Característica | Descripción |
|---|---|---|
| 1 | **Componentes** | Las partes que forman el sistema |
| 2 | **Interrelaciones** | Cómo los componentes dependen entre sí |
| 3 | **Frontera (boundary)** | Qué está dentro y qué está fuera del sistema |
| 4 | **Propósito** | La razón de ser o el objetivo del sistema |
| 5 | **Entorno** | Lo que rodea al sistema y lo afecta |
| 6 | **Interfaces** | Puntos de contacto entre el sistema y su entorno |
| 7 | **Restricciones** | Límites que el sistema debe respetar |

> **Actividad de clase:** describir la universidad como un sistema, identificando su entrada, salida, frontera, componentes, interrelaciones, restricciones, propósito, interfaces y entorno.

---

## 4. Sistema de Información

Según **Kurbel (2008, p. 4)**, los sistemas de información son **sistemas basados en computadoras** que:

1. **Procesan** información o datos de entrada.
2. **Almacenan y recuperan** información.
3. **Producen** nueva información.

...con el fin de **resolver tareas automáticamente** o **soportar a los seres humanos** en la operación, control y toma de decisiones de una organización.

> **Actividad de clase:** identificar en el sistema de **Ematrícula** las entradas (qué datos recibe y de quién), el procesamiento (qué reglas aplica) y las salidas (qué produce y para quién).

### Componentes de un Sistema de Información

| Componente | Descripción |
|---|---|
| **Software** | Los programas que ejecutan la lógica |
| **Hardware** | Los equipos donde se ejecuta el sistema |
| **Telecomunicaciones** | La red que conecta todo |
| **Bases de datos** | Dónde se almacena la información |
| **Procedimientos** | Cómo se opera el sistema |
| **Personas** | Quienes lo usan y lo mantienen |
| **Manuales y documentación** | No debe olvidarse como parte del sistema |

---

## 5. Descomposición y Modularidad

### Descomposición
- Es el **proceso de dividir el sistema en componentes más pequeños**.
- Le permite a la persona analista:
  - Dividir un sistema en **subsistemas** pequeños, manejables y comprensibles.
  - **Concentrarse en un área a la vez**, sin interferencia de otras áreas.
  - **Construir componentes** de forma independiente, con la ayuda de diferentes analistas.

### Modularidad
- Consiste en **dividir un sistema en módulos** de un tamaño relativamente uniforme.
- Los módulos **simplifican el diseño** del sistema.

### Acoplamiento
- Los subsistemas que **dependen uno del otro** están **acoplados**.
- **Se busca un acoplamiento bajo** (menor dependencia entre módulos = mejor diseño).

### Cohesión
- Es el **grado** en el que un subsistema **realiza una sola función**.
- **Se busca una cohesión alta** (cada módulo enfocado en una única responsabilidad).

---

## Mapa Conceptual

```
ANÁLISIS Y DISEÑO DE SISTEMAS
│
├── El problema: brecha usuario–analista
├── La respuesta: especificaciones, comunicación, participación del usuario
│
├── ¿QUÉ ES UN SISTEMA?
│   ├── Input → Processing → Output → Feedback
│   └── 7 características (Valacich, 2012)
│       Componentes | Interrelaciones | Frontera | Propósito
│       Entorno | Interfaces | Restricciones
│
├── SISTEMA DE INFORMACIÓN (Kurbel, 2008)
│   ├── Procesa, almacena/recupera, produce información
│   └── Componentes: software, hardware, telecomunicaciones,
│       bases de datos, procedimientos, personas, documentación
│
└── DESCOMPOSICIÓN Y MODULARIDAD
    ├── Descomposición → subsistemas manejables
    ├── Modularidad → módulos uniformes
    ├── Acoplamiento (buscar: bajo)
    └── Cohesión (buscar: alta)
```

---

# Quiz de Autoevaluación — 30 Preguntas de Opción Múltiple

*Instrucciones: selecciona la alternativa correcta (a, b, c o d) para cada pregunta.*

**1.** El Análisis y Diseño de Sistemas se define como:
- a) Un lenguaje de programación
- b) Un proceso organizacional complejo mediante el cual se desarrollan y mantienen sistemas de información basados en computadoras
- c) Un tipo de base de datos
- d) Una metodología exclusiva de hardware

**2.** ¿Cuál es "el problema" central que aborda el análisis y diseño de sistemas?
- a) La falta de hardware suficiente
- b) La brecha entre la persona usuaria y quien analiza el sistema
- c) El costo elevado del software
- d) La ausencia de internet

**3.** Según el material, ¿de qué habla el usuario y de qué habla el analista?
- a) Ambos hablan de tecnología
- b) El usuario habla de su negocio; el analista habla de tecnología
- c) Ambos hablan solo de presupuesto
- d) El usuario habla de tecnología; el analista habla de negocio

**4.** ¿Cuál es "la respuesta" propuesta ante la brecha usuario-analista?
- a) Ignorar al usuario durante el desarrollo
- b) Transformar las necesidades en especificaciones, modelos y arquitecturas, con comunicación efectiva
- c) Reducir el número de reuniones
- d) Delegar todo el proceso al departamento de TI

**5.** Según la respuesta al problema, el usuario debe ser involucrado:
- a) Solo al inicio del proyecto
- b) Solo al final del proyecto
- c) En todas las etapas del proceso
- d) Únicamente durante las pruebas

**6.** Un sistema se define como:
- a) Un programa de computadora exclusivamente
- b) Un conjunto de elementos o componentes que interactúan para lograr objetivos
- c) Una base de datos relacional
- d) Un manual de procedimientos

**7.** ¿Cuáles son los cuatro elementos que tienen todos los sistemas según el material?
- a) Software, hardware, red y personas
- b) Entradas, procesamiento, salidas y retroalimentación
- c) Componentes, frontera, propósito y entorno
- d) Análisis, diseño, desarrollo y pruebas

**8.** En el ejemplo del "car wash" (lavado de autos), el auto sucio que ingresa representa:
- a) El output
- b) El feedback
- c) El input
- d) El processing

**9.** En el ejemplo del "car wash", el proceso de lavado en sí mismo representa:
- a) El input
- b) El processing
- c) El output
- d) El feedback

**10.** ¿De qué autor y año se toman las siete características de un sistema?
- a) Kurbel (2008)
- b) Valacich, J. (2012)
- c) Mankiw (2020)
- d) Samuelson (1990)

**11.** ¿Cuántas características de un sistema se describen en el material?
- a) Cinco
- b) Seis
- c) Siete
- d) Ocho

**12.** La característica "Componentes" de un sistema se refiere a:
- a) Los límites que debe respetar el sistema
- b) Las partes que forman el sistema
- c) Lo que rodea al sistema
- d) Los puntos de contacto con el entorno

**13.** La característica "Interrelaciones" se refiere a:
- a) Las partes que forman el sistema
- b) Cómo dependen entre sí los componentes
- c) La razón de ser del sistema
- d) Los límites del sistema

**14.** La "Frontera" (boundary) de un sistema define:
- a) El propósito del sistema
- b) Qué está dentro y qué está fuera del sistema
- c) Los puntos de contacto con el entorno
- d) Las restricciones del sistema

**15.** El "Propósito" de un sistema se refiere a:
- a) Los componentes que lo forman
- b) Para qué existe el sistema
- c) Su frontera
- d) Su entorno

**16.** El "Entorno" de un sistema es:
- a) Lo que rodea al sistema y le afecta
- b) Los componentes internos
- c) Las restricciones legales únicamente
- d) El propósito del sistema

**17.** Las "Interfaces" de un sistema son:
- a) Los componentes internos exclusivamente
- b) Los puntos de contacto con el entorno
- c) Las restricciones que debe respetar
- d) El propósito general

**18.** Las "Restricciones" de un sistema se refieren a:
- a) Los puntos de contacto con el entorno
- b) Los límites que el sistema debe respetar
- c) Las entradas del sistema
- d) Las salidas del sistema

**19.** Según Kurbel (2008), un sistema de información es:
- a) Un sistema basado en computadoras que procesa, almacena/recupera y produce información
- b) Únicamente una base de datos
- c) Un conjunto de manuales impresos
- d) Un dispositivo de hardware exclusivamente

**20.** ¿Para qué sirven los sistemas de información según Kurbel (2008)?
- a) Solo para almacenar archivos
- b) Para resolver tareas automáticamente o soportar a las personas en operación, control y toma de decisiones
- c) Exclusivamente para comunicación entre empleados
- d) Solo para generar reportes financieros

**21.** En la actividad sobre Ematrícula, ¿qué se debe identificar como "procesamiento"?
- a) Qué datos recibe el sistema y de quién
- b) Qué reglas aplica el sistema
- c) Qué produce el sistema y para quién
- d) Cuál es la frontera del sistema

**22.** ¿Cuál de los siguientes es un componente de un Sistema de Información según el material?
- a) La curva de Phillips
- b) El software
- c) El costo de oportunidad
- d) La ventaja comparativa

**23.** El componente "Telecomunicaciones" de un sistema de información se refiere a:
- a) Los programas que ejecutan la lógica
- b) La red que conecta todo
- c) Dónde se almacena la información
- d) Quiénes usan el sistema

**24.** ¿Dónde se almacena la información en un sistema de información?
- a) En el hardware exclusivamente
- b) En las bases de datos
- c) En los procedimientos
- d) En las telecomunicaciones

**25.** El componente "Procedimientos" se refiere a:
- a) Los equipos donde se ejecuta el sistema
- b) Cómo se opera el sistema
- c) Quiénes lo usan y mantienen
- d) La red que lo conecta

**26.** Además de software, hardware, telecomunicaciones, bases de datos, procedimientos y personas, ¿qué otro componente no debe olvidarse?
- a) Los incentivos económicos
- b) Los manuales y documentación
- c) La curva de transformación
- d) El costo marginal

**27.** La descomposición se define como:
- a) El proceso de unir varios sistemas en uno solo
- b) El proceso de dividir el sistema en componentes más pequeños
- c) La eliminación de módulos innecesarios
- d) La documentación final de un proyecto

**28.** ¿Cuál de las siguientes NO es una ventaja de la descomposición mencionada en el material?
- a) Dividir el sistema en subsistemas manejables y comprensibles
- b) Concentrarse en un área a la vez sin interferencia de otras
- c) Construir componentes de forma independiente con distintos analistas
- d) Eliminar por completo la necesidad de comunicación con el usuario

**29.** La modularidad consiste en:
- a) Dividir un sistema en módulos de tamaño relativamente uniforme
- b) Unir todos los subsistemas en un solo módulo
- c) Eliminar las interfaces del sistema
- d) Aumentar la frontera del sistema

**30.** Respecto al acoplamiento y la cohesión, el diseño de sistemas busca:
- a) Acoplamiento alto y cohesión baja
- b) Acoplamiento bajo y cohesión alta
- c) Acoplamiento alto y cohesión alta
- d) Acoplamiento bajo y cohesión baja

---

## Clave de Respuestas

| # | Resp. | # | Resp. | # | Resp. |
|---|---|---|---|---|---|
| 1 | b | 11 | c | 21 | b |
| 2 | b | 12 | b | 22 | b |
| 3 | b | 13 | b | 23 | b |
| 4 | b | 14 | b | 24 | b |
| 5 | c | 15 | b | 25 | b |
| 6 | b | 16 | a | 26 | b |
| 7 | b | 17 | b | 27 | b |
| 8 | c | 18 | b | 28 | d |
| 9 | b | 19 | a | 29 | a |
| 10 | b | 20 | b | 30 | b |

