# Estructura del Proyecto Android

![Android Project Structure](https://developer.android.com/static/images/tools/studio/project-android-view_2x.png)

Un proyecto Android tiene una **estructura específica** que organiza el código fuente, recursos y configuraciones. En este documento exploraremos la estructura de un proyecto *"Hola Mundo"* básico desarrollado en **Kotlin**.

## 1. Vista General del Proyecto

Cuando creamos un nuevo proyecto Android en **Android Studio**, se genera automáticamente una estructura de directorios que sigue las convenciones de Android. La estructura principal incluye:

### 1.1 Directorios Principales

1. **`app/`** - Módulo principal de la aplicación
2. **`gradle/`** - Archivos de configuración de Gradle
3. **`build.gradle`** - Scripts de construcción del proyecto
4. **`settings.gradle`** - Configuración de módulos del proyecto

## 2. Estructura del Módulo `app/`

El directorio `app/` contiene todo el código y recursos de nuestra aplicación:

```
app/
├── build.gradle (Module: app)
├── proguard-rules.pro
└── src/
    ├── androidTest/
    ├── main/
    │   ├── java/com/ejemplo/holamundo/
    │   │   └── MainActivity.kt
    │   ├── res/
    │   │   ├── drawable/
    │   │   ├── layout/
    │   │   │   └── activity_main.xml
    │   │   ├── mipmap/
    │   │   ├── values/
    │   │   │   ├── colors.xml
    │   │   │   ├── strings.xml
    │   │   │   └── themes.xml
    │   │   └── xml/
    │   └── AndroidManifest.xml
    └── test/
```

### 2.1 Código Fuente (`src/main/java/`)

El código fuente de nuestra aplicación se encuentra en el directorio `java/` (aunque usemos Kotlin). Aquí está nuestro **MainActivity.kt**:

```kotlin
package com.ejemplo.holamundo

import androidx.appcompat.app.AppCompatActivity
import android.os.Bundle

class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        
        // Código adicional para "Hola Mundo"
        println("¡Hola Mundo desde Kotlin!")
    }
}
```

!!! note "Nota Importante"
    Aunque el directorio se llama `java/`, **podemos usar Kotlin** sin problemas. Android Studio maneja ambos lenguajes automáticamente.

### 2.2 Recursos (`src/main/res/`)

Los recursos de la aplicación se organizan en subdirectorios específicos:

#### Layout (`res/layout/`)
Contiene los archivos XML que definen la interfaz de usuario:

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:gravity="center">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/hello_world"
        android:textSize="24sp"
        android:textStyle="bold" />

</LinearLayout>
```

#### Values (`res/values/`)
Contiene archivos XML con valores como strings, colores y estilos:

**strings.xml:**
```xml
<resources>
    <string name="app_name">Hola Mundo</string>
    <string name="hello_world">¡Hola Mundo!</string>
</resources>
```

**colors.xml:**
```xml
<resources>
    <color name="purple_200">#FFBB86FC</color>
    <color name="purple_500">#FF6200EE</color>
    <color name="teal_200">#FF03DAC5</color>
</resources>
```

## 3. AndroidManifest.xml

El archivo **AndroidManifest.xml** es ***fundamental*** para cualquier aplicación Android. Define:

- **Permisos** de la aplicación
- **Actividades** y sus configuraciones
- **Servicios** y componentes
- **Información** de la aplicación

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.ejemplo.holamundo">

    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:theme="@style/Theme.HolaMundo">
        
        <activity
            android:name=".MainActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
        
    </application>
</manifest>
```

## 4. Tipos de Recursos Android

Android organiza los recursos en diferentes categorías:

| Tipo | Directorio | Descripción |
|------|------------|-------------|
| **Layouts** | `res/layout/` | Archivos XML de interfaz de usuario |
| **Strings** | `res/values/` | Textos y cadenas de caracteres |
| **Drawables** | `res/drawable/` | Imágenes, iconos y gráficos vectoriales |
| **Mipmaps** | `res/mipmap/` | Iconos de la aplicación en diferentes densidades |
| **Colors** | `res/values/` | Definiciones de colores |
| **Styles** | `res/values/` | Estilos y temas de la aplicación |

## 5. Flujo de Ejecución

El flujo básico de una aplicación Android "Hola Mundo" sigue estos pasos:

1. **Inicio de la aplicación** → El sistema Android lee el `AndroidManifest.xml`
2. **Carga de la actividad principal** → Se ejecuta `MainActivity.onCreate()`
3. **Inflado del layout** → Se carga `activity_main.xml`
4. **Renderizado** → Se muestra la interfaz al usuario

## 6. Enlaces Útiles

Para profundizar en el desarrollo Android, consulta estos recursos:

- [Documentación oficial de Android](https://developer.android.com/docs)
- [Guía de Kotlin para Android](https://developer.android.com/kotlin)
- [Android Studio User Guide](https://developer.android.com/studio/intro)

## 7. Buenas Prácticas

### Organización del Código

- **Usa nombres descriptivos** para archivos y recursos
- **Mantén separadas** las responsabilidades (UI, lógica, datos)
- **Utiliza comentarios** para explicar código complejo
- **Sigue las convenciones** de nomenclatura de Android

### Gestión de Recursos

- **Externaliza strings** en `strings.xml` para facilitar la internacionalización
- **Usa recursos vectoriales** cuando sea posible para mejor escalabilidad
- **Organiza recursos** por funcionalidad o pantalla

!!! tip "Consejo"
    Siempre utiliza `@string/` para referenciar textos en lugar de hardcodearlos directamente en el XML. Esto facilita la **localización** y el **mantenimiento** del código.
