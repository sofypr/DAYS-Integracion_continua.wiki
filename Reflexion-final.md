1. Diferencia entre los tres rojos: en el rojo por compilación el código no compila (cannot find symbol), las pruebas ni se ejecutan y no se genera reporte. En el rojo por pruebas fallidas compila, pero una aserción falla. En el rojo por cobertura compila y todas las pruebas pasan, pero JaCoCo falla porque la cobertura (0.71) queda bajo el mínimo (0.80).

2. Qué garantiza el 80%: que al menos el 80% de las líneas se ejecutaron durante las pruebas. No garantiza que esas líneas estén bien verificadas: una prueba sin assert también suma cobertura, y la cobertura de líneas no mide ramas ni casos borde.

3. Por qué el umbral está en el pom.xml: así el resultado es el mismo en mi computador y en el servidor de CI, hay una sola fuente de verdad y no se puede saltar editando el YAML.

4. Qué le falta para la entrega 3: construir la imagen Docker, agregar escaneos de seguridad (DevSecOps), el despliegue continuo, pruebas de integración, el badge de estado en el README y la revisión aprobada por otro integrante antes de integrar a main.