# 06 — Effektlar va Zarrachalar

```
  ╔══════════════════════════════════════════════════════╗
  ║         EFFECTS, PARTICLES — JONLANISH TIZIMI        ║
  ║     "Statik ob'ektni harakatga keltirish"            ║
  ╚══════════════════════════════════════════════════════╝
```

---

## Effektlar Nima?

Effektlar — komponentning xususiyatlarini (pozitsiya, o'lcham, shaffoflik, rang) **avtomatik o'zgartiruvchi** maxsus komponentlar.

```
  Effektsiz:                    Effekt bilan:
  ─────────────────             ────────────────────────────────
  player.position.x = 500;     player.add(
  // birdan o'tib ketadi          MoveToEffect(
                                    Vector2(500, 300),
                                    EffectController(duration: 1.0),
                                  ),
                                );
                                // 1 soniya davomida silliq harakat
```

---

## Effect Turlari

```
  ┌──────────────────────────────────────────────────────────────┐
  │                    EFFECT KUTUBXONASI                        │
  │                                                              │
  │  HARAKAT EFFEKTLARI          VIZUAL EFFEKTLAR               │
  │  ─────────────────────       ──────────────────────          │
  │  MoveEffect     ─► harakat   OpacityEffect  ─► shaffoflik   │
  │  MoveToEffect   ─► manzilga  ColorEffect    ─► rang          │
  │  MoveByEffect   ─► farq bilan HueEffect     ─► rang toni    │
  │  MoveAlongPath  ─► yo'l bo'y  GlowEffect    ─► porlash      │
  │                                                              │
  │  O'LCHAM EFFEKTLARI          BOSHQA EFFEKTLAR               │
  │  ─────────────────────       ──────────────────────          │
  │  ScaleEffect    ─► o'lcham   AnchorEffect  ─► tayanch nuqta │
  │  SizeEffect     ─► hajm      RemoveEffect  ─► o'chirish     │
  │                                                              │
  │  AYLANTIRISH                 MURAKKAB EFFEKTLAR             │
  │  ─────────────────────       ──────────────────────          │
  │  RotateEffect   ─► aylantir  SequenceEffect ─► ketma-ket    │
  │  RotateAroundEffect          CombinedEffect ─► bir vaqtda   │
  │                                                              │
  └──────────────────────────────────────────────────────────────┘
```

---

## EffectController — Vaqt Boshqaruvchi

Har bir effekt `EffectController` bilan vaqt va harakat turini boshqaradi:

```
  EffectController
  ├── duration       ← qancha vaqt davom etadi?
  ├── curve          ← qanday tezlik o'zgaradi?
  ├── infinite       ← abadiy takrorlansinmi?
  ├── repeatCount    ← necha marta takrorlansin?
  ├── reversing      ─ oldinga-orqaga?
  └── startDelay     ← boshlanishdan oldin kutish

  Krivaya (Curve) turlari:
  ┌──────────────────────────────────────────────────────────┐
  │                                                          │
  │  Linear:    ──────────────────────────────────►          │
  │             (bir tekis)                                  │
  │                                                          │
  │  EaseIn:    ─────────────────────────────────╮►          │
  │             (sekin boshlab, tez tugaydi)      │          │
  │                                                          │
  │  EaseOut:   ╭────────────────────────────────►          │
  │             (tez boshlab, sekin tugaydi)                 │
  │                                                          │
  │  EaseInOut: ╭───────────────────────────────╮►          │
  │             (sekin, keyin tez, keyin sekin)             │
  │                                                          │
  │  Bounce:    ─────────────────────────────────╮╭►        │
  │             (to'pday sakraydi)               ││          │
  └──────────────────────────────────────────────────────────┘
```

---

## Effekt Misollari

### MoveToEffect — Manzilga Harakat
```dart
// 2 soniyada (500, 300) ga silliq harakat
component.add(
  MoveToEffect(
    Vector2(500, 300),
    EffectController(duration: 2.0, curve: Curves.easeInOut),
  ),
);
```

### ScaleEffect — Ulg'ayish/Kichrayish
```dart
// "Urg'u" effekti: kattalashib, qaytadi
component.add(
  ScaleEffect.by(
    Vector2.all(1.5),  // 1.5x kattalashish
    EffectController(
      duration: 0.3,
      reversing: true,  // qaytib keladi
    ),
  ),
);
```

### OpacityEffect — Ko'rinib-Ko'rinmaslik
```dart
// Yonib-o'chish (blink) effekti
component.add(
  OpacityEffect.fadeOut(
    EffectController(duration: 1.0, infinite: true, reversing: true),
  ),
);
```

### SequenceEffect — Ketma-ket Effektlar
```dart
// Birinchi harakat, keyin kichrayish, keyin g'oyib bo'lish
component.add(
  SequenceEffect([
    MoveByEffect(Vector2(0, -100), EffectController(duration: 0.5)),
    ScaleEffect.to(Vector2.all(0), EffectController(duration: 0.3)),
    RemoveEffect(),
  ]),
);
```

### MoveAlongPath — Yo'l Bo'ylab Harakat
```dart
// Bezier yo'li bo'ylab harakat
component.add(
  MoveAlongPathEffect(
    Path()
      ..moveTo(0, 0)
      ..quadraticBezierTo(200, -150, 400, 0),
    EffectController(duration: 2.0),
  ),
);
```

---

## Zarrachalar (Particles)

Zarrachalar — ko'p sonli kichik elementlarni samarali boshqaruvchi tizim.

```
  Ishlatish holatlari:
  ┌──────────────────────────────────────────────────────────┐
  │  • Portlash effekti    (to'p yoki dushman o'ldi)         │
  │  • Qor, yomg'ir, tutun (atrof-muhit effektlari)          │
  │  • Yulduzlar, confetti (muvaffaqiyat effekti)            │
  │  • Olov, suv, elektr   (elementar effektlar)             │
  └──────────────────────────────────────────────────────────┘
```

### Zarracha Turlari
```
  Particle                ← asosiy klass
  ├── CircleParticle      ← doira zarracha
  ├── SpriteParticle      ← rasm zarracha
  ├── AnimatingParticle   ← animatsiyali zarracha
  ├── ComposedParticle    ← bir nechta birgalikda
  ├── TranslatedParticle  ← o'rin o'zgartiruvchi
  ├── ScaledParticle      ← o'lcham o'zgartiruvchi
  ├── RotatingParticle    ← aylanuvchi zarracha
  ├── MovingParticle      ← harakatlanuvchi
  ├── AcceleratedParticle ← tezlanuvchi
  ├── CurvedParticle      ← krivaya bo'ylab
  └── PaintParticle       ← rang/effekt bilan
```

---

## Zarracha Misoli: Portlash

```dart
// Portlash effekti
void explode(Vector2 position) {
  add(
    ParticleSystemComponent(
      position: position,
      particle: Particle.generate(
        count: 30,          // 30 ta zarracha
        lifespan: 1.0,      // 1 soniya yashaydi
        generator: (i) {
          final angle = (i / 30) * 2 * pi;
          final speed = 100.0 + Random().nextDouble() * 100;
          return AcceleratedParticle(
            acceleration: Vector2(0, 200),  // tortishish
            speed: Vector2(
              cos(angle) * speed,
              sin(angle) * speed,
            ),
            child: CircleParticle(
              radius: 4,
              paint: Paint()..color = Colors.orange,
            ),
          );
        },
      ),
    ),
  );
}
```

```
  Natija:
  
       *  *  *
      * \|/ *
    * -- O -- *       (portlash nuqtasidan
      * /|\ *          har tomonga tarqaladi)
       *  *  *
```

---

## SpriteAnimation — Kadr Animatsiyasi

```
  ┌──────────────────────────────────────────────────────────┐
  │  SPRITE SHEET (bir rasmda ko'p kadr)                     │
  │                                                          │
  │  ┌────┬────┬────┬────┬────┬────┬────┬────┐              │
  │  │ 1  │ 2  │ 3  │ 4  │ 5  │ 6  │ 7  │ 8  │  run.png    │
  │  └────┴────┴────┴────┴────┴────┴────┴────┘              │
  │    ▲                                                     │
  │    │ 0.1 soniya ─► keyingi kadr ─► keyingi ...          │
  └──────────────────────────────────────────────────────────┘
```

```dart
// Sprite sheet dan animatsiya:
final anim = SpriteAnimation.fromFrameData(
  spriteSheet,           // rasm
  SpriteAnimationData([
    SpriteAnimationFrameData(
      srcPosition: Vector2(0, 0),
      srcSize: Vector2(64, 64),
      stepTime: 0.1,
    ),
    // ... qolgan kadrlar
  ]),
);
```

---

## SpriteAnimationGroup — Holat Boshqarishi

```
  Harakat holati    ─► run animatsiyasi
  Turib turish      ─► idle animatsiyasi
  Sakrash           ─► jump animatsiyasi

  ┌──────────────────────────────────────────────────┐
  │  STATE: idle     → [o'yinchi turibdi]            │
  │  STATE: running  → [yugurish animatsiyasi]       │
  │  STATE: jumping  → [sakrash animatsiyasi]        │
  │                                                  │
  │  Holat o'zgarganda → animatsiya o'zgaradi         │
  └──────────────────────────────────────────────────┘
```

```dart
class Player extends SpriteAnimationGroupComponent<PlayerState> {
  @override
  Future<void> onLoad() async {
    animations = {
      PlayerState.idle: await loadAnimation('idle.png', 4, 0.2),
      PlayerState.run:  await loadAnimation('run.png', 8, 0.1),
      PlayerState.jump: await loadAnimation('jump.png', 3, 0.15),
    };
    current = PlayerState.idle;
  }
}
```

---

## Parallaks Fon

Ko'p qatlamli harakat effekti (oldingi qatlam tez, orqa qatlam sekin):

```
  ┌──────────────────────────────────────────────────────────┐
  │  PARALLAKS QATLAMLARI                                    │
  │                                                          │
  │  Qatlam 3 (yer):  ═════════════════════════════════►    │
  │                   (eng tez harakat — 1.0x)              │
  │                                                          │
  │  Qatlam 2 (tog'): ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─►        │
  │                   (o'rta tezlik — 0.5x)                  │
  │                                                          │
  │  Qatlam 1 (osmon): . . . . . . . . . . . . . .►         │
  │                   (eng sekin — 0.1x)                     │
  └──────────────────────────────────────────────────────────┘
```

```dart
add(ParallaxComponent.fromParallaxImageData([
  ParallaxImageData('bg/sky.png',    velocityMultiplier: Vector2(0.1, 0)),
  ParallaxImageData('bg/clouds.png', velocityMultiplier: Vector2(0.3, 0)),
  ParallaxImageData('bg/trees.png',  velocityMultiplier: Vector2(0.7, 0)),
  ParallaxImageData('bg/ground.png', velocityMultiplier: Vector2(1.0, 0)),
]));
```

---

**Oldingi:** [05 — Kamera va Dunyo](05-kamera-dunyo.md)
**Keyingi:** [07 — Kolliziya Aniqlash](07-kolliziya.md)
