# Recursos y Assets en Android

![Android Resources](https://developer.android.com/static/images/guide/topics/resources/resources_2x.png)

Los **recursos** son elementos externos al código que utiliza tu aplicación, como imágenes, layouts, strings y colores. Android proporciona un sistema robusto para gestionar estos recursos de manera ***eficiente*** y ***organizada***.

## 1. ¿Qué son los Recursos?

Los recursos en Android son archivos y valores que se almacenan por separado del código de la aplicación. Esto permite:

- **Localización** fácil para diferentes idiomas
- **Adaptación** a diferentes tamaños de pantalla
- **Mantenimiento** simplificado del código
- **Reutilización** de elementos comunes

## 2. Estructura del Directorio `res/`

El directorio `res/` contiene todos los recursos de la aplicación organizados en subdirectorios específicos:

```
res/
├── drawable/          # Imágenes y gráficos vectoriales
├── drawable-hdpi/     # Imágenes para alta densidad
├── drawable-mdpi/     # Imágenes para densidad media
├── drawable-xhdpi/    # Imágenes para extra alta densidad
├── drawable-xxhdpi/   # Imágenes para extra extra alta densidad
├── layout/            # Archivos XML de diseño
├── layout-land/       # Layouts para orientación horizontal
├── mipmap/            # Iconos de la aplicación
├── values/            # Valores como strings, colores, dimensiones
├── values-es/         # Valores en español
├── values-night/      # Valores para modo oscuro
├── raw/               # Archivos raw (audio, video, etc.)
└── xml/               # Archivos XML arbitrarios
```

## 3. Tipos de Recursos Principales

### 3.1 String Resources (`values/strings.xml`)

Los strings externalizados facilitan la **localización** y el **mantenimiento**:

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <!-- Strings básicos -->
    <string name="app_name">Hola Mundo</string>
    <string name="hello_world">¡Hola Mundo!</string>
    <string name="welcome_message">Bienvenido a nuestra aplicación</string>
    
    <!-- Strings con formato -->
    <string name="welcome_user">Hola, %1$s! Tienes %2$d mensajes nuevos</string>
    
    <!-- Plurales -->
    <plurals name="message_count">
        <item quantity="zero">No tienes mensajes</item>
        <item quantity="one">Tienes un mensaje</item>
        <item quantity="other">Tienes %d mensajes</item>
    </plurals>
    
    <!-- Arrays de strings -->
    <string-array name="planets_array">
        <item>Mercurio</item>
        <item>Venus</item>
        <item>Tierra</item>
        <item>Marte</item>
    </string-array>
</resources>
```

#### Uso en Kotlin:
```kotlin
// String simple
val appName = getString(R.string.app_name)

// String con formato
val welcomeMsg = getString(R.string.welcome_user, "Juan", 5)

// Array de strings
val planets = resources.getStringArray(R.array.planets_array)
```

### 3.2 Color Resources (`values/colors.xml`)

Define una paleta de colores consistente para toda la aplicación:

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <!-- Colores primarios -->
    <color name="primary">#6200EE</color>
    <color name="primary_variant">#3700B3</color>
    <color name="secondary">#03DAC6</color>
    <color name="secondary_variant">#018786</color>
    
    <!-- Colores de superficie -->
    <color name="background">#FFFFFF</color>
    <color name="surface">#FFFFFF</color>
    <color name="error">#B00020</color>
    
    <!-- Colores de texto -->
    <color name="on_primary">#FFFFFF</color>
    <color name="on_secondary">#000000</color>
    <color name="on_background">#000000</color>
    <color name="on_surface">#000000</color>
    <color name="on_error">#FFFFFF</color>
    
    <!-- Colores personalizados -->
    <color name="success_green">#4CAF50</color>
    <color name="warning_orange">#FF9800</color>
    <color name="info_blue">#2196F3</color>
</resources>
```

### 3.3 Dimension Resources (`values/dimens.xml`)

Centraliza las dimensiones para mantener consistencia visual:

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <!-- Márgenes estándar -->
    <dimen name="margin_small">8dp</dimen>
    <dimen name="margin_medium">16dp</dimen>
    <dimen name="margin_large">24dp</dimen>
    <dimen name="margin_xlarge">32dp</dimen>
    
    <!-- Padding estándar -->
    <dimen name="padding_small">4dp</dimen>
    <dimen name="padding_medium">8dp</dimen>
    <dimen name="padding_large">16dp</dimen>
    
    <!-- Tamaños de texto -->
    <dimen name="text_size_small">12sp</dimen>
    <dimen name="text_size_medium">16sp</dimen>
    <dimen name="text_size_large">20sp</dimen>
    <dimen name="text_size_xlarge">24sp</dimen>
    
    <!-- Elevaciones -->
    <dimen name="elevation_card">4dp</dimen>
    <dimen name="elevation_fab">8dp</dimen>
</resources>
```

## 4. Drawable Resources

### 4.1 Tipos de Drawables

Android soporta varios tipos de recursos gráficos:

| Tipo | Extensión | Descripción |
|------|-----------|-------------|
| **Bitmap** | `.png`, `.jpg`, `.gif` | Imágenes rasterizadas |
| **Vector** | `.xml` | Gráficos vectoriales escalables |
| **Shape** | `.xml` | Formas geométricas definidas por código |
| **Layer List** | `.xml` | Combinación de múltiples drawables |
| **State List** | `.xml` | Drawables que cambian según el estado |

### 4.2 Vector Drawables

Los **vector drawables** son ideales para iconos y gráficos simples:

```xml
<!-- res/drawable/ic_heart.xml -->
<vector xmlns:android="http://schemas.android.com/apk/res/android"
    android:width="24dp"
    android:height="24dp"
    android:viewportWidth="24"
    android:viewportHeight="24"
    android:tint="?attr/colorOnSurface">
    
    <path
        android:fillColor="@android:color/white"
        android:pathData="M12,21.35l-1.45,-1.32C5.4,15.36 2,12.28 2,8.5 2,5.42 4.42,3 7.5,3c1.74,0 3.41,0.81 4.5,2.09C13.09,3.81 14.76,3 16.5,3 19.58,3 22,5.42 22,8.5c0,3.78 -3.4,6.86 -8.55,11.54L12,21.35z"/>
</vector>
```

### 4.3 Shape Drawables

Crea formas personalizadas sin necesidad de imágenes:

```xml
<!-- res/drawable/rounded_button.xml -->
<shape xmlns:android="http://schemas.android.com/apk/res/android"
    android:shape="rectangle">
    
    <solid android:color="@color/primary" />
    
    <corners android:radius="8dp" />
    
    <stroke
        android:width="2dp"
        android:color="@color/primary_variant" />
        
    <padding
        android:left="16dp"
        android:top="8dp"
        android:right="16dp"
        android:bottom="8dp" />
</shape>
```

## 5. Layout Resources

### 5.1 Layout Básico para "Hola Mundo"

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout 
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="@color/background"
    tools:context=".MainActivity">

    <ImageView
        android:id="@+id/logo"
        android:layout_width="120dp"
        android:layout_height="120dp"
        android:src="@drawable/ic_android"
        android:contentDescription="@string/app_logo_description"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        android:layout_marginTop="@dimen/margin_xlarge" />

    <TextView
        android:id="@+id/title"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/hello_world"
        android:textSize="@dimen/text_size_xlarge"
        android:textColor="@color/on_background"
        android:textStyle="bold"
        app:layout_constraintTop_toBottomOf="@id/logo"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        android:layout_marginTop="@dimen/margin_large" />

    <Button
        android:id="@+id/button_hello"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/button_say_hello"
        android:background="@drawable/rounded_button"
        app:layout_constraintTop_toBottomOf="@id/title"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        android:layout_marginTop="@dimen/margin_medium" />

</androidx.constraintlayout.widget.ConstraintLayout>
```

## 6. Configuración para Diferentes Dispositivos

### 6.1 Densidades de Pantalla

Android maneja automáticamente diferentes densidades usando calificadores:

- **`mdpi`** (160 dpi) - Densidad media
- **`hdpi`** (240 dpi) - Alta densidad  
- **`xhdpi`** (320 dpi) - Extra alta densidad
- **`xxhdpi`** (480 dpi) - Extra extra alta densidad
- **`xxxhdpi`** (640 dpi) - Extra extra extra alta densidad

### 6.2 Orientaciones

```
res/
├── layout/
│   └── activity_main.xml          # Layout por defecto (vertical)
└── layout-land/
    └── activity_main.xml          # Layout para horizontal
```

### 6.3 Tamaños de Pantalla

```
res/
├── values/
│   └── dimens.xml                 # Dimensiones por defecto
├── values-sw600dp/
│   └── dimens.xml                 # Tablets (ancho mínimo 600dp)
└── values-sw720dp/
    └── dimens.xml                 # Tablets grandes (ancho mínimo 720dp)
```

## 7. Assets vs Resources

### 7.1 Diferencias Principales

| Aspecto | **Resources (`res/`)** | **Assets (`assets/`)** |
|---------|----------------------|----------------------|
| **Acceso** | A través de `R.id` | Por nombre de archivo |
| **Compilación** | Compilados y optimizados | Sin procesar |
| **Localización** | Soportada automáticamente | Manual |
| **Uso típico** | UI, strings, imágenes | Archivos de datos, fuentes |

### 7.2 Cuándo Usar Assets

Los **assets** son útiles para:

- Archivos de **base de datos** preempaquetados
- **Fuentes personalizadas**
- Archivos de **configuración JSON**
- **Documentación** o archivos de ayuda

```kotlin
// Leer archivo desde assets
val inputStream = assets.open("config.json")
val jsonString = inputStream.bufferedReader().use { it.readText() }
```

## 8. Buenas Prácticas

### 8.1 Nomenclatura de Recursos

Sigue estas convenciones para mantener el código organizado:

```
// Drawables
ic_*          # Iconos (ic_home, ic_settings)
bg_*          # Backgrounds (bg_gradient, bg_card)
img_*         # Imágenes (img_banner, img_profile)

// Layouts
activity_*    # Layouts de actividades
fragment_*    # Layouts de fragmentos
item_*        # Layouts de elementos de lista
dialog_*      # Layouts de diálogos

// IDs
btn_*         # Botones (btn_submit, btn_cancel)
tv_*          # TextViews (tv_title, tv_description)
et_*          # EditTexts (et_username, et_password)
```

### 8.2 Optimización de Recursos

1. **Usa vector drawables** para iconos simples
2. **Comprime imágenes** antes de incluirlas
3. **Evita recursos duplicados** entre densidades
4. **Utiliza WebP** para imágenes complejas

### 8.3 Localización

Para soportar múltiples idiomas:

```
res/
├── values/
│   └── strings.xml           # Español (por defecto)
├── values-en/
│   └── strings.xml           # Inglés
├── values-fr/
│   └── strings.xml           # Francés
└── values-de/
    └── strings.xml           # Alemán
```

## 9. Herramientas Útiles

### 9.1 Android Asset Studio

[Android Asset Studio](https://romannurik.github.io/AndroidAssetStudio/) es una herramienta online para generar:

- **Iconos de aplicación** en todas las densidades
- **Iconos de notificación**
- **Iconos de acción**
- **Formas personalizadas**

### 9.2 Vector Asset Studio

Integrado en Android Studio para convertir:

- **Archivos SVG** a vector drawables
- **Iconos de Material Design**
- **Iconos personalizados**

## 10. Ejemplo Completo: "Hola Mundo"

### 10.1 Estructura de Recursos Completa

```
res/
├── drawable/
│   ├── ic_android.xml
│   ├── bg_gradient.xml
│   └── rounded_button.xml
├── layout/
│   └── activity_main.xml
├── mipmap-*/
│   └── ic_launcher.png
└── values/
    ├── strings.xml
    ├── colors.xml
    ├── dimens.xml
    └── styles.xml
```

!!! success "Resultado Final"
    Con esta estructura de recursos, nuestra aplicación "Hola Mundo" tendrá:
    
    - **Interfaz consistente** y profesional
    - **Soporte para localización**
    - **Adaptación automática** a diferentes dispositivos
    - **Código mantenible** y escalable

## 11. Enlaces de Referencia

Para profundizar en la gestión de recursos Android:

- [App Resources Overview](https://developer.android.com/guide/topics/resources/providing-resources)
- [Resource Types](https://developer.android.com/guide/topics/resources/available-resources)
- [Supporting Different Screen Sizes](https://developer.android.com/training/multiscreen/screensizes)

!!! tip "Consejo Final"
    Siempre **externaliza** strings, colores y dimensiones en archivos de recursos. Esto no solo mejora la organización del código, sino que también facilita enormemente el **mantenimiento** y la **localización** de tu aplicación.