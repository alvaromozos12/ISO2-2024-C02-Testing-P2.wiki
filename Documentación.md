# Enunciado
El objetivo es determinar qué tipo de cuenta bancaria se le puede ofrecer a un cliente joven potencial. Las reglas de negocio están basadas en atributos como edad, estado de estudios, situación laboral y lugar de residencia.

--- 

# 1. Pseudocódigo del Método Principal.

![Captura](https://github.com/user-attachments/assets/af2f9de3-370f-42c2-b52a-4af17b054bdc)
![Captura](https://github.com/user-attachments/assets/8c3c21bc-42fc-4654-81cc-638d4edddee4)

# 2. Variables Identificadas

- **Edad del Cliente (entero)**
   - Este atributo ayuda a clasificar al cliente en diferentes rangos de edad:
     - Menor de 18 años
     - Menor de 25 años
     - Mayor de 25 años
   - La edad es un factor determinante para ofrecer el tipo de cuenta adecuado.

- **Está Estudiando (booleano)**
   - Si el cliente está estudiando (valor `true`), puede acceder a productos diseñados para estudiantes, como:
     - "Cuenta Confort"
     - "Cuenta Vamos que tú puedes"
   - Si no está estudiando (valor `false`), no podrá acceder a estos productos específicos.

-  **Vive con sus Padres (booleano)**
   - Si el cliente vive con sus padres (valor `true`), es posible que se le ofrezcan productos como:
     - "Cuenta Ahorra ahora que puedes"
   - Si no vive con sus padres (valor `false`), se le pueden ofrecer productos más orientados a la independencia, como:
     - "Cuenta Saltando del Nido"

-  **Está Trabajando (booleano)**
   - Si el cliente está trabajando (valor `true`), puede acceder a una variedad más amplia de productos adaptados a su estabilidad económica, como:
     - "Cuenta Ahorra ahora que puedes"
     - "Cuenta Bienvenido a la Vida Adulta"
   - Si no está trabajando (valor `false`), se le ofrecerán productos que se ajusten más a su situación económica.

# 3. Valores de Pruebas Identificados.

![Captura](https://github.com/user-attachments/assets/c5bc539e-5de5-4fda-9ec6-abf9fdad64f5)


# 4. Cálculo del Número Máximo de Casos de Prueba.

Se calcularon las combinaciones posibles usando diferentes estrategias:

- **Each-use:**

   - En la estrategia **Each-use**, se cubre cada valor de una variable con todos los valores de las otras variables, pero sin repetir combinaciones.
   - El número máximo de casos de prueba en este enfoque es el valor máximo de los valores de las variables consideradas.
   - **Resultado:** 11 casos de prueba.

- **Pairwise:**

   - En la estrategia **Pairwise**, se buscan todas las combinaciones posibles de pares de valores entre las variables.
   - El número máximo de casos de prueba se obtiene multiplicando los dos valores máximos de los números de valores de las variables.
   - **Resultado:** 11 * 3 = 33 casos de prueba.


- **N-wise:**

   - En la estrategia **N-wise**, se consideran todas las combinaciones posibles de valores entre las variables, multiplicando los números totales de 
    valores de cada variable.
   - Este enfoque genera el mayor número de casos de prueba debido a la multiplicación de todos los valores posibles.
   - **Resultado:** 11 * 3 * 3 * 3 = 297 casos de prueba.

# 5. Conjunto de Casos de Prueba para Each-Use.

![Captura](https://github.com/user-attachments/assets/59ab9d9f-48a0-4cbd-9455-c458123b080f)

# 6. Conjunto de Casos de Prueba para Pairwise.

![Captura](https://github.com/user-attachments/assets/5ca180e9-8dba-4677-8067-391cc4137595)

# 7. Conjunto de Casos de Prueba para Cobertura de Decisiones


![Captura](https://github.com/user-attachments/assets/d10b11c7-2e15-4cac-8972-f42590035349)
![Captura](https://github.com/user-attachments/assets/7b22ebaa-e4aa-4479-9c19-007ddf86ffb7)
![Captura](https://github.com/user-attachments/assets/4749ed62-b5d9-4bcf-b0df-811e80742824)



# 8. Conjunto de Casos de Prueba para Cobertura MC/DC

![Captura](https://github.com/user-attachments/assets/54a18ebe-361e-43fd-aa08-384abb2aae16)

# 9. Análisis de Cobertura Alcanzada.

- Combinatoria total **(N-wise)**: 297 casos


Este método genera todas las combinaciones posibles de los valores de las 
variables. Esta cobertura es completa ya que asegura que todas las 
combinaciones son probadas y detecta cualquier error relacionado con 
interacciones entre variables. Sin embargo, el número de casos puede ser muy
alto, lo que incrementa el tiempo y costo de las pruebas.

- **Each-use:** 11 casos



Este enfoque selecciona un conjunto reducido de pruebas en el que cada valor 
de cada variable se utiliza al menos una vez. Esto garantiza que todas las clases 
de equivalencia y límites se prueben. La cobertura es parcial, ya que no 
considera combinaciones entre valores de diferentes variables, pero es 
suficiente para validar individualmente cada valor y reducir la cantidad de 
pruebas.

- **Pairwise:** 33 casos

Este método combina pares de valores de las variables, asegurando que cada 
par de valores sea probado al menos una vez. Se enfoca en detectar errores en 
interacciones entre dos variables. La cobertura es moderada, ya que asegura que 
los errores que dependen de interacciones entre pares de variables sean 
detectados, pero no cubre interacciones complejas entre tres o más variables.
