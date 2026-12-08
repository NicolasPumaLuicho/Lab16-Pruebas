# Lab 16 – Pruebas en Android (Testing Basics)

Repositorio del Laboratorio 16 del curso de Programación en Móviles (Tecsup).

Proyecto base: TO-DO app de los Android Architecture Blueprints, usado en el codelab
"Advanced Android in Kotlin – Testing Basics".

## Qué contiene

- **Pruebas unitarias** en `app/src/test`:
  - `StatisticsUtilsTest`: 5 casos para `getActiveAndCompletedStats` (100% activas,
    100% completadas, mixto 40/60, lista vacía y lista nula).
  - `TasksViewModelTest`: 2 pruebas del `TasksViewModel` con Robolectric y AndroidX Test
    (`addNewTask_setsNewTaskEvent`, `getTasksAddViewVisible`).
  - `LiveDataTestUtil`: utilidad `getOrAwaitValue` para observar `LiveData` en pruebas.
- **TDD aplicado**: primero se escribieron las pruebas de los casos borde, se comprobó que
  fallaban (lista vacía lanzaba excepción y lista nula un `NullPointerException`) y luego se
  corrigió `getActiveAndCompletedStats` para devolver 0/0 en esos casos.
- **Actualización del entorno**: Gradle 7.6.4, AGP 7.4.2, Kotlin 1.8.22, Room 2.5.2 y
  compileSdk 34 para que el proyecto (de 2021) compile con JDK 17.

## Cómo ejecutar las pruebas

```bash
./gradlew testDebugUnitTest
```

## Codelab

https://developer.android.com/codelabs/advanced-android-kotlin-training-testing-basics
