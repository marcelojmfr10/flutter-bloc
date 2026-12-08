# flutter_bloc

Ejemplos de Cubit y Bloc: tema, invitados, Pokémon, geolocalización y composición de blocs.

## Stack

- Flutter
- Dart SDK ^3.13.5
- Bloc 9.1.1
- go_router 18.1.4
- Dio 5.11.1
- get_it 9.3.0

## Arquitectura

- `get_it` como service locator; `MultiBlocProvider` en `main.dart`.

### Estructura

| Ruta | Contenido |
|---|---|
| `lib/presentation/blocs/` | Cubits/Blocs numerados + `service_locator.dart` |
| `lib/presentation/screens/` | Pantalla por ejemplo |
| `lib/config/ · lib/domain/` | Router, tema, helpers, entidad |

## Puesta en marcha

```bash
flutter pub get
flutter run
```

## Scripts

| Comando | Uso |
|---|---|
| `flutter pub get` | Instalar dependencias |
| `flutter run` | Ejecutar |
| `flutter analyze` | Lint |
| `dart format .` | Formato |
| `flutter build apk` | Build Android |

## Notas

- Geolocalización requiere permisos nativos.
