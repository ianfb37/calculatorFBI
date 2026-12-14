# Calculator FBI

Aplicación de calculadora desarrollada en Java como práctica de programación. El proyecto utiliza Gradle como sistema de compilación e incluye configuración de Checkstyle y flujos de GitHub Actions.

## Tecnologías

- Java
- Gradle (Kotlin DSL: `build.gradle.kts` y `settings.gradle.kts`)
- Checkstyle (`config/`)
- GitHub Actions (`.github/`)

## Estructura del repositorio

- `src/`: código fuente de la aplicación.
- `config/`: configuración de herramientas de calidad de código.
- `gradle/`, `gradlew` y `gradlew.bat`: envoltorio de Gradle.
- `build.gradle.kts`: configuración de compilación.

## Compilación

```bash
./gradlew build
```

En Windows:

```bat
gradlew.bat build
```

## Autor

Ian Fuentes Bastida — [GitHub](https://github.com/ianfb37)
