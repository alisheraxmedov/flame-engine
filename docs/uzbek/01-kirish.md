# 01 — Flame Engine: Kirish

```
  ╔══════════════════════════════════════════════════════╗
  ║   FLAME ENGINE — Flutter uchun O'yin Mexanizmi       ║
  ║   "Oddiy API, kuchli imkoniyatlar"                   ║
  ╚══════════════════════════════════════════════════════╝
```

---

## Flame Nima?

**Flame** — bu Flutter platforma asosida qurilgan ochiq kodli (open-source) **2D o'yin mexanizmi (game engine)**. U Blue Fire jamoasi tomonidan yaratilgan va qo'llab-quvvatlanadi.

Flutter'ning `Canvas` API-si ustida qurilgan bo'lib, o'yin yaratish uchun zarur bo'lgan barcha asosiy qurilmalarni taqdim etadi.

```
  ┌─────────────────────────────────────────────────┐
  │                  SIZNING O'YININGIZ              │
  ├─────────────────────────────────────────────────┤
  │              FLAME ENGINE (API)                  │
  ├──────────────┬──────────────┬───────────────────┤
  │   Components │   GameLoop   │   Physics, Audio  │
  ├──────────────┴──────────────┴───────────────────┤
  │                FLUTTER SDK                       │
  ├─────────────────────────────────────────────────┤
  │            DART VIRTUAL MACHINE                  │
  ├────────────┬──────────────┬──────────────────────┤
  │  Android   │    iOS       │  Web / Desktop        │
  └────────────┴──────────────┴──────────────────────┘
```

---

## Nima Uchun Flame?

### Muammo: Flutter o'yin uchun emas...

Flutter UI ilovalar uchun mo'ljallangan. U button bosish, form to'ldirish kabi hodisalarga reaktiv javob beradi. Ammo o'yin uchun kerak bo'lgan narsalar boshqacha:

```
  UI ILOVA (Flutter standart)        O'YIN (Flame kerak)
  ────────────────────────────       ─────────────────────────────
  Foydalanuvchi bosadi → javob        Har frame (60 marta/s) yangilanadi
  Holat o'zgarganda render           Doimo render qiladi
  Widget daraxti boshqaradi          Komponent daraxti boshqaradi
  Fizika yo'q                        To'qnashuv, fizika kerak
  Animatsiya cheklangan              Sprite, skeletal animatsiya
```

### Flame Yechimi:

```
  ╔═══════════════════════════════════════════╗
  ║  1. Game Loop  — har frame update+render  ║
  ║  2. FCS        — komponentlar tizimi      ║
  ║  3. Collision  — to'qnashuv aniqlash      ║
  ║  4. Camera     — kamera boshqaruvi        ║
  ║  5. Effects    — harakatlar, effektlar    ║
  ║  6. Input      — teginish, klaviatura     ║
  ╚═══════════════════════════════════════════╝
```

---

## Flame Qayerda Ishlatiladi?

```
  ┌─────────────────────────────────────────────────────┐
  │  Ideal:                                             │
  │  ✓ 2D arcade o'yinlar (platfomer, runner)           │
  │  ✓ Puzzle o'yinlar                                  │
  │  ✓ Top-down RPG / Strategy                          │
  │  ✓ Tile-based o'yinlar                              │
  │  ✓ Prototyp va indie o'yinlar                       │
  │                                                     │
  │  Cheklangan:                                        │
  │  ~ 3D o'yinlar (flame_3d beta rejimida)             │
  │  ~ AAA darajadagi murakkab grafika                  │
  │  ~ Konsol o'yinlari                                 │
  └─────────────────────────────────────────────────────┘
```

---

## Asosiy Xususiyatlar

### 1. Game Loop
```
  ┌─────────────────────────────────────────────────┐
  │  Har bir frame (60 marta sekundiga):             │
  │                                                  │
  │    ┌──────┐     ┌────────┐     ┌──────────┐     │
  │    │UPDATE│────►│ RENDER │────►│ EKRANGA  │     │
  │    │ (dt) │     │        │     │ CHIQARISH│     │
  │    └──────┘     └────────┘     └──────────┘     │
  │         ▲                                        │
  │         └──────────── (keyingi frame) ───────────┘
  └─────────────────────────────────────────────────┘
```

### 2. Komponentlar Tizimi (FCS)
```
  FlameGame
  ├── PositionComponent (x, y, o'lcham, burchak)
  │   ├── SpriteComponent       (rasm)
  │   ├── SpriteAnimationComponent (animatsiya)
  │   ├── TextComponent         (matn)
  │   └── ShapeComponent        (geometrik shakllar)
  ├── CameraComponent (kamera)
  └── World (o'yin dunyosi)
```

### 3. Effektlar
```
  Effektlar nima qiladi?
  ┌──────────────────────────────────────────────────┐
  │  MoveEffect     — komponentni harakatlantiradi   │
  │  ScaleEffect    — o'lchamini o'zgartiradi        │
  │  RotateEffect   — aylantiradi                    │
  │  OpacityEffect  — shaffofligini o'zgartiradi     │
  │  ColorEffect    — rangini o'zgartiradi           │
  │  SequenceEffect — bir nechta effektni ketma-ket  │
  └──────────────────────────────────────────────────┘
```

### 4. Kolliziya Aniqlash
```
  Hitbox turlari:
  ┌────────────────────────────────────────────────┐
  │                                                │
  │  ◯ CircleHitbox     □ RectangleHitbox          │
  │                     △ PolygonHitbox             │
  │                                                │
  │  Ikki hitbox bir-biriga tegsa → onCollision()  │
  └────────────────────────────────────────────────┘
```

---

## Flame Ekotizimi

```
  ┌─────────────────────────────────────────────────────────────────┐
  │                        FLAME EKOTIZIMI                          │
  ├──────────────────────┬──────────────────────────────────────────┤
  │  YADRO (CORE)        │  BRIDGE PAKETLAR                         │
  │  ─────────────────── │  ───────────────────────────────────────  │
  │  flame               │  flame_audio    — ovoz                   │
  │  flame_test          │  flame_forge2d  — fizika (Box2D)          │
  │  flame_lint          │  flame_tiled    — tile map editor         │
  │                      │  flame_bloc     — holat boshqaruvi        │
  │                      │  flame_rive     — interaktiv animatsiya   │
  │                      │  flame_svg      — SVG rasm                │
  │                      │  flame_lottie   — Lottie animatsiya       │
  │                      │  flame_jenny    — dialog tizimi           │
  │                      │  flame_3d       — 3D (beta)               │
  └──────────────────────┴──────────────────────────────────────────┘
```

---

## O'rnatish

`pubspec.yaml` faylga qo'shing:

```yaml
dependencies:
  flame: ^1.x.x
```

Keyin:
```bash
flutter pub get
```

---

## Eng Oddiy Misol

```dart
// 1. O'yin klassi yarating
class MyGame extends FlameGame {
  @override
  Future<void> onLoad() async {
    // Komponent qo'shing
    add(SpriteComponent(
      sprite: await loadSprite('player.png'),
      position: Vector2(100, 100),
      size: Vector2(64, 64),
    ));
  }
}

// 2. Flutter widgetida ishga tushiring
GameWidget(game: MyGame())
```

---

## Qo'shimcha Manbalar

- Rasmiy sayt: `https://flame-engine.org`
- Hujjatlar: `https://docs.flame-engine.org`
- Misollar: `https://examples.flame-engine.org`
- Discord: `https://discord.gg/5unKpdQD78`

---

**Keyingi bo'lim:** [02 — Arxitektura va Loyiha Tuzilmasi](02-arxitektura.md)
