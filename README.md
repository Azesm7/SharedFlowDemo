# SharedFlowDemo — лабораторная работа №6 «SharedFlow»

Учебное приложение, демонстрирующее `SharedFlow` во `ViewModel`, сбор значений в `LazyColumn` и корректную приостановку сбора в фоновом режиме с помощью `repeatOnLifecycle`.

## Задание

1. Создать проект **SharedFlowDemo** (`com.example.sharedflowdemo`, минимальный API 27).
2. Объявить `SharedFlow` в `ViewModel` и запустить генерацию целых чисел каждые 2 секунды.
3. Собирать значения потока в главной активности и отображать их в `LazyColumn`.
4. Проверить поведение при повороте экрана и в фоновом режиме.
5. С помощью `repeatOnLifecycle` останавливать сбор, когда приложение уходит в фон, и возобновлять при возврате.

## Что реализовано

- **`DemoViewModel`**:
  - `MutableSharedFlow<Int>` с публичным `SharedFlow<Int>` только для чтения (`asSharedFlow()`);
  - запуск генерации в `viewModelScope`: цикл `for (i in 1..1000)` с задержкой 2 секунды, логированием `Emitting $i` и вызовом `_sharedFlow.emit(i)`.
- **`MainActivity`**:
  - `ScreenSetup` создаёт `DemoViewModel` через `viewModel()` и передаёт `sharedFlow` в `MainScreen`;
  - `MainScreen` хранит `messages = mutableStateListOf<Int>()` и выводит их в `LazyColumn` строками `Collected Value = N`;
  - сбор запускается в `LaunchedEffect` внутри `lifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED)` и логирует `Collecting $value`.
- **Поворот экрана**: `ViewModel` переживает пересоздание активности, поэтому поток продолжает работу без сброса.
- **Фоновый режим**: при переходе в фон корутина сбора отменяется (в Logcat видны только `Emitting`), при возврате в передний план сбор возобновляется с очередного нового значения.
- **Зависимости**: добавлены `lifecycle-viewmodel-compose`, `lifecycle-runtime-compose`, `lifecycle-viewmodel-ktx`; версия `lifecycleRuntimeKtx` обновлена до `2.9.4`.

## Структура

- `app/src/main/java/com/example/sharedflowdemo/DemoViewModel.kt` — источник потока.
- `app/src/main/java/com/example/sharedflowdemo/MainActivity.kt` — экран и сбор данных.
- `app/src/main/java/com/example/sharedflowdemo/ui/theme/` — тема приложения.

## Как проверить

1. Запустить приложение на эмуляторе или устройстве.
2. В Logcat отфильтровать `System.out` и убедиться, что каждые 2 секунды появляются пары `Emitting N` / `Collecting N`, а значения появляются в списке.
3. Повернуть устройство — список продолжает пополняться.
4. Нажать Home (приложение в фоне) — в Logcat продолжают появляться только `Emitting N`; `Collecting N` пропадает. Вернуться в приложение — сбор возобновляется.

## Технологии

Kotlin 2.2.10, Jetpack Compose (BOM 2026.02.01), Material 3, Kotlin Coroutines / Flow, Lifecycle 2.9.4, Gradle 9.6.0, AGP 9.4.1, `compileSdk = 37`, `minSdk = 27`.

Сборка:

```bash
./gradlew assembleDebug
```

## История коммитов

- `Start project` — стартовый шаблон Empty Activity.
- `Добавлены зависимости ViewModel и lifecycle для Compose` — версии и библиотеки.
- `Создан DemoViewModel с SharedFlow` — поток и запуск генерации.
- `Реализован сбор значений SharedFlow в LazyColumn` — `ScreenSetup` и `MainScreen`.
- `Добавлены диагностические сообщения Emitting/Collecting в Logcat` — отладочный вывод.
- `Добавлен repeatOnLifecycle...` — остановка сбора в фоне.
- `Обновлён README` — документация.
