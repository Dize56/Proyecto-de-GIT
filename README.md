# Pipeline de Análisis - Heart Disease Dataset
Análisis exploratorio del dataset cardiovascular de la UCI. El pipeline carga, limpia y analiza 303 registros clínicos para explorar patrones asociados a enfermedades cardíacas.

## Autor
Econ. Dilan Zapata
Curso 1

## Instalación
pip install ucimlrepo pandas matplotlib seaborn

## Ejecución
Abrir y ejecutar el notebook main.ipynb en orden. Los datos se descargan automáticamente en la primera celda.

## Estructura del proyecto
    data/           Datos generados por el notebook (ignorados por Git)
    outputs/        Figuras y resúmenes generados (ignorados por Git)
    main.ipynb      Notebook principal del pipeline
    README.md       Descripción del proyecto
    .gitignore      Archivos excluidos del control de versiones

## Historial de la Fase 1

    5a879f1 (HEAD -> main) feat: analisis exploratorio con tres visualizaciones
    21d859b feat: limpieza de valores invalidos y duplicados
    15319b4 feat: inspección inicial del dataset
    19ab5d5 feat: cargar dataset cardiovascular desde UCI
    a8f2fbc chore: agregar notebook principal del pipeline
    b46b6ea chore: inicializar estructura del proyecto

## Resultado clave
El 45.9% de los pacientes del dataset presenta enfermedad cardíaca.

## Decisiones del historial
En la Fase 2 se usó git reset HEAD~1 para deshacer un commit cuyo mensaje no era descriptivo ("cambios"). Los archivos modificados se conservaron y se volvieron a commitear con un mensaje que explica claramente qué cambió y por qué.

Esta práctica es útil antes de hacer push al remoto, cuando aún es posible reescribir el historial local sin afectar a otros colaboradores.

-Rama visualizaciones: boxplot de colesterol agregado.
-Rama estadisticas: resumen por grupo de edad agregado.