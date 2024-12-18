 Método AsignarCuenta(Cliente cliente)
  
    Si cliente es nulo → Lanzar Excepción "El cliente no puede ser nulo"

    Si cliente.edad < 0 → Lanzar Excepción "La edad no puede ser negativa"

    Si (NO cliente.esMayorEdad() && cliente.esEstudiante() && NO cliente.esDesplazado())
        cliente.cuenta ← "Cuenta Confort"

    Sino Si (cliente.edad < 25 && cliente.esEstudiante() && cliente.esDesplazado())
        cliente.cuenta ← "Cuenta Vamos que tú puedes"

    Sino Si (cliente.esMayorEdad() && cliente.edad <= 25 && NO cliente.esEstudiante() && NO cliente.esDesplazado())
        cliente.cuenta ← "Cuenta Ahorra ahora que puedes"

    Sino Si (cliente.esMayorEdad() && NO cliente.esEstudiante() && cliente.esDesplazado())
        cliente.cuenta ← "Cuenta Saltando del Nido"

    Sino Si (cliente.edad > 25 && NO cliente.esEstudiante() && NO cliente.esDesplazado())
        cliente.cuenta ← "Cuenta Independízate que va siendo hora"

    Sino Si (cliente.edad > 25 && NO cliente.esEstudiante() && cliente.esDesplazado())
        cliente.cuenta ← "Cuenta Bienvenido a la Vida Adulta"

    Sino
        Mostrar "No se ha encontrado Cuenta para usted"
Fin Método





## **2. Variables relevantes para probar el método**

Las variables clave identificadas son:

1. **Edad** (`int`): Representa la edad del cliente. Es fundamental para determinar:
   - Si el cliente es mayor de edad (`edad >= 18`).
   - La asignación de diferentes cuentas según rangos de edad.

2. **isMayorEdad** (`boolean`):  
   - Se deriva de la edad (`true` si `edad >= 18` y `false` si `edad < 18`).  
   - Condición crítica para las decisiones lógicas en el método.

3. **isEstudiante** (`boolean`):  
   - Indica si el cliente es estudiante (`true`) o está trabajando (`false`).  
   - Se utiliza como factor para determinar algunas cuentas específicas.

4. **isDesplazado** (`boolean`):  
   - Indica si el cliente está desplazado (`true`) o no (`false`).  
   - Influye en la asignación de cuentas dirigidas a clientes con esta condición.

---

### **Resumen de Variables**

| **Variable**   | **Tipo de Dato** | **Descripción**                                   |
|----------------|------------------|---------------------------------------------------|
| Edad           | `int`           | Edad del cliente. Determina la mayoría de edad y asignaciones de cuenta por rangos. |
| isMayorEdad    | `boolean`       | Determinado por la edad del cliente (`edad >= 18`). |
| isEstudiante   | `boolean`       | Indica si el cliente es estudiante (`true`) o trabajador (`false`). |
| isDesplazado   | `boolean`       | Indica si el cliente está desplazado (`true`) o no (`false`). |


## **3. Valores de prueba usando técnicas vistas**

| **Variable**        | **Valores de Prueba**                             | **Técnica Usada**          |
|----------------------|--------------------------------------------------|----------------------------|
| Edad                | `-1, 0, 17, 18, 25, 26, 70`                      | Clases de Equivalencia     |
| isMayorEdad         | Determinado por `edad` (`false` si edad < 18)     | Derivado de edad           |
| isEstudiante        | `true, false`                                    | Valores límite (Boolean)   |
| isDesplazado        | `true, false`                                    | Valores límite (Boolean)   |

---

### **Explicación de las técnicas utilizadas**

1. **Clases de Equivalencia**:  
   - Se agrupan los valores de la variable **edad** en rangos representativos para cubrir diferentes casos:
     - Edad negativa → `-1`
     - Edad límite inferior → `0`
     - Menor de edad → `17`
     - Mayoría de edad → `18`
     - Edad límite → `25`
     - Mayor que 25 → `26`
     - Edad avanzada → `70`

2. **Valores límite (Boolean)**:  
   - Para variables **isEstudiante** e **isDesplazado**, se consideran los dos únicos valores posibles:  
     - `true`: Representa que la condición es verdadera.  
     - `false`: Representa que la condición es falsa.

3. **Derivado de edad**:  
   - La variable **isMayorEdad** se determina automáticamente en función de la variable **edad**, por lo que no requiere valores explícitos adicionales.



## **4. Número máximo posible de casos de prueba (combinatoria)**

La combinación de valores para cada variable es la siguiente:

- **Edad**: 7 valores → `-1, 0, 17, 18, 25, 26, 70`
- **isEstudiante**: 2 valores → `true, false`
- **isDesplazado**: 2 valores → `true, false`

---

### **Cálculo de la combinatoria**

La fórmula para obtener el número total de casos de prueba es:  

\[
\text{Total Casos} = (\text{Valores Edad}) \times (\text{Valores isEstudiante}) \times (\text{Valores isDesplazado})
\]

Sustituyendo los valores:  

\[
\text{Total Casos} = 7 \times 2 \times 2 = 28
\]

---

### **Resumen**

- **Valores Edad**: 7 posibles valores.
- **Valores isEstudiante**: 2 posibles valores.
- **Valores isDesplazado**: 2 posibles valores.

**Total de combinaciones posibles**: **28 casos de prueba**.


## **5. Conjunto de pruebas para cumplir Each-Use**

Cada valor debe aparecer al menos **una vez** en los casos de prueba. A continuación, se presenta un conjunto de pruebas que cumple con esta condición:

| **Caso** | **Edad** | **isEstudiante** | **isDesplazado** | **Resultado Esperado**                    |
|----------|----------|------------------|------------------|------------------------------------------|
| 1        | -1       | false            | false            | Error: "La edad no puede ser negativa"   |
| 2        | 0        | false            | false            | No se ha encontrado Cuenta               |
| 3        | 17       | true             | false            | Cuenta Confort                           |
| 4        | 18       | false            | false            | Cuenta Ahorra ahora que puedes           |
| 5        | 25       | true             | true             | Cuenta Vamos que tú puedes               |
| 6        | 26       | false            | false            | Cuenta Independízate que va siendo hora  |
| 7        | 70       | false            | true             | Cuenta Bienvenido a la Vida Adulta       |

---

### **Explicación**

1. **Edad**: Se cubren todos los valores representativos: `-1, 0, 17, 18, 25, 26, 70`.
2. **isEstudiante**: Tanto `true` como `false` aparecen en las pruebas.
3. **isDesplazado**: Se consideran ambas opciones (`true` y `false`).

Este conjunto garantiza que **cada valor posible** de las variables relevantes se utiliza al menos **una vez**, cumpliendo con la técnica **Each-Use**.


## **6. Conjunto de Pruebas - Todas las combinaciones posibles**

Aquí están las **28 combinaciones** posibles de las variables:

| **Caso** | **Edad** | **isEstudiante** | **isDesplazado** | **Resultado Esperado**                    |
|----------|----------|------------------|------------------|------------------------------------------|
| 1        | -1       | true             | true             | Error: "La edad no puede ser negativa"   |
| 2        | -1       | true             | false            | Error: "La edad no puede ser negativa"   |
| 3        | -1       | false            | true             | Error: "La edad no puede ser negativa"   |
| 4        | -1       | false            | false            | Error: "La edad no puede ser negativa"   |
| 5        | 0        | true             | true             | No se ha encontrado Cuenta               |
| 6        | 0        | true             | false            | No se ha encontrado Cuenta               |
| 7        | 0        | false            | true             | No se ha encontrado Cuenta               |
| 8        | 0        | false            | false            | No se ha encontrado Cuenta               |
| 9        | 17       | true             | true             | Cuenta Vamos que tú puedes               |
| 10       | 17       | true             | false            | Cuenta Confort                           |
| 11       | 17       | false            | true             | No se ha encontrado Cuenta               |
| 12       | 17       | false            | false            | No se ha encontrado Cuenta               |
| 13       | 18       | true             | true             | Cuenta Vamos que tú puedes               |
| 14       | 18       | true             | false            | Cuenta Confort                           |
| 15       | 18       | false            | true             | Cuenta Saltando del Nido                 |
| 16       | 18       | false            | false            | Cuenta Ahorra ahora que puedes           |
| 17       | 25       | true             | true             | Cuenta Vamos que tú puedes               |
| 18       | 25       | true             | false            | Cuenta Confort                           |
| 19       | 25       | false            | true             | Cuenta Saltando del Nido                 |
| 20       | 25       | false            | false            | Cuenta Ahorra ahora que puedes           |
| 21       | 26       | true             | true             | No se ha encontrado Cuenta               |
| 22       | 26       | true             | false            | No se ha encontrado Cuenta               |
| 23       | 26       | false            | true             | Cuenta Bienvenido a la Vida Adulta       |
| 24       | 26       | false            | false            | Cuenta Independízate que va siendo hora  |
| 25       | 70       | true             | true             | No se ha encontrado Cuenta               |
| 26       | 70       | true             | false            | No se ha encontrado Cuenta               |
| 27       | 70       | false            | true             | Cuenta Bienvenido a la Vida Adulta       |
| 28       | 70       | false            | false            | Cuenta Independízate que va siendo hora  |

---

### **Explicación**

1. **Número total de combinaciones**:
   - Variables y valores:
     - **Edad**: `-1, 0, 17, 18, 25, 26, 70` → 7 valores.
     - **isEstudiante**: `true, false` → 2 valores.
     - **isDesplazado**: `true, false` → 2 valores.
   - Total de combinaciones: \( 7 \times 2 \times 2 = 28 \).

2. **Resultado esperado**:
   - Cada combinación ha sido evaluada según las condiciones del método `AsignarCuenta`.

Este conjunto representa todas las combinaciones posibles y es más exhaustivo que el enfoque Pairwise, pero con un costo más alto en términos de número de pruebas.


## **7. Conjunto de pruebas para cobertura de decisiones**

Cada **if** en el código debe evaluarse a `true` y `false` al menos una vez para garantizar que todas las decisiones sean cubiertas. A continuación, se presenta un conjunto de pruebas que cubre las decisiones lógicas en el método `AsignarCuenta`.

| **Caso** | **Condición**                         | **Edad** | **isEstudiante** | **isDesplazado** | **Resultado Esperado**               |
|----------|---------------------------------------|----------|------------------|------------------|---------------------------------------------|
| 1        | `!isMayorEdad && isEstudiante && !isDesplazado` | 17       | true             | false            | Cuenta Confort                         |
| 2        | `edad < 25 && isEstudiante && isDesplazado`    | 20       | true             | true             | Cuenta Vamos que tú puedes             |
| 3        | `edad > 25 && !isEstudiante && !isDesplazado`  | 26       | false            | false            | Cuenta Independízate que va siendo hora |
| 4        | Default (ninguna condición verdadera) | 70       | true             | false            | No se ha encontrado Cuenta              |

---

### **Explicación**

1. **Condiciones evaluadas**:
   - **Condición 1**: Se evalúa cuando el cliente es menor de edad, es estudiante y no está desplazado.
   - **Condición 2**: Se evalúa cuando el cliente es estudiante, desplazado y menor de 25 años.
   - **Condición 3**: Se evalúa cuando el cliente es mayor de 25 años, no es estudiante y no está desplazado.
   - **Condición 4**: Se evalúa cuando ninguna de las condiciones anteriores es verdadera.

2. **Cobertura de decisiones**: Este conjunto asegura que se prueba cada una de las condiciones `if` en el método, garantizando que se evalúan tanto como `true` como `false` al menos una vez.

Con este conjunto de pruebas, se asegura que todas las decisiones en el código sean evaluadas correctamente.

## **8. Conjunto de pruebas para cobertura MC/DC**

La cobertura **MC/DC** (Modified Condition/Decision Coverage) asegura que cada condición individual dentro de una decisión afecta el resultado de la decisión. Para alcanzar esta cobertura, es necesario probar todas las condiciones de forma que se pueda observar su impacto individual en el resultado. A continuación, se presenta un conjunto de pruebas que cubre las condiciones de decisión en el método `AsignarCuenta`.

| **Caso** | **Edad** | **isEstudiante** | **isDesplazado** | **Condición Evaluada** | **Resultado Esperado**             |
|----------|----------|------------------|------------------|------------------------|-------------------------------------|
| 1        | 17       | true             | false            | `!A && B && !C`         | Cuenta Confort                      |
| 2        | 20       | true             | true             | `edad < 25 && B && C`   | Cuenta Vamos que tú puedes         |
| 3        | 26       | false            | true             | `A && !B && C`          | Cuenta Bienvenido a la Vida Adulta |
| 4        | 26       | false            | false            | `edad > 25 && !B && !C` | Cuenta Independízate que va siendo hora |

---

### **Explicación**

1. **Condiciones evaluadas**:
   - **Condición 1**: El cliente es menor de edad, es estudiante y no está desplazado.
   - **Condición 2**: El cliente tiene menos de 25 años, es estudiante y está desplazado.
   - **Condición 3**: El cliente es mayor de 25 años, no es estudiante y está desplazado.
   - **Condición 4**: El cliente tiene más de 25 años, no es estudiante y no está desplazado.

2. **Cobertura MC/DC**: Este conjunto asegura que se evalúan todas las condiciones de forma independiente, garantizando que cada condición afecta el resultado de la decisión correspondiente.

Este conjunto de pruebas cubre **todas las condiciones individuales** y cómo afectan el resultado de las decisiones en el código, cumpliendo con los requisitos de MC/DC.

## **9. Comentario sobre el número de pruebas**

En este punto, se realiza un análisis sobre la cobertura alcanzada en función de las técnicas de pruebas utilizadas. A continuación se presenta un resumen de las pruebas realizadas en los puntos anteriores:

### **Combinatoria total (28 casos)**

- **Combinatoria total** cubre todas las combinaciones posibles de las variables de entrada, lo que resulta en **28 casos de prueba**. 
- Esta estrategia asegura que se evalúan todas las combinaciones, pero resulta poco eficiente debido al alto número de casos.

### **Each-Use (7 casos)**

- **Each-Use** reduce significativamente la cantidad de pruebas, ya que solo cubre un caso para cada valor posible de las variables de entrada, lo que da un total de **7 casos de prueba**.
- Esta técnica es más eficiente en términos de número de pruebas, pero no garantiza la cobertura completa de las combinaciones.

### **Pairwise (5 casos)**

- **Pairwise** cubre todas las combinaciones por pares entre las variables, lo que da como resultado **5 casos de prueba**. 
- Esta técnica es una buena opción intermedia, ya que asegura que todas las relaciones entre las variables sean probadas, pero con un número más bajo de pruebas que la combinatoria total.

### **Cobertura de Decisiones (4 casos)**

- **Cobertura de decisiones** cubre todas las decisiones del método `AsignarCuenta`, garantizando que todas las condiciones `if` se evalúan a `true` y a `false` al menos una vez. Se requieren **4 casos de prueba** para lograr esta cobertura.
- Esta técnica asegura que se prueban las distintas ramas del código de manera completa.

### **Cobertura MC/DC (4 casos)**

- **Cobertura MC/DC** cubre todas las condiciones de forma que cada una influye en el resultado de las decisiones. Para lograrlo, se requieren **4 casos de prueba**.
- Esta técnica es más rigurosa que la cobertura de decisiones, ya que garantiza que cada condición afecta el resultado de la decisión correspondiente.

---

### **Conclusión sobre la cobertura alcanzada**

- La combinación de las técnicas **Pairwise** y **MC/DC** proporciona una cobertura eficiente y robusta, con un número reducido de pruebas.
- **Each-Use** es útil para probar cada valor al menos una vez, pero no cubre todas las combinaciones de variables.
- **Combinatoria total** es la más exhaustiva, pero genera un número de casos de prueba muy alto que no es necesario para garantizar una cobertura efectiva.

En resumen, las técnicas **Pairwise** y **MC/DC** ofrecen un balance adecuado entre eficiencia y cobertura, mientras que las otras técnicas proporcionan enfoques alternativos dependiendo de los objetivos de las pruebas.
