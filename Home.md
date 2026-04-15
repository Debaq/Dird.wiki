# DIRD+ — Documentación

Plataforma de detección de retinopatía diabética con IA ejecutada íntegramente en el navegador.

---

## Comenzar

- [Instalación](01.-Installation)
- [Stack Tecnológico](02.-Tech-Stack)

## Contexto y Estrategia

- [Problema de Salud Pública](11.-Problema-de-Salud-Publica) — Epidemiología, contexto Chile, brecha de tamizaje
- [Análisis Competitivo](12.-Analisis-Competitivo) — DART, IDx-DR, Google ARDA, EyeArt y más
- [Referencias Científicas](13.-Referencias-Cientificas) — 38 papers y reportes citados

## Arquitectura

- [Pantallas y Rutas](03.-Core-Screens) — Estructura de navegación de la app
- [Stores](04.-Stores) — Estado global con Zustand

## Datos y Persistencia

- [Base de Datos](05.-Database) — Esquema IndexedDB (Dexie, 9 tablas, 16 migraciones)
- [Import y Export](06.-Imports-&-Exports) — Formato `.dird` (ZIP portable)

## Pipelines y Flujos

- [Contribuciones](07.-Contribution-Pipeline) — Envío de datos al dataset compartido
- [Reportes](08.-Report-Pipeline) — Generación de PDF (preview/final)
- [Tokens](09.-Token-Pipeline) — Sistema de tokens para informes

## IA y Análisis Clínico

- [Inferencia IA](10.-Inference-&-AI-Processing-Subsystem) — Pipeline ONNX Runtime Web
- [Guías Clínicas](14.-Guias-Clinicas) — Sistema pluggable (ICDR 2024, MINSAL 2017)
