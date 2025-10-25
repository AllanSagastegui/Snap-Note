<div align="center">

# SnapNote: Aplicación de Notas Android

**Una aplicación de notas moderna, offline-first, construida con Arquitectura Limpia y Jetpack Compose.**


  <p>
        <a href="https://kotlinlang.org/"><img src="https://img.shields.io/badge/Kotlin-2.2.21-blue.svg?style=for-the-badge&logo=kotlin" alt="Kotlin Version"></a>
        <a href="https://developer.android.com/jetpack/compose"><img src="https://img.shields.io/badge/Jetpack_Compose-2025.10.01-brightgreen.svg?style=for-the-badge&logo=jetpackcompose" alt="Jetpack Compose"></a>
        <a href="https://android-arsenal.com/api?level=27"><img src="https://img.shields.io/badge/MinAPI-27-orange?style=for-the-badge&logo=android" alt="MinAPI"></a>
  </p>
</div>

SnapNote es una aplicación de notas moderna para Android, diseñada como un demo de implementación de patrones de arquitectura de software robustos y escalables. El proyecto sigue una estricta **Arquitectura Limpia** y un enfoque **Offline-First**.

Este repositorio sirve como un ejemplo de referencia para construir aplicaciones Android resilientes y mantenibles utilizando las últimas tecnologías del ecosistema de Kotlin y Jetpack.

## ✨ Características

* **Creación, edición y eliminación de notas:** Gestión completa de notas.
* **Experiencia Offline-First:** 100% funcional sin conexión a internet.
* **Sincronización en la Nube:** Las notas se sincronizan automáticamente con Cloud Firestore.
* **OCR (Reconocimiento de Texto):** Extrae texto directamente desde imágenes para crear notas.
* **Búsqueda Local:** Funcionalidad de búsqueda que opera sobre la base de datos local de Room.

-----

## 🏛️ Arquitectura

La arquitectura de SnapNote está construida sobre tres pilares fundamentales para garantizar la separación de conceptos, la capacidad de prueba y la escalabilidad.

### 1\. Arquitectura Limpia (Clean Architecture)

El proyecto está dividido en tres módulos de Gradle que representan las capas de la Arquitectura Limpia.

* `:app` (**Presentación**): Contiene la UI (Jetpack Compose) y los ViewModels (MVVM). Depende únicamente de `:domain`.
* `:domain` (**Dominio**): Un módulo de Kotlin puro. Contiene los modelos de negocio (Entidades), los Casos de Uso (Interactors) y las interfaces de los repositorios. No tiene dependencias de Android ni de otras capas.
* `:data` (**Datos**): Contiene las implementaciones concretas de los repositorios, las fuentes de datos (Room, Firestore) y la lógica de sincronización. Depende de `:domain` para implementar sus interfaces.

### 2\. Única Fuente de Verdad (SSoT)

La base de datos local **Room** actúa como la Única Fuente de Verdad (SSoT) para todos los datos de la aplicación. La UI solo observa datos de Room. Los datos remotos de Firestore se usan para actualizar la base de datos local, pero nunca se consultan directamente para poblar la UI.

### 3\. Flujo de Datos Unidireccional (UDF)

La capa de presentación utiliza un patrón MVVM con un flujo de datos unidireccional.

**Estado hacia abajo, eventos hacia arriba**:

* El `ViewModel` expone un único `StateFlow` que contiene el estado de la UI (`UiState`).
* La UI de Jetpack Compose observa este `StateFlow` y reacciona a los cambios.
* Las interacciones del usuario se envían al `ViewModel` como eventos, que este procesa para actualizar el estado.

-----

## Conceptos Clave de Implementación

Más allá de los pilares de alto nivel, esta aplicación implementa patrones específicos para resolver problemas comunes del desarrollo de Android.

### 1\. Gestión de Estado Asíncrono con `Resource<T>`

Para manejar operaciones asíncronas (como cargas de red o consultas de base de datos) de una manera robusta y centralizada, utilizamos una `sealed interface` genérica llamada `Resource<T>`.

```kotlin
sealed interface Resource<out T> {
    data object Idle : Resource<Nothing>
    data object Loading : Resource<Nothing>
    data class Success<T>(val data: T) : Resource<T>
    data class Failure(val error: AppError) : Resource<Nothing>
}
```

* Esto permite a la UI reaccionar de forma exhaustiva a todos los estados posibles: `Idle` (inactivo), `Loading` (cargando), `Success` (éxito con datos) y `Failure` (fallo con error).
* El estado `Failure` contiene un objeto `AppError` personalizado, que incluye una **lambda `retryAction`**.
* Esto desacopla la UI de la lógica de reintento. El `ViewModel` empaqueta la lógica de reintento dentro del objeto de error, y la UI simplemente invoca la lambda (`error.retryAction?.invoke()`) si existe, sin saber qué operación específica está reintentando.

### 2\. Estrategia Offline-First: Actualización Optimista

Para una experiencia de usuario instantánea, las operaciones de escritura siguen una estrategia de "actualización optimista".

1.  **Escritura Inmediata:** Cuando el usuario guarda o edita una nota, los datos se escriben **inmediatamente** en la base de datos Room local con un indicador `isSynced = false`.
2.  **Retroalimentación Instantánea:** La UI, que observa la base de datos Room (nuestra SSoT), se actualiza al instante. El usuario percibe la acción como completada.
3.  **Sincronización en Segundo Plano:** Se encola una tarea de **WorkManager** para sincronizar esa nota específica con Cloud Firestore.
4.  **Confirmación:** Una vez que la sincronización en segundo plano es exitosa, el `WorkManager` actualiza la entrada en la base de datos Room a `isSynced = true`.

### 3\. Procesamiento en Segundo Plano: OCR con WorkManager

La funcionalidad de OCR (Reconocimiento Óptico de Caracteres) es un proceso intensivo que se gestiona en segundo plano.

1.  **UI (Presentación):** El usuario selecciona una imagen. La `Activity` o `Composable` pasa la URI de la imagen al `ViewModel`.
2.  **ViewModel (Presentación):** El `ViewModel` crea una `OneTimeWorkRequest` para un `OcrWorker` personalizado, pasando la URI de la imagen como dato de entrada.
3.  **Worker (Datos):** El `OcrWorker` (un `CoroutineWorker`) se ejecuta en segundo plano.
    * Recupera la URI.
    * Utiliza la API de **Google ML Kit** para procesar la imagen en el dispositivo y extraer el texto.
    * Invoca un `SaveNoteUseCase` (inyectado a través de Hilt) para guardar el texto extraído como una nueva nota en el repositorio.
4.  **Repositorio (Datos):** El `SaveNoteUseCase` guarda la nueva nota en Room (SSoT), y la UI se actualiza automáticamente.

-----

## Pila Tecnológica (Tech Stack)

### Core

* [Kotlin](https://kotlinlang.org/): Primer lenguaje para Android.
* [Coroutines](https://kotlinlang.org/docs/coroutines-overview.html): Para la programación asíncrona.
* [Kotlin Flows](https://kotlinlang.org/docs/flow.html) & `StateFlow`: Para flujos de datos reactivos.
* [Hilt](https://dagger.dev/hilt/): Para inyección de dependencias.

### UI (Capa de Presentación)

* [Jetpack Compose](https://developer.android.com/jetpack/compose): Kit de herramientas de UI declarativo.
* [ViewModel](https://developer.android.com/topic/libraries/architecture/viewmodel): Para la gestión de estado de la UI.
* [Navigation-Compose](https://developer.android.com/jetpack/compose/navigation): Para la navegación entre pantallas.

### Datos (Capa de Datos)

* [Room](https://developer.android.com/jetpack/androidx/releases/room): Base de datos local (SSoT).
* [Cloud Firestore](https://firebase.google.com/products/firestore): Base de datos remota para sincronización.
* [WorkManager](https://developer.android.com/jetpack/androidx/releases/work): Para tareas en segundo plano (OCR, Sincronización).
* [Google ML Kit](https://developers.google.com/ml-kit): Para el reconocimiento de texto (OCR).

### Pruebas (Testing)

* [JUnit](https://junit.org/junit5/): Para pruebas unitarias.
* [Mockito](https://site.mockito.org/): Para la simulación (mocking) de dependencias.
* [Turbine](https://github.com/cashapp/turbine): Para probar los `Flows` de Kotlin.

-----

## Inyección de Dependencias (Hilt)

Usamos **Hilt** para gestionar la inyección de dependencias. Esto desacopla las clases y facilita las pruebas. La estrategia principal distingue entre `@Binds` y `@Provides`:

* `@Provides`: Se utiliza para crear instancias de clases que no poseemos o que requieren un *builder*, como bibliotecas externas.

    * **Ejemplo:** Proporcionar la instancia de `AppDatabase` (construida con `Room.databaseBuilder(...)`) o la instancia de `FirebaseFirestore`.

* `@Binds`: Se utiliza en módulos abstractos para enlazar una interfaz a su implementación concreta (que tiene un constructor inyectable). Es más eficiente que `@Provides` ya que genera menos código.

    * **Ejemplo:** Enlazar la interfaz `NoteRepository` a su implementación `NoteRepositoryImpl`.

-----

## Estrategia de Pruebas

La arquitectura está diseñada para ser altamente comprobable, siguiendo el modelo de la **Pirámide de Pruebas**.

### 1\. Pruebas Unitarias (Base: \~70%)

* **Qué:** Componentes individuales en aislamiento. Se ejecutan en la JVM local.
* **Ubicación:** `src/test`
* **Capa de Dominio:** Se prueban los **Casos de Uso** (UseCases) simulando (`mock`) el `NoteRepository` con **Mockito**.
* **Capa de Presentación:** Se prueban los **ViewModels**, verificando que los eventos de UI transformen correctamente el `UiState`. Se usa **Turbine** para probar las emisiones de `StateFlow`.

### 2\. Pruebas de Integración (Medio: \~20%)

* **Qué:** Interacción entre varios componentes.
* **Ubicación:** `src/test` (para JVM) o `src/androidTest` (para instrumentadas)
* **Capa de Datos:** Se prueba el **`NoteRepositoryImpl`**. Se utiliza una base de datos Room **en memoria** real para probar la lógica de la SSoT, mientras se simula (`mock`) la API de red (Firestore).

### 3\. Pruebas de UI (Cima: \~10%)

* **Qué:** Pruebas de extremo a extremo (E2E) que simulan la interacción del usuario. Se ejecutan en un emulador o dispositivo real.
* **Ubicación:** `src/androidTest`
* **Capa de Datos:** Se prueban los **DAOs de Room** para verificar que las consultas SQL son correctas contra una base de datos SQLite real.
* **Capa de Presentación:** Se prueban los flujos de usuario críticos en **Jetpack Compose** (ej. "crear nota", "eliminar nota") para asegurar que la UI refleja el estado correctamente.

-----

## Cómo Empezar

Para compilar y ejecutar este proyecto, necesitarás seguir estos pasos:

### 1\. Clonar el Repositorio

```bash
git clone https://github.com/AllanSagastegui/Snap-Note.git
cd Snap-Note
```

### 2\. Conectar Firebase

Este proyecto utiliza Firebase para la sincronización de datos.

1.  Ve a la [Consola de Firebase](https://console.firebase.google.com/).
2.  Crea un nuevo proyecto.
3.  Añade una aplicación de Android con el ID de paquete: **`pe.ask.snapnote`**.
4.  Descarga el archivo `google-services.json` que se genera.
5.  Coloca este archivo en la raíz del módulo de la aplicación: `/app/google-services.json`.

### 3\. Compilar y Ejecutar

Una vez que tengas el archivo `google-services.json` en la carpeta `/app`, puedes compilar y ejecutar la aplicación a través de Android Studio.

-----

## Contribuciones

Las contribuciones son bienvenidas. Si tienes una idea para mejorar la app, por favor abre un *issue* para discutirlo o envía un *pull request*.

1.  Haz un Fork del proyecto.
2.  Crea tu rama de feature (`git checkout -b feature/AmazingFeature`).
3.  Haz commit de tus cambios (`git commit -m 'feat: añadir AmazingFeature'`).
4.  Haz push a la rama (`git push origin feature/AmazingFeature`).
5.  Abre un Pull Request.