# AGENTS.md — flutter_bloc

Ejemplos de Cubit y Bloc: tema, invitados, Pokémon, geolocalización y composición de blocs.

## Stack

- Flutter
- Dart SDK ^3.13.5
- Bloc 9.1.1
- go_router 18.1.4
- Dio 5.11.1
- get_it 9.3.0

## Comandos

| Comando | Uso |
|---|---|
| `flutter pub get` | Instalar dependencias |
| `flutter run` | Ejecutar |
| `flutter analyze` | Lint |
| `dart format .` | Formato |
| `flutter build apk` | Build Android |

## Estructura

| Ruta | Contenido |
|---|---|
| `lib/presentation/blocs/` | Cubits/Blocs numerados + `service_locator.dart` |
| `lib/presentation/screens/` | Pantalla por ejemplo |
| `lib/config/ · lib/domain/` | Router, tema, helpers, entidad |

## Arquitectura

- `get_it` como service locator; `MultiBlocProvider` en `main.dart`.

## Convenciones

- Bloc nuevo: registrar en `service_locator.dart` y proveer en `main.dart`.
- Estados con Equatable.
- `snake_case` en archivos, `PascalCase` en clases; barrel files donde existan.
- Lint con `flutter_lints` (`analysis_options.yaml`).

## Precauciones

- Geolocalización requiere permisos nativos.

Más detalle en [README.md](./README.md).
