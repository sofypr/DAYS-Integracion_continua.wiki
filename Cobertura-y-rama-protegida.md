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

<img width="1147" height="330" alt="image" src="https://github.com/user-attachments/assets/7a8b1598-6e3e-425d-9f3e-4c1ab2b2a024" />

Las 16 pruebas pasaron (Failures: 0, Errors: 0), pero el build falló con el mensaje "lines covered ratio is 0.71, but expected minimum is 0.80". Esto pasó porque se agregó el método concepto() sin pruebas. El umbral está definido en el pom.xml (jacoco.cobertura.minima = 0.80), por eso JaCoCo hace fallar el paso de verificación aunque ninguna prueba falle.

## Rama protegida (ruleset proteger-main)

<img width="1919" height="687" alt="image" src="https://github.com/user-attachments/assets/3d69e402-80bb-4edc-8cdc-303b7484d05d" />


Configuré un ruleset sobre la rama main con estado Active. Exige dos cosas: que todo cambio entre por Pull Request y que pase el check obligatorio "Build, pruebas y cobertura". Las aprobaciones requeridas están en 0 porque trabajo sola en el repositorio.

## Pull Request bloqueado (PR #1)

<img width="1099" height="691" alt="image" src="https://github.com/user-attachments/assets/2f299ec2-4e39-4ff0-bb93-c69491f9d5a3" />

Creé la rama rama-prueba-rota con una prueba dañada a propósito (cambié el valor esperado de 5.0 a 4.0 en CalculadoraNotasTest). Al abrir el PR hacia main, el pipeline falló y GitHub bloqueó el botón "Merge pull request", con los dos checks marcados como Required. Así se comprueba que ningún cambio que rompa el build puede llegar a main.