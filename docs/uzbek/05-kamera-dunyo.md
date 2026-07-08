# 05 — Kamera va O'yin Dunyosi

```
  ╔══════════════════════════════════════════════════════╗
  ║         CAMERA, WORLD, VIEWPORT, VIEWFINDER          ║
  ║     "O'yin dunyosiga oyna"                           ║
  ╚══════════════════════════════════════════════════════╝
```

---

## Umumiy Tushuncha

```
  ┌─────────────────────────────────────────────────────────────────┐
  │                   KAMERA TIZIMI                                 │
  │                                                                 │
  │   WORLD (O'YIN DUNYOSI) — cheksiz kenglik                       │
  │   ┌────────────────────────────────────────────────────────┐    │
  │   │                                                        │    │
  │   │    [daraxt]  [uy]   [belkurak]   [tog']               │    │
  │   │                                                        │    │
  │   │         ╔═══════════════════╗                          │    │
  │   │         ║   VIEWPORT        ║                          │    │
  │   │         ║   (ekran oynasi)  ║  ← foydalanuvchi shu    │    │
  │   │         ║   [o'yinchi]      ║    ni ko'radi            │    │
  │   │         ║                   ║                          │    │
  │   │         ╚═══════════════════╝                          │    │
  │   │                                                        │    │
  │   │    [uy]   [daryo]    [qoya]   [qal'a]                  │    │
  │   └────────────────────────────────────────────────────────┘    │
  │                                                                 │
  │   Kamera = Viewport + Viewfinder                                │
  └─────────────────────────────────────────────────────────────────┘
```

---

## Tuzilma

```
  CameraComponent
  ├── Viewport          ← ekran oynasi (qanday o'lchamda?)
  │   ├── MaxViewport   (ekran to'liq hajmi)
  │   └── FixedResolutionViewport (belgilangan o'lcham, masshtab)
  │
  ├── Viewfinder        ← kamera "nigoh nuqtasi" (qayerga qaraydi?)
  │   ├── position      (dunyo koordinatasida)
  │   ├── zoom          (kattalashtirish)
  │   └── angle         (burchak)
  │
  └── World             ← kuzatilayotgan dunyo (havola)
```

---

## World — O'yin Dunyosi

`World` — bu barcha o'yin ob'ektlari joylashadigan konteyner:

```dart
class MyGame extends FlameGame {
  @override
  Future<void> onLoad() async {
    // world allaqachon FlameGame da mavjud
    world.add(PlayerComponent());
    world.add(EnemyComponent());
    world.add(TiledMapComponent());
    
    // Kamera world ni kuzatadi
    camera.world = world;
  }
}
```

```
  World koordinata tizimi:
  
       -Y (yuqori)
        │
        │
  -X ───┼─── +X
        │
        │
       +Y (pastki)
  
  (Ekran koordinatasi bilan farq qiladi!)
```

---

## CameraComponent

```dart
// Standart foydalanish (FlameGame da avtomatik yaratiladi):
camera.viewport = FixedResolutionViewport(
  resolution: Vector2(800, 600),
);

// Kamerani harakatlantirish:
camera.moveTo(Vector2(500, 300));

// Komponentni kuzatish (follow):
camera.follow(player);

// Kattalashtirish:
camera.viewfinder.zoom = 2.0;  // 2x zoom

// Chegaralar qo'shish (dunyo chegarasidan chiqmaydi):
camera.setBounds(Rectangle.fromLTWH(0, 0, 3200, 2400));
```

---

## Viewport Turlari

### MaxViewport (default)
```
  ┌─────────────────────────────────────────────────────┐
  │   Ekran o'lchami qanday bo'lsa, shunday ishlatadi  │
  │                                                    │
  │   Kichik telefon:  ┌────────┐  640x360             │
  │                    │        │                       │
  │                    └────────┘                       │
  │                                                    │
  │   Katta telefon:  ┌──────────────┐  1440x3200      │
  │                   │              │                  │
  │                   │              │                  │
  │                   └──────────────┘                  │
  └─────────────────────────────────────────────────────┘
```

### FixedResolutionViewport
```
  ┌─────────────────────────────────────────────────────┐
  │   Belgilangan o'lchamni saqlaydi, letterbox qo'shad│
  │                                                    │
  │   Belgilangan: 800x600                             │
  │                                                    │
  │   Keng ekranda:                                    │
  │   ┌───┬──────────────────────────┬───┐            │
  │   │   │   800x600 o'yin sahnas  │   │            │
  │   │   │   (pillars qora band)   │   │            │
  │   └───┴──────────────────────────┴───┘            │
  └─────────────────────────────────────────────────────┘
```

---

## Viewfinder

```
  Viewfinder = kameraning "ko'zi"
  
  position  — dunyo da qaralayotgan nuqta
  zoom      — kattalashtirish darajasi
  angle     — kamera burchagi (aylanish)
  
  ┌──────────────────────────────────────────────────┐
  │  zoom = 1.0  (normal)                            │
  │  ┌─────────────────────────────────────────┐     │
  │  │  [o'yinchi]  [dushman]                  │     │
  │  └─────────────────────────────────────────┘     │
  │                                                  │
  │  zoom = 2.0  (yaqinlashgan)                      │
  │  ┌─────────────────────────────────────────┐     │
  │  │      [O'YINCHI]                         │     │
  │  └─────────────────────────────────────────┘     │
  │                                                  │
  │  zoom = 0.5  (uzoqlashgan)                       │
  │  ┌─────────────────────────────────────────┐     │
  │  │[o]  [d]   [d]   [d]   [d]   [d]   [d]  │     │
  │  └─────────────────────────────────────────┘     │
  └──────────────────────────────────────────────────┘
```

---

## Kamera Follow (Kuzatish)

O'yinchini kuzatuvchi kamera:

```dart
// Oddiy kuzatish:
camera.follow(player);

// Chiziqli interpolatsiya bilan (silliq):
camera.follow(player, maxSpeed: 300);

// Chegaralar bilan:
camera.setBounds(
  Rectangle.fromLTWH(0, 0, mapWidth, mapHeight),
);
camera.follow(player);
```

```
  Oddiy follow:           Silliq follow (maxSpeed):
  ─────────────           ─────────────────────────
  O'yinchi harakat →      O'yinchi harakat →
  Kamera birdan jump      Kamera asta-sekin yetib keladi
  
  [o'yinchi jumps] →      [o'yinchi jumps] →
  [kamera jump]           [kamera ... slowly follows ...]
```

---

## HUD — Heads-Up Display

HUD — bu ekranda doim ko'rinadigan elementlar (ball, sog'lik, xarita).

```
  ┌──────────────────────────────────────────────────────────┐
  │  EKRAN                                                   │
  │  ┌───────────────────────────────────────────────────┐   │
  │  │♥♥♥♡♡  Ball: 1250              Mini-xarita        │   │
  │  │                                    ┌──────────┐   │   │
  │  │   O'YIN DUNYOSI                    │   [★]    │   │   │
  │  │   (kamera bilan harakatlanadi)     │          │   │   │
  │  │                                    └──────────┘   │   │
  │  │       [o'yinchi]                                  │   │
  │  └───────────────────────────────────────────────────┘   │
  └──────────────────────────────────────────────────────────┘
```

HUD elementlari kamera bilan harakat qilmaydi:

```dart
// HUD elementi qo'shish:
camera.viewport.add(
  TextComponent(
    text: 'Ball: 0',
    position: Vector2(10, 10),
  ),
);
```

---

## Koordinata Tizimlar

```
  ┌──────────────────────────────────────────────────────────┐
  │  KOORDINATA TURLARI                                      │
  │                                                          │
  │  1. EKRAN KOORDINATASI (screen coords)                   │
  │     Chap-yuqori burchak = (0, 0)                         │
  │     Pastga va o'ngga borar ekan, son ortadi              │
  │     Foydalanuvchi tegingan nuqta bu koordinatada keladi  │
  │                                                          │
  │  2. DUNYO KOORDINATASI (world coords)                    │
  │     Kamera pozitsiyasiga qarab o'zgaradi                 │
  │     O'yin ob'ektlari shu koordinatada joylashadi         │
  │                                                          │
  │  Konvertatsiya:                                          │
  │  camera.globalToLocal(screenPoint) → worldPoint          │
  │  camera.localToGlobal(worldPoint)  → screenPoint         │
  └──────────────────────────────────────────────────────────┘
```

---

## Ko'p Kamera

```dart
// Ikkinchi kamera (split-screen yoki minimap):
final minimapCamera = CameraComponent(
  world: world,
  viewport: FixedResolutionViewport(resolution: Vector2(200, 200)),
)
  ..viewport.position = Vector2(600, 10)  // ekrandagi joyi
  ..viewfinder.zoom = 0.1;  // uzoqdan ko'rish

add(minimapCamera);
```

```
  ┌──────────────────────────────────────────────────────────┐
  │  EKRAN                                                   │
  │  ┌─────────────────────────────────┐  ┌───────────┐      │
  │  │  ASOSIY KAMERA                  │  │ MINI KAMERA│      │
  │  │                                 │  │  (kichik) │      │
  │  │      [o'yinchi]                 │  │   [*]     │      │
  │  │                                 │  └───────────┘      │
  │  └─────────────────────────────────┘                     │
  └──────────────────────────────────────────────────────────┘
```

---

## PostProcess Effektlari

```dart
// Kameraga effekt qo'shish:
camera.postProcess = BlurPostProcess(blurAmount: 3.0);
```

```
  Oddiy tasvirga filtr:
  
  [Normal dunyo] → kamera → [Blur filtri] → [Xira ekran]
  
  Ishlatish holatlari:
  • Pauza menyu: fon xira bo'ladi
  • Cutscene: vignette effekti
  • O'yin tugagach: grayscale
```

---

**Oldingi:** [04 — Komponentlar](04-component-tizimi.md)
**Keyingi:** [06 — Effektlar va Zarrachalar](06-effektlar-zarrachalar.md)
