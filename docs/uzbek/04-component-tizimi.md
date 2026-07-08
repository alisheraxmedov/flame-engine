# 04 — Komponentlar Tizimi (FCS)

```
  ╔══════════════════════════════════════════════════════╗
  ║        FLAME COMPONENT SYSTEM (FCS)                  ║
  ║     "Hamma narsa komponent"                          ║
  ╚══════════════════════════════════════════════════════╝
```

---

## FCS Nima?

Flame Component System (FCS) — bu o'yin ichidagi **barcha ob'ektlarni** kichik, mustaqil "komponentlar" sifatida tashkil qilish usuli.

```
  UNITY da         →    GameObject + Components
  FLUTTER da       →    Widget daraxti
  FLAME da         →    Component daraxti (FCS)

  Farq: Flame komponentlari ham mantiq (logic),
        ham ko'rinish (render) boshqaradi.
```

---

## Komponent Daraxti

```
  FlameGame (ildiz)
  ├── CameraComponent
  │   ├── Viewport
  │   └── Viewfinder
  ├── World
  │   ├── PlayerComponent
  │   │   ├── SpriteComponent    (rasm)
  │   │   ├── CircleHitbox       (to'qnashuv zonasi)
  │   │   └── MoveEffect         (harakat effekti)
  │   ├── EnemyComponent
  │   │   └── SpriteAnimationComponent
  │   └── TiledMapComponent      (xarita)
  └── HudComponent               (interfeys)
      ├── TextComponent          (ball)
      └── SpriteComponent        (can ko'rsatkichi)
```

---

## `Component` — Asosiy Klass

Barcha komponentlar `Component` klassidan meros oladi:

```dart
class Component {
  // ═══ HAYOT SIKLI METODLARI ═══
  
  Future<void> onLoad()  // birinchi marta yuklanganda
  void onMount()         // ota-komponentga qo'shilganda
  void onRemove()        // olib tashlanganda
  
  // ═══ TSIKL METODLARI ═══
  
  void update(double dt) // har frame mantiq
  void render(Canvas c)  // har frame chizish
  
  // ═══ BOLALAR BOSHQARUVI ═══
  
  void add(Component c)          // bola qo'shish
  void addAll(List<Component>)   // ko'p bola qo'shish
  void remove(Component c)       // bola o'chirish
  
  // ═══ XUSUSIYATLAR ═══
  
  int priority  // chizish tartibi (katta = ustda)
  bool isMounted
  bool isLoaded
}
```

---

## Komponent Hayot Sikli

```
  ┌─────────────────────────────────────────────────────────────────┐
  │                    KOMPONENT HAYOT SIKLI                        │
  │                                                                 │
  │    add(komponent)                                               │
  │         │                                                       │
  │         ▼                                                       │
  │    ┌─────────┐                                                  │
  │    │ INITIAL │  ← yangi yaratilgan holat                        │
  │    └─────────┘                                                  │
  │         │                                                       │
  │         ▼                                                       │
  │    ┌─────────┐                                                  │
  │    │ LOADING │  ← onLoad() ishlayapti (async bo'lishi mumkin)   │
  │    └─────────┘                                                  │
  │         │                                                       │
  │         ▼                                                       │
  │    ┌──────────┐                                                 │
  │    │  LOADED  │  ← onLoad() tugadi                              │
  │    └──────────┘                                                 │
  │         │                                                       │
  │         ▼                                                       │
  │    ┌───────────┐                                                │
  │    │  MOUNTED  │  ← onMount() chaqirildi, update/render boshl. │
  │    └───────────┘                                                │
  │         │              │                                        │
  │         │         (har frame)                                   │
  │         │    ┌─────────▼──────────┐                            │
  │         │    │ update(dt)         │                            │
  │         │    │ render(canvas)     │                            │
  │         │    └────────────────────┘                            │
  │         │                                                       │
  │         ▼ (remove() chaqirilganda)                             │
  │    ┌───────────┐                                                │
  │    │  REMOVED  │  ← onRemove() chaqirildi                      │
  │    └───────────┘                                                │
  └─────────────────────────────────────────────────────────────────┘

  Eslatma: onLoad() FAQAT BIR MARTA. onMount()/onRemove() qayta-qayta.
```

---

## `PositionComponent`

Ko'pchilik komponentlar `PositionComponent`-dan meros oladi:

```
  Component
  └── PositionComponent
      ├── position (Vector2: x, y)
      ├── size     (Vector2: kenglik, balandlik)
      ├── scale    (Vector2: kattalashtirish)
      ├── angle    (double: burchak, radianда)
      └── anchor   (Anchor: tortishish nuqtasi)
```

```dart
class PlayerComponent extends PositionComponent {
  PlayerComponent() : super(
    position: Vector2(100, 200),  // x=100, y=200
    size: Vector2(64, 64),         // 64x64 piksel
    anchor: Anchor.center,         // markaz bo'yicha
  );

  @override
  void update(double dt) {
    // x o'qida 200 piksel/soniya harakatlanish
    position.x += 200 * dt;
  }
}
```

---

## Tayyor Komponentlar

### 1. SpriteComponent — Rasm Ko'rsatish
```
  ┌──────────────────────────────────────────────────┐
  │  SpriteComponent                                 │
  │  ┌──────────────┐                                │
  │  │   [RASM]     │  ← sprite (bir kadr)           │
  │  └──────────────┘                                │
  │  position: Vector2(x, y)                         │
  │  size: Vector2(w, h)                             │
  └──────────────────────────────────────────────────┘
```

```dart
final sprite = await game.loadSprite('player.png');
add(SpriteComponent(
  sprite: sprite,
  position: Vector2(100, 100),
  size: Vector2(64, 64),
));
```

### 2. SpriteAnimationComponent — Animatsiya
```
  ┌──────────────────────────────────────────────────┐
  │  SpriteAnimationComponent                        │
  │  ┌────┐ ┌────┐ ┌────┐ ┌────┐                    │
  │  │ 1  │►│ 2  │►│ 3  │►│ 4  │► (qayta)           │
  │  └────┘ └────┘ └────┘ └────┘                    │
  │  stepTime: 0.1 soniya (har kadr vaqti)           │
  └──────────────────────────────────────────────────┘
```

```dart
final animation = await game.loadSpriteAnimation(
  'player_run.png',
  SpriteAnimationData.sequenced(
    amount: 8,      // 8 ta kadr
    stepTime: 0.1,  // har kadr 0.1 soniya
    textureSize: Vector2(64, 64),
  ),
);
add(SpriteAnimationComponent(animation: animation));
```

### 3. TextComponent — Matn
```dart
add(TextComponent(
  text: 'Ball: 0',
  position: Vector2(10, 10),
  textRenderer: TextPaint(
    style: TextStyle(fontSize: 24, color: Colors.white),
  ),
));
```

### 4. ShapeComponent — Geometrik Shakllar
```
  CircleComponent   → doira
  RectangleComponent → to'rtburchak
  PolygonComponent  → ko'pburchak
```

### 5. SpriteGroupComponent — Guruh Sprite
```
  Bir nechta sprite, faqat birini ko'rsatadi:
  
  states: {
    'idle':   idleSprite,
    'run':    runSprite,
    'attack': attackSprite,
  }
  current = 'run'  → faqat runSprite ko'rinadi
```

---

## Mixins — Qo'shimcha Imkoniyatlar

Komponentlarga mixin qo'shish orqali qo'shimcha funksional beriladi:

```
  ┌────────────────────────────────────────────────────────────┐
  │  ASOSIY MIXINLAR                                           │
  │                                                            │
  │  HasCollisionDetection ← to'qnashuv bilan ishlash          │
  │  GestureHitboxes       ← teginish hodisalari               │
  │  KeyboardHandler       ← klaviatura hodisalari             │
  │  HasPaint              ← Paint ob'ektini boshqarish        │
  │  HasAncestor<T>        ← ota-komponentga murojaat          │
  │  HasWorld              ← World'ga murojaat                 │
  │  HasGameRef<T>         ← FlameGame'ga murojaat             │
  │  HasVisibility         ← ko'rish/yashirish                 │
  │  HasTimeScale          ← vaqt tezligi                      │
  └────────────────────────────────────────────────────────────┘
```

```dart
class Player extends PositionComponent
    with HasCollisionDetection, KeyboardHandler {

  @override
  bool onKeyEvent(KeyEvent event, Set<LogicalKeyboardKey> keysPressed) {
    if (keysPressed.contains(LogicalKeyboardKey.arrowRight)) {
      position.x += 5;
    }
    return true;
  }
}
```

---

## Priority — Chizish Tartibi

```
  Kichik priority → ertaroq chiziladi (orqada)
  Katta priority  → keyin chiziladi (oldida)

  ┌──────────────────────────────────────────────────┐
  │                    EKRAN                         │
  │  ┌────────────────────────────────────────────┐  │
  │  │ Background (priority: 0)                   │  │
  │  │   ┌──────────────────────────────────┐    │  │
  │  │   │ Tiles (priority: 1)              │    │  │
  │  │   │   ┌─────────────────────────┐   │    │  │
  │  │   │   │ Player (priority: 2)    │   │    │  │
  │  │   │   └─────────────────────────┘   │    │  │
  │  │   └──────────────────────────────────┘    │  │
  │  └────────────────────────────────────────────┘  │
  └──────────────────────────────────────────────────┘
```

---

## SpawnComponent — Avto Yaratish

```dart
// Har 2 soniyada dushman yaratish:
add(SpawnComponent(
  factory: (i) => EnemyComponent(),
  period: 2.0,
  area: Rectangle.fromLTWH(0, 0, 800, 600),
));
```

---

## ComponentPool — Qayta Ishlatish

Ko'p komponent yaratish/o'chirish sekin. Pool ularni saqlaydi:

```
  ┌──────────────────────────────────────────────────┐
  │  ComponentPool                                   │
  │                                                  │
  │  Pool:  [o'chirilgan] [o'chirilgan] [o'chirilgan] │
  │                                                  │
  │  Kerak bo'lganda:  pool dan olish (tez)          │
  │  Kerak bo'lmasa:   pool ga qaytarish (saqlanadi) │
  │                                                  │
  │  VS yangi yaratish:                              │
  │  new EnemyComponent() → sekin (GC yuklanadi)     │
  └──────────────────────────────────────────────────┘
```

---

## Qo'llanma: O'zingizning Komponentingiz

```dart
// Minimal komponent:
class MyComponent extends PositionComponent {

  @override
  Future<void> onLoad() async {
    // Resurslarni yuklash (bir marta)
    super.onLoad();
  }

  @override
  void update(double dt) {
    // Har frame mantiq
    position.x += speed * dt;
  }

  @override
  void render(Canvas canvas) {
    // Har frame chizish
    canvas.drawCircle(Offset.zero, 20, Paint()..color = Colors.red);
  }
}
```

---

**Oldingi:** [03 — Game Loop](03-game-loop.md)
**Keyingi:** [05 — Kamera va Dunyo](05-kamera-dunyo.md)
