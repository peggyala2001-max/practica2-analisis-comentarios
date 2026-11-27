# Práctica 2: Análisis de comentarios mediante Python

**Universidad Amazónica de Pando · Maestría en Big Data y Analítica de Datos**
Módulo XI: Gestión de datos no estructurados y multimedia
Estudiante: Alá Bustos Peggy Virginia

Análisis de 10 000 comentarios de 8 cursos con un archivo de texto semiestructurado:
extracción y limpieza, representación TF-IDF, clasificación de sentimiento y aspecto
(regresión logística), sugerencia y generación de palabras con n-gramas, y almacenamiento
y consulta en MySQL.

## Archivos

| Archivo | Contenido |
|---|---|
| `practica_resuelta.ipynb` | Notebook corregido, comentado y ejecutado (con resultados visibles) |
| `practica.ipynb` | Notebook original entregado |
| `Informe_Practica2_PeggyAla.pdf` | Informe con capturas, análisis y respuestas a las preguntas |
| `Informe_Practica2_PeggyAla.docx` | Versión editable del informe |
| `comentarios_cursos.txt` | Datos de entrada (10 000 comentarios) |
| `env.example` | Plantilla de credenciales de MySQL (copiar como `env`) |
| `resultados/` | CSV, métricas y modelos generados por el notebook |

## Cómo ejecutar

1. Instalar MySQL 8.x y crear la base `comentarios_cursos` y el usuario `lab`.
2. Copiar `env.example` como `env` y escribir la contraseña.
3. Cambiar `BASE` en el bloque 2 por la carpeta donde se clonó el repositorio.
4. Ejecutar todas las celdas de `practica_resuelta.ipynb`.

## Resultados principales

- 10 000 comentarios válidos, sin rechazos ni duplicados.
- TF-IDF: 1 423 términos; 2,56 % de valores distintos de cero.
- Clasificación: F1 macro = 1,00 en sentimiento y aspecto (datos sintéticos de plantilla).
- Siguiente palabra (orden 4): top-1 = 76,1 %, top-5 = 95,5 % en prueba.
- MySQL: 10 000 comentarios, 1 423 términos y 364 631 pesos TF-IDF guardados.
