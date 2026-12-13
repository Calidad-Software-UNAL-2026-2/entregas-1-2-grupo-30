# Mapa de Procesos y Modelo de Ciclo de Vida — TextExtract

> Generado con el workflow de flujo único. El modelo de ciclo de vida
> (iterativo e incremental), su justificación y su diagrama se
> documentan en la wiki, página `04c-Modelo-Ciclo-Vida`.
> Los procesos siguen la ISO/IEC/IEEE 12207:2017.

## Proceso: Stakeholder Needs and Requirements Definition (6.4.2)

- **Entradas:** Modelo verbal y su extensión (Paso 1)
- **Actividades:** Identificar actores; definir necesidades de negocio y de interesados
- **Salidas:** Necesidades documentadas (wiki 02b-02d)
- **Recursos:** Analista, marco BABOK v3

## Proceso: System/Software Requirements Definition (6.4.3)

- **Entradas:** Necesidades de interesados
- **Actividades:** Definir requisitos funcionales y no funcionales; definir requisitos de interfaz; validarlos
- **Salidas:** 43 requisitos en issues (RF/RNF), wiki 02e
- **Recursos:** Analista, formularios de issues de GitHub

## Proceso: Design Definition (6.4.5)

- **Entradas:** Requisitos (RF/RNF)
- **Actividades:** Diseñar el pipeline OCR (preprocesamiento, motor, post-corrección), el modelo de datos y el editor
- **Salidas:** Documento de arquitectura y diseño
- **Recursos:** Arquitecto de software, motor OCR (Tesseract/PaddleOCR u otro)

## Proceso: Implementation (6.4.7)

- **Entradas:** Diseño
- **Actividades:** Codificar los módulos (MOD-01 a MOD-06); pruebas unitarias; integración continua
- **Salidas:** Módulos construidos
- **Recursos:** Desarrolladores, lenguajes (Python/JS), repositorio GitHub

## Proceso: Verification (6.4.9)

- **Entradas:** Productos de trabajo de cada incremento
- **Actividades:** Verificar que lo construido cumple los requisitos (incluida precisión >= 95% contra un conjunto de referencia)
- **Salidas:** Reportes de verificación, defectos detectados
- **Recursos:** Analista de calidad, conjunto de documentos de prueba (ground truth)

## Proceso: Validation (6.4.11)

- **Entradas:** Producto en entorno de uso
- **Actividades:** Validar con usuarios reales (pruebas de usabilidad SUS >= 70)
- **Salidas:** Resultados de validación, puntaje SUS
- **Recursos:** Usuarios de prueba, cuestionario SUS

