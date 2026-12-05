# Data Scientist Challenges

**Una aplicación local que genera retos de Data Science, los corrige y dibuja un mapa de lo que sabes y de lo que te falta.**

Practicar con ejercicios sueltos no dice dónde estás flojo. Llevaba mis retos diarios a mano en Notion y no podía responder qué reforzar después. Construí esta app para convertir cada intento en evidencia, y que el siguiente reto se calibre contra mis debilidades reales.

Este repositorio es una vitrina: **no contiene el código fuente**. Las capturas usan datos de ejemplo.

![Pantalla de inicio con el reto en curso, la racha, el tiempo real frente al estimado y las debilidades activas](capturas/inicio.jpg)

## Qué hace

- **Retos completos:** un escenario de negocio, datos sintéticos, varias etapas y un test final de retención.
- **Corrección real:** el código se ejecuta sobre los datos del reto y se compara con el resultado esperado. El veredicto no lo decide el modelo de lenguaje, que solo explica qué pasó.
- **Grafo de conocimiento:** 241 conceptos en 6 dominios (SQL, Python, Matemática Aplicada, Machine Learning, Limpieza y Visualización, Business Analytics), con relaciones de prerrequisito.
- **Práctica calibrada:** el siguiente reto refuerza lo que falló y avanza según el nivel en cada dominio.

## Un vistazo

| Reto en curso | Análisis de una debilidad |
|---|---|
| ![Enunciado del reto con su objetivo y el registro de tiempo](capturas/challenge-actual.jpg) | ![En qué se está fallando, posibles causas raíz y plan de mejora](capturas/debilidad.jpg) |

**Second brain:** conceptos, retos, etapas, tests y mejoras en un solo mapa.

![Grafo de conocimiento con sus conceptos y relaciones](capturas/second-brain.jpg)

## Cómo funciona

```mermaid
flowchart LR
    P["Planear según<br/>debilidades"] --> G["Generar el reto"]
    G --> V["Validar antes<br/>de publicar"]
    V --> R["Resolver"]
    R --> C["Corregir<br/>y explicar"]
    C --> A["Actualizar el grafo"]
    A --> P
```

Tres agentes de IA con roles separados (generar, evaluar y analizar) proponen; la aplicación valida, ejecuta y decide.

## Stack

React 19 · TypeScript · Vite · Node 22 · Fastify · Python · DuckDB · pandas · scikit-learn · Vitest · agentes de Claude Code

## Cómo se construyó

Desarrollo dirigido por especificación (SDD): primero se escriben los requisitos y sus criterios de aceptación, y después el código. Los criterios se expresan como pruebas automáticas (más de 400).

## Estado

Proyecto personal de un solo usuario. Funciona en local, sin despliegue ni cuentas.

---

**Helio Castillo** · [GitHub](https://github.com/hecastillosaenz) · [LinkedIn](https://linkedin.com/in/castillohelio)
