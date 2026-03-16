# 🃏 Pokecard Dex

![coverage][coverage_badge]
[![style: very good analysis][very_good_analysis_badge]][very_good_analysis_link]
[![License: MIT][license_badge]][license_link]
[![Flutter][flutter_badge]][flutter_link]

---

**Pokecard Dex** es una aplicación desarrollada en Flutter que implementa una lista infinita (*infinite scroll*) de cartas del juego de cartas coleccionables de Pokémon (Pokémon TCG). Está diseñada siguiendo las mejores prácticas de desarrollo, utilizando **Clean Architecture** y **BLoC** para el manejo del estado.

Generado originalmente por el [Very Good CLI][very_good_cli_link] 🤖.

## ✨ Características Principales

- 📜 **Lista Infinita (Infinite Scroll):** Navega a través de miles de cartas de Pokémon sin interrupciones gracias a la paginación eficiente.
- 🏗️ **Clean Architecture:** Estructura modular dividida en capas (Domain, Data y Presentation) para lograr un código mantenible, escalable y fácil de testear.
- 🧠 **BLoC (Business Logic Component):** Gestión del estado de la aplicación de manera predecible y robusta utilizando `flutter_bloc`.
- 🌐 **Consumo de API REST:** Integración real con la API v2 de `pokemontcg.io` mediante `dio` para obtener la información oficial de las cartas.
- 🌍 **Internacionalización (i18n):** Soporte multi-idioma integrado (Inglés y Español).
- 🧪 **Testing:** Alta cobertura de pruebas unitarias y de widgets, empleando `bloc_test` y `mocktail`.
- 🎨 **Múltiples Sabores (Flavors):** Configuración lista para entornos de `development`, `staging` y `production`.

---

## 🛠️ Tecnologías Utilizadas

- **[Flutter](https://flutter.dev/):** ^3.35.0
- **[Dart](https://dart.dev/):** ^3.9.0
- **[Bloc](https://pub.dev/packages/flutter_bloc):** Manejo de estado centralizado y manejo de eventos.
- **[Dio](https://pub.dev/packages/dio):** Cliente HTTP potente para peticiones de red.
- **[Equatable](https://pub.dev/packages/equatable):** Comparación de objetos simplificada para optimizar las reconstrucciones de UI.
- **[Very Good Analysis](https://pub.dev/packages/very_good_analysis):** Reglas de linting estrictas para asegurar código de alta calidad.

---

## 📂 Arquitectura del Proyecto

El proyecto se divide en módulos (`lib/pokemon_cards`) siguiendo los principios de Clean Architecture:

- **`domain/`**: Entidades y contratos (interfaces) de repositorios. Es la capa central sin dependencias externas.
- **`data/`**: Modelos de datos (DTOs) e implementaciones de repositorios. Se encarga de las llamadas a la red (API de Pokémon TCG).
- **`bloc/`**: Lógica de negocio (Estados y Eventos) que reacciona a los datos provenientes del repositorio de dominio.
- **`view/` y `widgets/`**: Interfaz de usuario pura. Consumen el estado y envían los eventos de los usuarios hacia el BLoC correspondiente.

---

## 🚀 Instalación y Uso (Getting Started)

El proyecto contiene 3 *flavors* (entornos):

- **development** (Desarrollo)
- **staging** (Pruebas)
- **production** (Producción)

### Requisitos Previos

- Tener instalado [Flutter](https://flutter.dev/docs/get-started/install).
- Tener instalado [Very Good CLI](https://pub.dev/packages/very_good_cli). *(Opcional, pero recomendado).*

### Ejecución

Puedes usar la configuración de lanzamiento incluida en VSCode / Android Studio o usar los siguientes comandos desde la terminal:

```sh
# Entorno de Desarrollo (Development)
$ flutter run --flavor development --target lib/main_development.dart

# Entorno de Staging
$ flutter run --flavor staging --target lib/main_staging.dart

# Entorno de Producción
$ flutter run --flavor production --target lib/main_production.dart
```

_\*Pokecard Dex es compatible con iOS, Android, Web y Windows._

---

## 🧪 Pruebas (Running Tests)

Para ejecutar todas las pruebas unitarias y de widgets con el CLI, utiliza:

```sh
$ very_good test --coverage --test-randomize-ordering-seed random
```
*(Opcionalmente, puedes usar el clásico `$ flutter test --coverage` si no tienes instalado el Very Good CLI).*

Para ver el reporte de cobertura de código (*coverage*), puedes emplear [`lcov`](https://github.com/linux-test-project/lcov):

```sh
# Generar reporte HTML
$ genhtml coverage/lcov.info -o coverage/

# Abrir el reporte generado (en macOS)
$ open coverage/index.html
```

---

## 🌐 Internacionalización (Traducciones)

El proyecto usa [flutter_localizations][flutter_localizations_link] y sigue la guía oficial para internacionalización (i18n). Las cadenas se definen en la carpeta `lib/l10n/arb`.

Si agregas o modificas alguna traducción en los archivos `.arb` (por ejemplo `app_en.arb` o `app_es.arb`), para usar los últimos cambios deberás regenerar las traducciones:

```sh
$ flutter gen-l10n --arb-dir="lib/l10n/arb"
```

O si ejecutas `flutter run`, la generación de código se realizará de manera automática.

---

## 📜 Licencia

Generado bajo la Licencia [MIT](LICENSE).

[coverage_badge]: coverage_badge.svg
[flutter_localizations_link]: https://api.flutter.dev/flutter/flutter_localizations/flutter_localizations-library.html
[internationalization_link]: https://flutter.dev/docs/development/accessibility-and-localization/internationalization
[license_badge]: https://img.shields.io/badge/license-MIT-blue.svg
[license_link]: https://opensource.org/licenses/MIT
[very_good_analysis_badge]: https://img.shields.io/badge/style-very_good_analysis-B22C89.svg
[very_good_analysis_link]: https://pub.dev/packages/very_good_analysis
[very_good_cli_link]: https://github.com/VeryGoodOpenSource/very_good_cli
[flutter_badge]: https://img.shields.io/badge/Flutter-%2302569B.svg?logo=Flutter&logoColor=white
[flutter_link]: https://flutter.dev/
