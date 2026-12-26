# Kotlin + Compose Android

## Language and async
- Null safety is a design tool: model absence explicitly, justify every `!!`, prefer sealed result/UI states over nullable flag soup.
- Structured concurrency only: no GlobalScope, lifecycle-scoped collection, cancellation that actually propagates.
- No I/O or heavy work on the main thread; domain layer stays framework-free and testable.

## Compose state
- Hoist state, unidirectional data flow, single source of truth per screen.
- Stable types and keys for lazy lists; lambdas and collections that change identity every frame cause recomposition storms.
- Side effects in the right handler (LaunchedEffect/DisposableEffect), never during composition.

## Performance proof
- Profile with Layout Inspector recomposition counts before optimizing by feel.
- Tab lag and CPU/RAM claims are proven on a real device with the release build, including upgrade-with-stale-cache, before calling them fixed.
- Freeze a working connection/background path; cosmetic changes re-test every mode they could touch.
