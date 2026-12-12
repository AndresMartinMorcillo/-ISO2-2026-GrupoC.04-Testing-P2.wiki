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

## 4. Tecnologías utilizadas

- Java
- Apache Maven
- Git y GitHub

## 5. Compilación y ejecución

Desde la carpeta del proyecto que contiene `pom.xml`:

```bash
mvn compile
java -cp target/classes com.iso2.Problema2
```

Con los datos de ejemplo, el resultado es:

```text
Beca de Residencia
```

## 6. Validaciones y excepciones

El programa comprueba que la nota esté entre 0 y 10, que la renta, la distancia y el número de hermanos no sean negativos, y que la discapacidad esté entre 0 y 1.

Si los datos son incorrectos, se lanza una excepción `IllegalArgumentException`.

## 7. Organización del trabajo

**Paso 1 – Implementación del programa:** Helena Simarro y Tomás.

**Paso 2 – Diseño de los casos de prueba:** pendiente de indicar la pareja responsable.

**Paso 3 – Implementación de las pruebas JUnit:** pendiente de indicar la pareja responsable.

## 8. Estado del proyecto

La implementación inicial está terminada y se ha comprobado su compilación y ejecución con Maven.

Quedan pendientes la validación del orden de prioridad entre becas y las fases de diseño e implementación de pruebas de las parejas responsables.
