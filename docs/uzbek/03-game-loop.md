# 03 — O'yin Sikli (Game Loop)

```
  ╔══════════════════════════════════════════════════════╗
  ║              GAME LOOP — O'YIN YURAGI                ║
  ║     "Har soniyada 60 marta yurak uradi"              ║
  ╚══════════════════════════════════════════════════════╝
```

---

## Game Loop Nima?

O'yin sikli — bu o'yin ishlayotgan paytda **to'xtovsiz aylanadigan tsikl**. Har bir "tur" (frame) ikkita bosqichdan iborat:

```
  ┌──────────────────────────────────────────────────────────────┐
  │                    GAME LOOP                                 │
  │                                                              │
  │   ┌──────────────────────────────────────────────────────┐  │
  │   │                                                      │  │
  │   │   ┌─────────────┐          ┌──────────────────────┐  │  │
  │   │   │             │          │                      │  │  │
  │   │   │   UPDATE    │─────────►│      RENDER          │  │  │
  │   │   │  (dt: 16ms) │          │   (ekranga chizish)  │  │  │
  │   │   │             │          │                      │  │  │
  │   │   └─────────────┘          └──────────────────────┘  │  │
  │   │          ▲                                            │  │
  │   │          └───────────────────────────────────────────┘  │
  │   │                  (keyingi frame)                         │
  │   └──────────────────────────────────────────────────────┘  │
  │                                                              │
  │   60 FPS = har 16.6 millisekund bir tsikl                    │
  └──────────────────────────────────────────────────────────────┘
```

---

## `dt` — Delta Time Nima?

`dt` (delta time) — oxirgi frame bilan joriy frame orasidagi vaqt farqi (soniyada).

```
  60 FPS da:  dt ≈ 0.0166 soniya (16.6 ms)
  30 FPS da:  dt ≈ 0.0333 soniya (33.3 ms)

  NIMA UCHUN DT KERAK?

  dt siz    → tezlik FPS ga bog'liq:
              ┌──────────────────────────────────┐
              │ 60 FPS: pozitsiya += 10 (tez)    │
              │ 30 FPS: pozitsiya += 10 (sekin)  │
              └──────────────────────────────────┘

  dt bilan  → tezlik FPS dan mustaqil:
              ┌──────────────────────────────────┐
              │ 60 FPS: pozitsiya += 600 * 0.016 │
              │ 30 FPS: pozitsiya += 600 * 0.033 │
              │ Ikkalasida ham = 10 piksel/frame  │
              └──────────────────────────────────┘

  FORMULYA: harakat = tezlik * dt
```

---

## Flame da Game Loop Arxitekturasi

```
  FlameGame
  └── GameLoop
      └── GameLoopCallback
              │
              ▼
      Flutter SchedulerBinding
      (Flutter o'zi har frame ishga tushiradi)
              │
              ▼
      FlameGame.update(dt)
              │
         ┌────┴─────────────┐
         ▼                  ▼
  CameraComponent.update  World.update
         │                  │
         ▼                  ▼
  (viewport, viewfinder)  Player.update
                          Enemy.update
                          ...
```

---

## `Game` Interfeysi

```dart
// Eng past daraja — faqat ikki metod talab qilinadi:
abstract mixin class Game {

  // O'yin holatini yangilash (har frame)
  void update(double dt);

  // Ekranga chizish (har frame)
  void render(Canvas canvas);
}
```

---

## `FlameGame` — Tayyor Yechim

`FlameGame` — bu `Game` ni to'liq implementatsiya qilgan, 
komponent daraxti bilan ishlash uchun asosiy klass:

```
  Game (mixin, abstract)
  └── FlameGame (klass, to'liq implementatsiya)
      │
      ├── images      — rasm keshi
      ├── assets      — resurs keshi  
      ├── camera      — CameraComponent
      ├── world       — World (komponent)
      ├── overlays    — Flutter widget overlay
      └── children    — komponent daraxti
```

```dart
// Oddiy foydalanish:
class MyGame extends FlameGame {
  @override
  Future<void> onLoad() async {
    // O'yin yuklanganda bir marta chaqiriladi
    final player = PlayerComponent();
    world.add(player);  // dunyoga qo'shish
  }
}
```

---

## Hayot Sikli: FlameGame

```
  ┌──────────────────────────────────────────────────────────────┐
  │                  FlameGame HAYOT SIKLI                       │
  │                                                              │
  │   GameWidget yaratildi                                       │
  │          │                                                   │
  │          ▼                                                   │
  │   FlameGame.onGameResize(size)    ← Flutter widget o'lchami  │
  │          │                                                   │
  │          ▼                                                   │
  │   FlameGame.onLoad()              ← bir marta, async         │
  │          │                                                   │
  │          ▼                                                   │
  │   ┌──────────────────────────────────┐                       │
  │   │  TSIKL (har frame):              │                       │
  │   │  FlameGame.update(dt)            │                       │
  │   │  FlameGame.render(canvas)        │                       │
  │   └──────────────────────────────────┘                       │
  │          │                                                   │
  │          ▼                                                   │
  │   FlameGame.onRemove()            ← o'yin yopilganda         │
  └──────────────────────────────────────────────────────────────┘
```

---

## Flutter bilan Integratsiya

Flame o'yini Flutter ilovasiga `GameWidget` orqali ulanadi:

```dart
// Flutter ilovasida:
class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: GameWidget(
        game: MyGame(),
        // Qo'shimcha:
        overlayBuilderMap: {
          'pause_menu': (context, game) => PauseMenuWidget(),
        },
        loadingBuilder: (context) => LoadingScreen(),
        errorBuilder: (context, error) => ErrorScreen(error),
      ),
    );
  }
}
```

```
  Flutter Widget Daraxti       Flame Komponent Daraxti
  ─────────────────────        ───────────────────────
  MaterialApp                  FlameGame
  └── GameWidget        ──►    ├── CameraComponent
      (ko'prik)                └── World
                                   ├── Player
                                   └── ...
```

---

## FPS va Unumdorlik

```
  ┌──────────────────────────────────────────────────────────────┐
  │  FPS MONITORI                                                │
  │                                                              │
  │  FpsComponent   — FPS ni ekranda ko'rsatuvchi komponent      │
  │  FpsTextComponent — matn sifatida FPS                        │
  │                                                              │
  │  Foydalanish:                                                │
  │  add(FpsTextComponent(position: Vector2(10, 10)));           │
  │                                                              │
  │  Ekranda ko'rinadi:  "FPS: 60.0"                            │
  └──────────────────────────────────────────────────────────────┘
```

---

## O'yin Holatlari: Pause va Resume

```dart
class MyGame extends FlameGame {
  void pauseGame() {
    pauseEngine();   // game loop to'xtatiladi
  }

  void resumeGame() {
    resumeEngine();  // game loop davom etadi
  }
}
```

```
  NORMAL:    ──► update ──► render ──► update ──► render ──►
  PAUSE:     ──► update ──► render ──► (PAUZA) ──────────────
  RESUME:    ──────────────────────────────────► update ──►
```

---

## Time Scale (Vaqt Tezligi)

```dart
// O'yin tezligini o'zgartirish:
game.timeScale = 0.5;  // ikki marta sekin (slow motion)
game.timeScale = 2.0;  // ikki marta tez
game.timeScale = 1.0;  // normal (default)
```

```
  Normal:     ────────────────────────────────►
              1x tezlik

  Slow (0.5): ────────────────────────────────►
              0.5x tezlik (sekinlashgan)

  Fast (2.0): ────────────────────────────────►
              2x tezlik (tezlashgan)
```

---

## O'yin Ichida Overlay (Flutter Widget)

```
  ┌─────────────────────────────────────────────────┐
  │  EKRAN                                          │
  │  ┌─────────────────────────────────────────┐   │
  │  │  Flame o'yin (Canvas)                   │   │
  │  │                                         │   │
  │  │  [dushman]    [o'yinchi]                │   │
  │  │                                         │   │
  │  │  ┌───────────────────────────────────┐  │   │
  │  │  │  Flutter Overlay Widget           │  │   │
  │  │  │  (masalan: Pause Menu)            │  │   │
  │  │  │  [Davom etish]  [Chiqish]         │  │   │
  │  │  └───────────────────────────────────┘  │   │
  │  └─────────────────────────────────────────┘   │
  └─────────────────────────────────────────────────┘
```

```dart
// Overlay ko'rsatish:
game.overlays.add('pause_menu');

// Overlay yashirish:
game.overlays.remove('pause_menu');
```

---

**Oldingi:** [02 — Arxitektura](02-arxitektura.md)
**Keyingi:** [04 — Komponentlar Tizimi](04-component-tizimi.md)
