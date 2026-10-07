## Reporte de cobertura JaCoCo (run #5, verde)
<img width="1181" height="190" alt="image" src="https://github.com/user-attachments/assets/61941379-435e-43ab-ac28-d5151c625b83" />
Reporte HTML generado por JaCoCo y descargado del artefacto "reportes" del run #5 (target/site/jacoco/index.html).

- Cobertura de instrucciones: 98% (3 de 174 sin cubrir).
- Cobertura de ramas: 93% (1 de 16 sin cubrir).
- Líneas: 34 de 35 cubiertas, muy por encima del umbral del 80% definido en el pom.xml.
- 7 métodos, ninguno sin cubrir.

Comparación con el run #4 (rojo): la cobertura de líneas era 0.71 porque concepto() no tenía pruebas. Al agregar ConceptoTest, que verifica cada rama con assertEquals y assertThrows, el pipeline volvió a verde.

La única línea sin cubrir es una guarda defensiva en notaNecesariaTercerCorte que nunca se alcanza con entradas válidas, por eso la cobertura no llega al 100%.
## Rojo por cobertura (run #4)
