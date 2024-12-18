## **1. PseudoCodigo**
 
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


## **6. Conjunto de Pruebas Pairwise**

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


## **7. Conjunto de pruebas para cobertura de decisiones - Todos los ejemplos posibles**

El objetivo es cubrir todas las decisiones del método `AsignarCuenta`, evaluando cada una de las condiciones `if` a `true` y `false`.

### **Decisiones identificadas:**

1. **Decisión 1**: `!isMayorEdad && isEstudiante && !isDesplazado`  
   → Se asigna "Cuenta Confort".

2. **Decisión 2**: `edad < 25 && isEstudiante && isDesplazado`  
   → Se asigna "Cuenta Vamos que tú puedes".

3. **Decisión 3**: `isMayorEdad && !(edad > 25) && !isEstudiante && !isDesplazado`  
   → Se asigna "Cuenta Ahorra ahora que puedes".

4. **Decisión 4**: `isMayorEdad && !isEstudiante && isDesplazado`  
   → Se asigna "Cuenta Saltando del Nido".

5. **Decisión 5**: `edad > 25 && !isEstudiante && !isDesplazado`  
   → Se asigna "Cuenta Independízate que va siendo hora".

6. **Decisión 6**: `edad > 25 && !isEstudiante && isDesplazado`  
   → Se asigna "Cuenta Bienvenido a la Vida Adulta".

7. **Default**: Ninguna condición es verdadera.  
   → Muestra "No se ha encontrado Cuenta para usted".

---

### **Conjunto de Pruebas - Evaluación completa de decisiones**

| **Caso** | **Edad** | **isEstudiante** | **isDesplazado** | **Condición Evaluada**                      | **Resultado Esperado**                        |
|----------|----------|------------------|------------------|---------------------------------------------|----------------------------------------------|
| 1        | 17       | true             | false            | `!isMayorEdad && isEstudiante && !isDesplazado` → **true**  | Cuenta Confort                                |
| 2        | 20       | true             | true             | `edad < 25 && isEstudiante && isDesplazado` → **true**      | Cuenta Vamos que tú puedes                    |
| 3        | 18       | false            | false            | `isMayorEdad && !(edad > 25) && !isEstudiante && !isDesplazado` → **true** | Cuenta Ahorra ahora que puedes                |
| 4        | 18       | false            | true             | `isMayorEdad && !isEstudiante && isDesplazado` → **true**   | Cuenta Saltando del Nido                      |
| 5        | 26       | false            | false            | `edad > 25 && !isEstudiante && !isDesplazado` → **true**    | Cuenta Independízate que va siendo hora       |
| 6        | 26       | false            | true             | `edad > 25 && !isEstudiante && isDesplazado` → **true**     | Cuenta Bienvenido a la Vida Adulta            |
| 7        | 70       | true             | false            | Ninguna condición verdadera → Default       | No se ha encontrado Cuenta                    |
| 8        | 17       | false            | false            | `!isMayorEdad && isEstudiante && !isDesplazado` → **false** | No se ha encontrado Cuenta                    |
| 9        | 18       | true             | false            | `edad < 25 && isEstudiante && isDesplazado` → **false**     | Cuenta Confort                                |
| 10       | 26       | true             | true             | `isMayorEdad && !(edad > 25) && !isEstudiante && !isDesplazado` → **false** | No se ha encontrado Cuenta                    |
| 11       | 26       | true             | false            | `isMayorEdad && !isEstudiante && isDesplazado` → **false**  | No se ha encontrado Cuenta                    |
| 12       | 70       | true             | false            | `edad > 25 && !isEstudiante && !isDesplazado` → **false**   | No se ha encontrado Cuenta                    |
| 13       | 70       | true             | true             | `edad > 25 && !isEstudiante && isDesplazado` → **false**    | No se ha encontrado Cuenta                    |

---

### **Explicación**

1. **Cobertura de Decisiones**:
   - Cada condición lógica (cada `if`) se evalúa a `true` y a `false` al menos una vez.
   - Esto asegura que todas las ramas del código sean probadas.

2. **Optimización**:
   - Aunque se podría generar más casos, este conjunto asegura que se cumplen los requisitos de cobertura de decisiones con un total de **13 casos de prueba**.

## **8. Conjunto de pruebas para cobertura MC/DC - Extendido**

| **Caso** | **Edad** | **isEstudiante** | **isDesplazado** | **Condición Evaluada**                      | **Resultado Esperado**             |
|----------|----------|------------------|------------------|---------------------------------------------|-------------------------------------|
| 1        | 17       | true             | false            | `!A && B && !C` → **true**                  | Cuenta Confort                     |
| 2        | 18       | true             | true             | `edad < 25 && B && C` → **true**            | Cuenta Vamos que tú puedes         |
| 3        | 18       | false            | false            | `A && !(edad > 25) && !B && !C` → **true**  | Cuenta Ahorra ahora que puedes     |
| 4        | 18       | false            | true             | `A && !B && C` → **true**                   | Cuenta Saltando del Nido           |
| 5        | 26       | false            | false            | `edad > 25 && !B && !C` → **true**          | Cuenta Independízate que va siendo hora |
| 6        | 26       | false            | true             | `edad > 25 && !B && C` → **true**           | Cuenta Bienvenido a la Vida Adulta |
| 7        | 70       | true             | false            | Default (ninguna condición verdadera)       | No se ha encontrado Cuenta         |
| 8        | 17       | false            | false            | `!A && B && !C` → **false**                 | No se ha encontrado Cuenta         |
| 9        | 20       | true             | false            | `edad < 25 && B && C` → **false**           | Cuenta Confort                     |
| 10       | 26       | true             | false            | `A && !(edad > 25) && !B && !C` → **false** | No se ha encontrado Cuenta         |
| 11       | 26       | false            | false            | `A && !B && C` → **false**                  | No se ha encontrado Cuenta         |
| 12       | 70       | false            | true             | `edad > 25 && !B && C` → **false**          | No se ha encontrado Cuenta         |
| 13       | 70       | false            | false            | `edad > 25 && !B && !C` → **false**         | No se ha encontrado Cuenta         |
| 14       | 20       | false            | true             | `edad < 25 && B && C` → **true**            | No se ha encontrado Cuenta         |

---

### **Explicación de los casos adicionales**

1. **Aislando condiciones específicas**:  
   Se incluyen casos donde las condiciones son evaluadas de forma más granular, afectando únicamente una parte del resultado mientras otras condiciones permanecen constantes. Por ejemplo:
   - Caso 9 verifica que el par `edad < 25` y `!C` afecta correctamente la condición `edad < 25 && B && C`.

2. **Evitar dependencias entre condiciones**:  
   Al introducir combinaciones adicionales, reducimos el riesgo de que dependencias entre las condiciones afecten las pruebas de forma no controlada.

## **9. Comentario sobre el número de pruebas**

En este punto se analiza la cobertura alcanzada tras realizar las pruebas utilizando diferentes técnicas. A continuación, se incluye un resumen actualizado con los casos revisados:

---

### **1. Combinatoria total (28 casos)**

- **Descripción**: Cubre **todas las combinaciones posibles** de las variables de entrada (edad, estudiante, desplazado). 
- **Total de casos**: 28.
- **Ventaja**: Garantiza una cobertura exhaustiva.
- **Desventaja**: Genera un número elevado de pruebas, lo que puede ser innecesario en términos de eficiencia.

---

### **2. Each-Use (7 casos)**

- **Descripción**: Cubre al menos una vez cada valor posible de cada variable.
- **Total de casos**: 7.
- **Ventaja**: Permite una cobertura básica de valores con un número muy reducido de pruebas.
- **Desventaja**: No garantiza la cobertura de interacciones entre variables ni las combinaciones.

---

### **3. Pairwise (28 casos)**

- **Descripción**: Cubre todas las combinaciones **por pares** de las variables relevantes (edad, estudiante, desplazado).
---

### **4. Cobertura de Decisiones (13 casos)**

- **Descripción**: Evalúa cada condición lógica (`if`) del método al menos una vez como `true` y `false`.
- **Total de casos**: 13.
- **Ventaja**: Proporciona una cobertura completa de todas las decisiones del código, asegurando que todas las ramas se evalúan.
---

### **5. Cobertura MC/DC Extendida (14 casos)**

- **Descripción**: Garantiza que **cada condición individual** dentro de una decisión afecta el resultado de la misma. Se han añadido casos adicionales para cubrir combinaciones más específicas y reducir las dependencias entre condiciones.
- **Total de casos**: 14.
- **Ventaja**: Ofrece un equilibrio entre exhaustividad y eficiencia, cubriendo todas las condiciones de forma aislada y considerando sus interacciones.
- **Desventaja**: Incrementa ligeramente el número de pruebas frente a la MC/DC básica, pero sigue siendo mucho más eficiente que la combinatoria total.

---

### **Conclusión sobre la cobertura**

- **Eficiencia vs. Exhaustividad**: Las técnicas **Pairwise** y **MC/DC Extendida** ofrecen un excelente equilibrio. Con **14 casos en MC/DC**, se obtiene una cobertura robusta y detallada, sin necesidad de realizar las 28 pruebas de la combinatoria total.
- **Each-Use**: Útil para cubrir valores individuales de forma básica, pero insuficiente para analizar interacciones.
- **Decisiones (13 casos)**: Asegura una cobertura lógica completa, pero no garantiza que todas las condiciones sean evaluadas individualmente como en MC/DC.
- **Cobertura alcanzada**: Con **MC/DC Extendida**, se logra una cobertura rigurosa sin caer en el costo de pruebas innecesarias, siendo la técnica recomendada para este caso.

