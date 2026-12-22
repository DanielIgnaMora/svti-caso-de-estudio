# SVTI Contenedores: inspección automática con visión artificial

> **El código es privado.** Este repositorio explica el problema, la arquitectura, las decisiones técnicas y los resultados medidos, sin código ni datos operativos.

## El problema

Revisar contenedores a mano exige anotar su número, juzgar su estado y guardar evidencia de cada uno. Este sistema lo hace a partir del video de cámaras IP, en un computador local y sin depender de internet.

## Mi participación

Desarrollé el proyecto entre abril y diciembre de 2026: la integración con las cámaras, la preparación de los datos y el entrenamiento de los modelos, la lectura y validación de números, la interfaz de escritorio y los reportes.

## Cómo funciona

```mermaid
flowchart LR
    A[Video de las cámaras<br/>RTSP] --> B[Detección del<br/>contenedor · YOLO]
    B --> C[Lectura del número<br/>EasyOCR + ISO 6346]
    B --> D[Estado: bueno, malo<br/>o no concluyente]
    B --> E[Marcado de daños<br/>abolladura, perforación, óxido]
    C --> F[(SQLite y<br/>evidencias)]
    D --> F
    E --> F
    F --> G[Interfaz PySide6]
    F --> H[Reporte Excel]
```

**Tecnologías:** Python 3.12, PyTorch con CUDA, Ultralytics YOLO, EasyOCR, OpenCV, PySide6, SQLite y OpenPyXL.

## Decisiones técnicas

**Validar cada número con la norma ISO 6346.** El número de un contenedor incluye un dígito de control. Si el OCR confunde un carácter, el cálculo suele no coincidir y la lectura queda por revisar.

**Separar los datos por contenedor, no por foto.** Hay varias fotos de cada contenedor. Si el mismo aparece en entrenamiento y en prueba, el resultado sale inflado. Por eso separé contenedores completos entre los conjuntos: 47 grupos de fotos, tres de los cuales resultaron ser el mismo contenedor.

**Elegir el modelo por el resultado final, no por su métrica.** Un detector reentrenado subió de 0,842 a 0,995 de mAP50 en fotos tomadas en terreno. Pero al probar el sistema completo con tres videos de bodega no permitió leer ningún número, porque recortaba mal la zona. El modelo anterior permitió leer cuatro, así que lo mantuve.

**Dejar lo dudoso como no concluyente.** El clasificador solo decide con una confianza de 0,97 o más. El resto pasa a revisión de una persona.

**Buscar daños por cuadros ampliados.** Al analizar la imagen completa, las abolladuras se perdían. Al dividirla en cuadros, el sistema pasó de marcarlas en el 5 % al 44 % de las fotos de contenedores dañados, con un 9 % de marcas en contenedores buenos. Con los umbrales finales, marca daños en el 37 % de las fotos de contenedores dañados y en el 7 % de las buenas.

## Resultados medidos

| Componente | Resultado | Prueba |
|---|---|---|
| Detector de contenedores en uso | mAP50 de 0,842 | Fotos tomadas en terreno |
| Clasificador de estado | Exactitud de 84,8 % y balanceada de 87,5 % | Fotos tomadas en terreno |
| Detector de daños | mAP50 de 63,9 % | Conjunto público |
| Lectura de números | 4 leídos, 2 con validación ISO completa, en 7 registros | Tres videos de bodega |

La prueba del clasificador es pequeña: la clase "malo" tiene solo tres contenedores distintos. La exactitud está medida sin el umbral de confianza. Con el umbral de 0,97, las 26 fotos buenas se clasificaron bien y cuatro fotos de un contenedor dañado pasaron como buenas.

## Limitaciones

- Falta validarlo en operación real. Hasta ahora se probó con videos, con las cámaras conectadas y con las cámaras apuntando a una pantalla.
- El detector de daños confunde sombras, rejillas de ventilación y pintura roja con daños.
- El estado de cada contenedor de entrenamiento se asignó mirando fotos, no con una inspección física.

## Autor

Daniel Mora Fuentes · [Perfil de GitHub](https://github.com/DanielIgnaMora)
