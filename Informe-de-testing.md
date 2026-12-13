# Informe de testing

Generado con `mvn clean verify` (Surefire + JaCoCo 0.8.16).

## Surefire – Resultado de los tests

| Tests ejecutados | Fallos | Errores | Omitidos | Resultado |
|---|---|---|---|---|
| 6 | 0 | 0 | 0 | BUILD SUCCESS |

Cada método de test agrupa varios casos de prueba diseñados en el Paso 2:

| Método de test | Técnica | Nº de casos |
|---|---|---|
| testInvalidEquivalenceBoundaryAndErrorGuessCases | Clases de equivalencia inválidas, valores límite y conjetura de errores | 18 |
| testEachUseCases | Each use | 13 |
| testPairwiseCases | Pairwise | 156 |
| testDecisionCoverageCases | Cobertura de decisiones | 10 |
| testModifiedConditionDecisionCases | MC/DC | 24 |
| testNullStudentIsRejected | Conjetura de errores (estudiante nulo) | 1 |
| **Total** | | **222** |

## JaCoCo – Cobertura

| Clase | Líneas | Ramas | Instrucciones |
|---|---|---|---|
| CalculadoraBecas | 100 % (17/17) | 100 % (24/24) | 100 % |
| Estudiante | 100 % (18/18) | 100 % (18/18) | 100 % |
| Problema2 | 25 % (2/8) | – | 38 % |
| **Total** | **86 % (37/43)** | **100 % (42/42)** | **87 %** |
<img width="1265" height="162" alt="image" src="https://github.com/user-attachments/assets/aa191adb-094a-43c7-b2af-c13ec33b10c5" />


Se supera el mínimo del 80 % de cobertura de líneas exigido (regla `jacoco:check` del `pom.xml`). La lógica de negocio (`CalculadoraBecas`) y las validaciones (`Estudiante`) tienen cobertura completa. Las líneas sin cubrir son las del método `main` de `Problema2`, que solo muestra un ejemplo por consola.

## Cómo reproducirlo

    mvn clean verify

- Informe de JaCoCo: `target/site/jacoco/index.html`
- Informes de Surefire: `target/surefire-reports/`