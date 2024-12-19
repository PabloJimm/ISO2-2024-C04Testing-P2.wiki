# **Informe de la Selección y Estrategia de Casos de Prueba**

## **1. Selección de Casos de Prueba y Definición de Valores**
La selección de casos de prueba se basó en la cobertura exhaustiva de las reglas de negocio definidas en la clase `Principal` para la asignación de cuentas. Se analizaron los criterios y condiciones que determinan la cuenta asignada a un cliente según su edad, condición de estudiante y desplazamiento. Además, se incluyeron pruebas para escenarios excepcionales, como valores inválidos y datos nulos.

Los valores de prueba se definieron cubriendo las combinaciones relevantes de:
- **Edad (`edad`)**: Incluyendo menores de edad, límites de las reglas, y valores extremos.
- **Condición de estudiante (`estudiante`)**: Clientes estudiantes y no estudiantes.
- **Condición de desplazamiento (`desplazado`)**: Clientes desplazados y no desplazados.

## **2. Estrategia Seguida**
La estrategia consistió en:
1. Diseñar un caso de prueba para cada combinación significativa de condiciones de entrada para garantizar la cobertura de las reglas de negocio.
2. Implementar pruebas unitarias usando JUnit para verificar cada caso.
3. Incluir pruebas de validación para entradas no válidas (`edad` negativa) y entradas nulas.
4. Ejecutar las pruebas y corregir cualquier fallo observado en el código hasta que todos los casos pasaran.

## **3. Casos de Prueba Fallidos y Soluciones**
### **Caso:** `testAsignarCuentaBienvenidoALaVidaAdulta`
- **Motivo del fallo:** Las condiciones en el método `AsignarCuenta` priorizaban incorrectamente la asignación de "Cuenta Saltando del Nido" en clientes mayores de 25 años y desplazados.
- **Solución:** Se ajustaron las condiciones del método `AsignarCuenta` para garantizar que los clientes mayores de 25 años y desplazados reciban "Cuenta Bienvenido a la Vida Adulta".

### **Caso:** `testClienteNulo`
- **Motivo del fallo:** La excepción esperada no se lanzaba debido a una estructura de control incorrecta en el manejo de la condición de cliente nulo.
- **Solución:** Se ajustó el manejo de excepciones en el método `AsignarCuenta`, asegurando que `IllegalArgumentException` se lance cuando el cliente sea nulo.

## **4. Resultados Finales**
Al finalizar las correcciones, todos los casos de prueba pasaron correctamente, garantizando que el código satisface los requisitos y reglas especificadas. A continuación, se incluye una lista de casos validados:
- `testAsignarCuentaConfort`
- `testAsignarCuentaVamosQueTuPuedes`
- `testAsignarCuentaAhorraAhoraQuePuedes`
- `testAsignarCuentaSaltandoDelNido`
- `testAsignarCuentaIndependizate`
- `testAsignarCuentaBienvenidoALaVidaAdulta`
- `testSinCuentaAsignada`
- `testClienteNulo`
- `testEdadNegativa`