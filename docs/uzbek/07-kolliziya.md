# 07 — Kolliziya Aniqlash (Collision Detection)

```
  ╔══════════════════════════════════════════════════════╗
  ║         COLLISION DETECTION — TO'QNASHUV TIZIMI     ║
  ║     "Ob'ektlar bir-biriga tegdimi?"                  ╚
  ╚══════════════════════════════════════════════════════╝
```

---

## Kolliziya Nima?

Kolliziya — ikki ob'ektning bir-biriga teginishini aniqlash va undan keyin kerakli harakatni bajarish.

```
  ┌──────────────────────────────────────────────────────────┐
  │  O'yin misollari:                                        │
  │                                                          │
  │  O'q + Dushman = Dushman o'ladi                          │
  │  O'yinchi + Devor = O'yinchi to'xtaydi                   │
  │  O'yinchi + Tangla = Ball oshadi                         │
  │  Koptok + Er = Koptok sakraydi                           │
  └──────────────────────────────────────────────────────────┘
```

---

## Hitbox Turlari

```
  ┌────────────────────────────────────────────────────────────┐
  │  HITBOX TURLARI                                            │
  │                                                            │
  │   CircleHitbox          RectangleHitbox    PolygonHitbox   │
  │                                                            │
  │       ╭───╮             ┌─────────┐       ┌──╮            │
  │      /     \            │         │      /    │            │
  │     │   ○   │           │    □    │     │  △  │            │
  │      \     /            │         │      \   /             │
  │       ╰───╯             └─────────┘       ╰──╯            │
  │                                                            │
  │   (doira)               (to'rtburchak)    (ko'pburchak)    │
  │                                                            │
  │   Tezroq hisoblanadi    Standart          Aniqroq, lekin   │
  │   doira shakl uchun     ko'pchilik uchun  sekinroq         │
  └────────────────────────────────────────────────────────────┘
```

---

## Asosiy Tushunchalar

```
  ┌──────────────────────────────────────────────────────────┐
  │  TUSHUNCHALAR                                            │
  │                                                          │
  │  Hitbox   — ob'ektning to'qnashuv zonasi (ko'rinmas)     │
  │                                                          │
  │  ╔═════════════════════╗                                 │
  │  ║     [SPRITE]        ║  ← ko'rinadigan rasm           │
  │  ║  ┌─────────────┐   ║                                 │
  │  ║  │  (HITBOX)   │   ║  ← ko'rinmas to'qnashuv zona   │
  │  ║  └─────────────┘   ║                                 │
  │  ╚═════════════════════╝                                 │
  │                                                          │
  │  Collider  — to'qnashuvlarni qabul qiluvchi komponent    │
  │                                                          │
  └──────────────────────────────────────────────────────────┘
```

---

## Qo'llash: Collision Detection

### 1. O'yin darajasida kolliziyani yoqish
```dart
class MyGame extends FlameGame with HasCollisionDetection {
  // HasCollisionDetection mixin qo'shildi
}
```

### 2. Komponentga Hitbox qo'shish
```dart
class Player extends PositionComponent with CollisionCallbacks {

  @override
  Future<void> onLoad() async {
    // To'rtburchak hitbox qo'shish
    add(RectangleHitbox());
    // yoki
    add(CircleHitbox());
    // yoki maxsus o'lcham bilan:
    add(RectangleHitbox(
      size: Vector2(50, 70),     // komponentdan kichikroq
      position: Vector2(7, 5),   // offset
    ));
  }

  // To'qnashganda chaqiriladi
  @override
  void onCollision(
    Set<Vector2> intersectionPoints,
    PositionComponent other,
  ) {
    if (other is Enemy) {
      takeDamage(10);
    }
    if (other is Coin) {
      collectCoin();
    }
  }

  // To'qnashuv tugaganda chaqiriladi
  @override
  void onCollisionEnd(PositionComponent other) {
    // ...
  }

  // Birinchi teginishda chaqiriladi
  @override
  void onCollisionStart(
    Set<Vector2> intersectionPoints,
    PositionComponent other,
  ) {
    // ...
  }
}
```

---

## Broadphase — Samarali Tekshirish

Ko'p ob'ekt bo'lganda har birini har biri bilan tekshirish juda sekin.
Flame "broadphase" orqali faqat yaqin ob'ektlarni tekshiradi:

```
  BEZ BROADPHASE:                  BROADPHASE BILAN:
  ────────────────────             ─────────────────────────────
  N ob'ekt = N² tekshiruv          Faqat yaqin ob'ektlar tekshir.
  100 ob'ekt = 10,000 tekshiruv    100 ob'ekt ≈ 200 tekshiruv
  (juda sekin!)                    (tez!)

  Flame broadphase turlari:
  ┌──────────────────────────────────────────────────┐
  │  QuadTreeBroadphase  ← katta xaritalar uchun    │
  │  ScreenBroadphase    ← ekrandagi ob'ektlar uchun │
  └──────────────────────────────────────────────────┘
```

---

## Geometrik Shakllar

Flame geometriya moduli:

```
  ┌─────────────────────────────────────────────────────────────┐
  │  GEOMETRIK SHAKLLAR                                         │
  │                                                             │
  │  Circle       — doira        Ray2       — nur/chiziq        │
  │  Rectangle    — to'rtburchak Line       — to'g'ri chiziq    │
  │  Polygon      — ko'pburchak  LineSegment— kesma             │
  │                                                             │
  │  KESISHISH TEKSHIRUVI:                                      │
  │  intersections(shape1, shape2)                              │
  │  → kesishish nuqtalar ro'yxati                              │
  └─────────────────────────────────────────────────────────────┘
```

### Raycasting (Nur Yuboring)
```
  ┌──────────────────────────────────────────────────────────────┐
  │  RAYCASTING — nur yuborib ob'ekt aniqlash                    │
  │                                                              │
  │  Nur manbai ──────────────────────► [ob'ekt]                 │
  │              (nurning yo'li)                                  │
  │                                                              │
  │  Ishlatish holatlari:                                        │
  │  • O'q yoki lazerni qaerga tegishini aniqlash                │
  │  • Ko'rish radiusini aniqlash (NPC uchun)                   │
  │  • Platform o'yinlarda er sirtini aniqlash                   │
  └──────────────────────────────────────────────────────────────┘
```

```dart
// Raycasting:
final ray = Ray2(
  origin: player.position,
  direction: aimDirection,
);
final result = game.collisionDetection.raycast(ray);
if (result.isNotEmpty) {
  final hitPoint = result.first.intersectionPoint;
}
```

---

## Amaliy Misol: Platfomer

```
  ┌──────────────────────────────────────────────────────────────┐
  │  PLATFOMER O'YINI UCHUN KOLLIZIYA                            │
  │                                                              │
  │       ┌────┐                                                 │
  │       │ ○  │  ← O'yinchi (RectangleHitbox)                  │
  │       └────┘                                                 │
  │           │                                                  │
  │           ▼  (pastga tushmoqda)                              │
  │  ════════════════════════  ← Platforma (RectangleHitbox)     │
  │                                                              │
  │  Kolliziya aniqlandi:                                        │
  │  • O'yinchi tezligini = 0                                    │
  │  • O'yinchi pozitsiyasini platforma ustiga qo'y              │
  │  • "yerda turibman" flagini o'rnat                           │
  └──────────────────────────────────────────────────────────────┘
```

```dart
class Platform extends PositionComponent with CollisionCallbacks {
  @override
  Future<void> onLoad() async {
    add(RectangleHitbox());
  }
}

class Player extends PositionComponent with CollisionCallbacks {
  bool isOnGround = false;

  @override
  void onCollisionStart(Set<Vector2> points, PositionComponent other) {
    if (other is Platform) {
      // Platforma ustidan kelyapmizmi?
      final contactPoint = points.first;
      if (contactPoint.y <= position.y) {
        velocity.y = 0;
        isOnGround = true;
      }
    }
  }

  @override
  void onCollisionEnd(PositionComponent other) {
    if (other is Platform) {
      isOnGround = false;
    }
  }
}
```

---

## Debug Mode

```dart
// Hitboxlarni ko'rsatish (rivojlantirishda):
class MyGame extends FlameGame with HasCollisionDetection {
  @override
  bool debugMode = true;  // hitboxlar ko'rinadi
}
```

```
  Debug rejimida ekran:
  ┌──────────────────────────────────────────────────┐
  │                                                  │
  │  ┌─────┐           ┌─────┐                       │
  │  │ [○] │           │ [□] │                       │
  │  └─────┘           └─────┘                       │
  │   (yaşil) ← ko'rinmas hitbox chegaralari          │
  │                                                  │
  │  Agar ikkisi kesishsa → qizil rangga o'tadi       │
  └──────────────────────────────────────────────────┘
```

---

## forge2d — Kuchli Fizika (Bridge Paket)

```
  Oddiy kolliziya (flame):          forge2d fizika:
  ────────────────────────          ──────────────────────────
  Faqat "teginishdimi?" tekshiradi  To'liq fizika simulatsiyasi:
  Harakat mantiqini o'zing yozasan  • Og'irlik kuchi
                                    • Sürtünüş (ishqalanish)
                                    • Elyastiklik
                                    • Ko'plab jismlar
                                    • Joint (birikma) tizimi
```

---

**Oldingi:** [06 — Effektlar](06-effektlar-zarrachalar.md)
**Keyingi:** [08 — Hodisalar va Input](08-hodisalar-input.md)
