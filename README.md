ELEGIMOS 

banco_preguntas.csv → Sprint 16 → carpeta descargas.
https://github.com/nauzetramos007-alt/Azul/blob/main/sprint-16/descargas/banco_preguntas.csv

modelo_candidato.joblib → Sprint 15
https://github.com/nauzetramos007-alt/Azul/blob/main/sprint-15/modelo_candidato.joblib



Los tres archivos no se descargan necesariamente del mismo sitio. Para trabajar correctamente con el cuaderno 03_modelos.ipynb (Sprint 15), hay que distinguir cuáles son archivos de entrada y cuál se genera durante la ejecución.
1. Origen correcto de cada archivo
Archivo	De dónde procede
asistente_fp.sqlite	Entrega del Sprint 14
banco_preguntas.csv	Proyecto_S14_Rev_OK\sprint-14\
modelo_candidato.joblib	Entrega del Sprint 15; lo genera el propio cuaderno en la celda 21

Importante: no necesitas descargar modelo_candidato.joblib antes de ejecutar el entrenamiento si vas a generarlo con 03_modelos.ipynb.
2. Rutas que debes buscar en tus entregas
Base de datos SQLite:
Proyecto_S14_Rev_OK\sprint-14\datos\db\asistente_fp.sqlite


También puede existir una copia en descargas.

Banco de preguntas:
Proyecto_S14_Rev_OK\sprint-14\banco_preguntas.csv


Modelo entrenado:
Proyecto_S15_Rev_OK\modelo_candidato.joblib


Hay copias de estos recursos en la entrega S16 que verificamos anteriormente.
3. ¿Qué necesita realmente 03_modelos.ipynb?
- asistente_fp.sqlite: entrada.
- banco_preguntas.csv: entrada.
- modelo_candidato.joblib: salida del entrenamiento (celda 21), comprobada posteriormente en la celda 23.
Conclusión
No descargues los tres indiscriminadamente. Primero localiza los dos archivos de entrada de S14 y ejecuta el cuaderno para generar el modelo.

Mi recomendación: utiliza los archivos originales de las entregas S14 y S15, no versiones de procedencia desconocida de Internet.
