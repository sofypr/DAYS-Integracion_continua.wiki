## Run #1: "Primer push (integrantes.txt). El pipeline compila, ejecuta las 11 pruebas existentes y verifica la cobertura: todo en verde. Queda publicado el artefacto reportes."
<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/8fda8f49-cdc6-4004-ac03-d9311b51e94a" />

##Run #2: "Rojo por compilación (fase Red del TDD). Subí solo NotaNecesariaTest, que llama a notaNecesariaTercerCorte, un método que aún no existe. Maven falla con 'cannot find symbol', las pruebas no se ejecutan y no se genera reporte de cobertura."
<img width="1919" height="970" alt="image" src="https://github.com/user-attachments/assets/f0fa0c4f-6338-4d2f-a80a-ff4026d05e4c" />
<img width="1919" height="992" alt="image" src="https://github.com/user-attachments/assets/f9ed6167-66f6-475a-98d2-65e07852cdd7" />

##Run #3: "Verde (fase Green). Implementé notaNecesariaTercerCorte en CalculadoraNotas y las pruebas nuevas pasan junto con las anteriores."
<img width="1919" height="934" alt="image" src="https://github.com/user-attachments/assets/1dcdc54c-95f6-46d9-8a6b-da0837bad83c" />
<img width="1908" height="839" alt="image" src="https://github.com/user-attachments/assets/1d2328bb-7c8c-4e16-8e92-c607431b967f" />

##Run #4: "Rojo por cobertura. Agregué concepto() sin pruebas. Las 16 pruebas pasan, pero JaCoCo reporta lines covered ratio 0.71 frente al mínimo de 0.80 y el build falla."
<img width="1916" height="878" alt="image" src="https://github.com/user-attachments/assets/aa8a5dab-9ffc-4e1e-85e8-797937a82a98" />
<img width="1545" height="829" alt="image" src="https://github.com/user-attachments/assets/de7e1244-8d46-41ea-a69e-c88c0413970f" />

##Run #5: "Verde otra vez. Agregué ConceptoTest, que verifica cada concepto y el rechazo de notas fuera de rango con assertEquals y assertThrows. La cobertura subió al 98%."
<img width="1918" height="924" alt="image" src="https://github.com/user-attachments/assets/488dbae1-50c7-4bc6-84e0-4ead752a331b" />
