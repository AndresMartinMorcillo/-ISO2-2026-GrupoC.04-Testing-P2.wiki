# Problema 2 – Sistema de asignación de becas

## 1. Descripción del proyecto

Este proyecto forma parte de la segunda entrega de Ingeniería del Software II, del grupo C.04.

El programa determina qué tipo de beca corresponde a un estudiante universitario según cinco datos: nota media, renta familiar, distancia al campus, grado de discapacidad y número de hermanos.

## 2. Tipos de becas

El sistema contempla cuatro tipos de becas:

- **Beca de Excelencia:** nota igual o superior a 8,5 y renta inferior a 30.000 €.
- **Beca de Residencia:** nota igual o superior a 6,5 e inferior a 8,5, renta inferior a 20.000 € y distancia superior a 50 km.
- **Beca de Familia Numerosa:** nota igual o superior a 5, renta inferior a 15.000 € y tres o más hermanos.
- **Beca de Inclusión:** discapacidad igual o superior al 33 % y nota igual o superior a 5.

Cuando un estudiante cumple varias condiciones, se aplica provisionalmente el siguiente orden de prioridad: Excelencia, Inclusión, Residencia y Familia Numerosa. Esta decisión debe confirmarse y justificarse por el equipo.

## 3. Estructura del código

El proyecto está organizado en tres clases:

- `Estudiante.java`: almacena y valida los datos del estudiante.
- `CalculadoraBecas.java`: aplica las reglas para determinar la beca.
- `Problema2.java`: permite ejecutar el programa y conserva el método original por compatibilidad.

Esta separación facilita el mantenimiento y el diseño de pruebas.

Las pruebas están en `src/test/java/com/iso2/Problema2Test.java`.

## 4. Tecnologías utilizadas

- Java
- Apache Maven
- JUnit
- Surefire y JaCoCo (informes de pruebas y cobertura)
- Git y GitHub

## 5. Compilación y ejecución

Desde la carpeta del proyecto que contiene `pom.xml`:

    mvn compile
    java -cp target/classes com.iso2.Problema2

Con los datos de ejemplo, el resultado es:

    Beca de Residencia

## 6. Ejecución de las pruebas

    mvn clean verify

Ejecuta los tests con Surefire y genera el informe de cobertura con JaCoCo en `target/site/jacoco/index.html`. El build falla si la cobertura de líneas es inferior al 80 %. Los resultados están en la página [Informe de testing](Informe-de-testing).

## 7. Validaciones y excepciones

El programa comprueba que la nota esté entre 0 y 10, que la renta, la distancia y el número de hermanos no sean negativos, y que la discapacidad esté entre 0 y 1.

Si los datos son incorrectos, se lanza una excepción `IllegalArgumentException`.

## 8. Organización del trabajo

| Paso | Tarea | Pareja | Integrantes | Rama |
|---|---|---|---|---|
| Paso 1 | Implementación del programa | Pareja 2 | Helena Simarro Rodríguez, Tomás Alberto Castro | `develop` |
| Paso 2 | Diseño de los casos de prueba (ejercicio teórico) | Pareja 3 | Óscar Javier Castillo García, Gonzalo Galdeano García, Sergio Moreno-Cid Yugo | `docs` |
| Paso 3 | Implementación de las pruebas JUnit | Pareja 1 | Carlos Albacete Díaz-Gil, Andrés Martín Morcillo | `hotfix` |

## 9. Documentación

- Enunciado: [Enunciado-T2-2026-27.pdf](https://github.com/AndresMartinMorcillo/-ISO2-2026-GrupoC.04-Testing-P2/blob/main/docs/Enunciado-T2-2026-27.pdf)
- Memoria del ejercicio teórico: [ISO2-2026-GrupoC.04-Testing-P2.pdf](https://github.com/AndresMartinMorcillo/-ISO2-2026-GrupoC.04-Testing-P2/blob/main/docs/ISO2-2026-GrupoC.04-Testing-P2.pdf)
- [Informe de testing](Informe-de-testing)

## 10. Estado del proyecto

- Paso 1: implementación terminada; compila y se ejecuta con Maven.
- Paso 2: casos de prueba diseñados y documentados en la memoria.
- Paso 3: 223 casos de prueba implementados en JUnit; todos pasan y la cobertura de líneas es del 98 %.

Queda pendiente confirmar y justificar el orden de prioridad entre becas.

Queda pendiente confirmar y justificar el orden de prioridad entre becas.
