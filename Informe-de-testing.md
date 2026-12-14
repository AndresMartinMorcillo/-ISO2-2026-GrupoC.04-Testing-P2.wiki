# Informe de testing

Generado con `mvn clean verify` sobre la rama `main` (Surefire + JaCoCo 0.8.16).

## Surefire – Resultado de los tests

| Tests ejecutados | Fallos | Errores | Omitidos | Resultado |
|---|---|---|---|---|
| 7 | 0 | 0 | 0 | BUILD SUCCESS |

Cada método de test agrupa varios casos de prueba diseñados en el Paso 2:

| Método de test | Técnica | Nº de casos |
|---|---|---|
| testInvalidEquivalenceBoundaryAndErrorGuessCases | Clases de equivalencia inválidas, valores límite y conjetura de errores | 18 |
| testEachUseCases | Each use | 13 |
| testPairwiseCases | Pairwise | 156 |
| testDecisionCoverageCases | Cobertura de decisiones | 10 |
| testModifiedConditionDecisionCases | MC/DC | 24 |
| testNullStudentIsRejected | Conjetura de errores (estudiante nulo) | 1 |
| testMainPrintsExampleResult | Prueba de la ejecución de ejemplo (main) | 1 |
| **Total** | | **223** |

## JaCoCo – Cobertura

| Clase | Líneas | Ramas | Instrucciones |
|---|---|---|---|
| CalculadoraBecas | 100 % (17/17) | 100 % (24/24) | 100 % |
| Estudiante | 100 % (18/18) | 100 % (18/18) | 100 % |
| Problema2 | 88 % (7/8) | – | 92 % |
| **Total** | **98 % (42/43)** | **100 % (42/42)** | **98 %** |
<img width="1917" height="252" alt="image" src="https://github.com/user-attachments/assets/2cba397c-970c-4138-874f-d64ca79ae434" />


Se supera el mínimo del 80 % de cobertura de líneas exigido (regla `jacoco:check` del `pom.xml`). La lógica de negocio (`CalculadoraBecas`) y las validaciones (`Estudiante`) tienen cobertura completa. La única línea sin cubrir es el constructor por defecto de `Problema2`, que Java genera automáticamente y que no se usa porque todos sus métodos son estáticos.

## Cómo reproducirlo

    mvn clean verify

- Informe de JaCoCo: `target/site/jacoco/index.html`
- Informes de Surefire: `target/surefire-reports/`