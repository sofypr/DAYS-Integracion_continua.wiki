# El pipeline (.github/workflows/ci.yml)

- on: push / pull_request: define cuándo corre. Se ejecuta en cada push y en cada Pull Request hacia main.
- permissions: contents: read: mínimo privilegio, el pipeline solo puede leer el código.
- runs-on: ubuntu-latest: máquina virtual nueva y limpia en cada ejecución.
- actions/checkout: descarga el código del commit que disparó el pipeline.
- actions/setup-java + cache: maven: instala Java 17 y guarda las dependencias entre ejecuciones para ir más rápido.
- mvn -B verify: compila, ejecuta las pruebas, genera el reporte de JaCoCo y verifica el umbral del 80%. Si algo falla, el paso falla y el pipeline queda en rojo.
- Resumen de cobertura: escribe el porcentaje de cobertura en el resumen de la ejecución.
- actions/upload-artifact con if: always(): publica los reportes incluso si el build falló, para poder revisar la causa.