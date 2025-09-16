# Sistema Gradle en Android

![Gradle Logo](https://gradle.org/images/gradle-knowledge-graph-logo.png)

**Gradle** es el sistema de construcción (*build system*) oficial para Android. Se encarga de ***compilar***, ***empaquetar*** y ***gestionar las dependencias*** de nuestro proyecto Android.

## 1. ¿Qué es Gradle?

Gradle es una herramienta de automatización de construcción que:

- **Compila** el código fuente Kotlin/Java
- **Gestiona dependencias** externas
- **Empaqueta** la aplicación en formato APK/AAB
- **Ejecuta pruebas** automatizadas
- **Optimiza** el código para producción

## 2. Estructura de Archivos Gradle

Un proyecto Android típico contiene varios archivos de configuración Gradle:

### 2.1 Archivos Principales

```
proyecto/
├── build.gradle (Project)
├── settings.gradle
├── gradle.properties
├── gradlew
├── gradlew.bat
├── gradle/
│   └── wrapper/
│       ├── gradle-wrapper.jar
│       └── gradle-wrapper.properties
└── app/
    └── build.gradle (Module: app)
```

## 3. build.gradle (Project Level)

Este archivo configura las opciones **globales** del proyecto:

```gradle
// Top-level build file where you can add configuration options common to all sub-projects/modules.
buildscript {
    ext.kotlin_version = "1.8.20"
    repositories {
        google()
        mavenCentral()
    }
    dependencies {
        classpath "com.android.tools.build:gradle:8.0.2"
        classpath "org.jetbrains.kotlin:kotlin-gradle-plugin:$kotlin_version"
        
        // NOTE: Do not place your application dependencies here; they belong
        // in the individual module build.gradle files
    }
}

allprojects {
    repositories {
        google()
        mavenCentral()
    }
}

task clean(type: Delete) {
    delete rootProject.buildDir
}
```

### 3.1 Componentes Clave

| Sección | Descripción |
|---------|-------------|
| **`buildscript`** | Configuración para el proceso de construcción |
| **`repositories`** | Repositorios donde buscar dependencias |
| **`dependencies`** | Plugins y herramientas de construcción |
| **`allprojects`** | Configuración aplicada a todos los módulos |

## 4. build.gradle (Module: app)

Este es el archivo ***más importante*** para nuestra aplicación:

```gradle
plugins {
    id 'com.android.application'
    id 'org.jetbrains.kotlin.android'
}

android {
    namespace 'com.ejemplo.holamundo'
    compileSdk 34

    defaultConfig {
        applicationId "com.ejemplo.holamundo"
        minSdk 24
        targetSdk 34
        versionCode 1
        versionName "1.0"

        testInstrumentationRunner "androidx.test.runner.AndroidJUnitRunner"
    }

    buildTypes {
        release {
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
        }
        debug {
            debuggable true
            applicationIdSuffix ".debug"
        }
    }
    
    compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }
    
    kotlinOptions {
        jvmTarget = '1.8'
    }
}

dependencies {
    implementation 'androidx.core:core-ktx:1.10.1'
    implementation 'androidx.appcompat:appcompat:1.6.1'
    implementation 'com.google.android.material:material:1.9.0'
    implementation 'androidx.constraintlayout:constraintlayout:2.1.4'
    
    testImplementation 'junit:junit:4.13.2'
    androidTestImplementation 'androidx.test.ext:junit:1.1.5'
    androidTestImplementation 'androidx.test.espresso:espresso-core:3.5.1'
}
```

### 4.1 Configuración Android

#### Versiones de SDK
- **`compileSdk`**: Versión del SDK para compilar (última disponible)
- **`minSdk`**: Versión mínima de Android soportada
- **`targetSdk`**: Versión objetivo para optimizaciones

#### Build Types
Los *build types* definen diferentes configuraciones de construcción:

=== "Release"
    ```gradle
    release {
        minifyEnabled true
        proguardFiles getDefaultProguardFile('proguard-android-optimize.txt')
        signingConfig signingConfigs.release
    }
    ```

=== "Debug"
    ```gradle
    debug {
        debuggable true
        applicationIdSuffix ".debug"
        versionNameSuffix "-DEBUG"
    }
    ```

## 5. Gestión de Dependencias

### 5.1 Tipos de Dependencias

Gradle maneja diferentes tipos de dependencias:

```gradle
dependencies {
    // Dependencias de implementación (incluidas en el APK)
    implementation 'androidx.core:core-ktx:1.10.1'
    
    // Dependencias de API (expuestas a otros módulos)
    api 'com.squareup.retrofit2:retrofit:2.9.0'
    
    // Dependencias de compilación únicamente
    compileOnly 'javax.annotation:javax.annotation-api:1.3.2'
    
    // Dependencias de runtime únicamente
    runtimeOnly 'com.h2database:h2:2.1.214'
    
    // Dependencias para pruebas unitarias
    testImplementation 'junit:junit:4.13.2'
    
    // Dependencias para pruebas de instrumentación
    androidTestImplementation 'androidx.test.espresso:espresso-core:3.5.1'
}
```

### 5.2 Librerías Comunes para "Hola Mundo"

Para un proyecto básico, estas son las dependencias **esenciales**:

1. **AndroidX Core KTX** - Extensiones de Kotlin para Android
2. **AppCompat** - Compatibilidad con versiones anteriores
3. **Material Design** - Componentes de interfaz moderna
4. **ConstraintLayout** - Layout flexible y eficiente

## 6. Gradle Wrapper

El **Gradle Wrapper** garantiza que todos los desarrolladores usen la misma versión de Gradle:

### 6.1 gradle-wrapper.properties
```properties
distributionBase=GRADLE_USER_HOME
distributionPath=wrapper/dists
distributionUrl=https\://services.gradle.org/distributions/gradle-8.0-bin.zip
zipStoreBase=GRADLE_USER_HOME
zipStorePath=wrapper/dists
```

### 6.2 Comandos Útiles

```bash
# Compilar el proyecto
./gradlew build

# Instalar en dispositivo conectado
./gradlew installDebug

# Ejecutar pruebas
./gradlew test

# Limpiar archivos de construcción
./gradlew clean

# Ver dependencias
./gradlew dependencies
```

## 7. Configuración Avanzada

### 7.1 Product Flavors

Los *product flavors* permiten crear diferentes versiones de la app:

```gradle
android {
    flavorDimensions "version"
    
    productFlavors {
        free {
            dimension "version"
            applicationIdSuffix ".free"
            versionNameSuffix "-free"
        }
        
        premium {
            dimension "version"
            applicationIdSuffix ".premium"
            versionNameSuffix "-premium"
        }
    }
}
```

### 7.2 Signing Config

Configuración para firmar la aplicación:

```gradle
android {
    signingConfigs {
        release {
            keyAlias 'my-key-alias'
            keyPassword 'my-key-password'
            storeFile file('my-release-key.keystore')
            storePassword 'my-keystore-password'
        }
    }
}
```

## 8. Optimización y ProGuard

**ProGuard** optimiza y ofusca el código para producción:

```gradle
android {
    buildTypes {
        release {
            minifyEnabled true
            shrinkResources true
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
        }
    }
}
```

### 8.1 Beneficios de ProGuard

- **Reduce el tamaño** del APK
- **Ofusca el código** para mayor seguridad
- **Elimina código no utilizado**
- **Optimiza el rendimiento**

## 9. Troubleshooting Común

### 9.1 Problemas Frecuentes

!!! warning "Error de Sincronización"
    Si Gradle no sincroniza correctamente:
    
    1. **File → Invalidate Caches and Restart**
    2. Verificar conexión a internet
    3. Limpiar proyecto: `./gradlew clean`

!!! error "Dependencias Conflictivas"
    Para resolver conflictos de versiones:
    ```gradle
    configurations.all {
        resolutionStrategy {
            force 'com.android.support:support-annotations:28.0.0'
        }
    }
    ```

## 10. Enlaces de Referencia

Para más información sobre Gradle en Android:

- [Gradle User Manual](https://docs.gradle.org/current/userguide/userguide.html)
- [Android Gradle Plugin User Guide](https://developer.android.com/studio/build)
- [Gradle Build Language Reference](https://docs.gradle.org/current/dsl/)

!!! tip "Consejo Pro"
    Utiliza siempre el **Gradle Wrapper** (`./gradlew`) en lugar de una instalación global de Gradle. Esto garantiza consistencia entre diferentes entornos de desarrollo.
