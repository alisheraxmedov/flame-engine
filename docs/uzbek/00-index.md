# Flame Engine — To'liq Qo'llanma (O'zbekcha)

```
  ███████╗██╗      █████╗ ███╗   ███╗███████╗
  ██╔════╝██║     ██╔══██╗████╗ ████║██╔════╝
  █████╗  ██║     ███████║██╔████╔██║█████╗
  ██╔══╝  ██║     ██╔══██║██║╚██╔╝██║██╔══╝
  ██║     ███████╗██║  ██║██║ ╚═╝ ██║███████╗
  ╚═╝     ╚══════╝╚═╝  ╚═╝╚═╝     ╚═╝╚══════╝
         Flutter uchun O'yin Mexanizmi
```

---

## Bo'limlar Ro'yxati

| # | Fayl | Mavzu | Tavsif |
|---|------|-------|--------|
| 1 | [01-kirish.md](01-kirish.md) | Kirish | Flame nima, nima uchun, qayerda ishlatiladi |
| 2 | [02-arxitektura.md](02-arxitektura.md) | Arxitektura | Monorepo, paketlar, loyiha tuzilmasi |
| 3 | [03-game-loop.md](03-game-loop.md) | O'yin Sikli | GameLoop, update, render, FPS |
| 4 | [04-component-tizimi.md](04-component-tizimi.md) | Komponentlar | Component daraxti, hayot sikli |
| 5 | [05-kamera-dunyo.md](05-kamera-dunyo.md) | Kamera & Dunyo | Camera, World, Viewport, Viewfinder |
| 6 | [06-effektlar-zarrachalar.md](06-effektlar-zarrachalar.md) | Effektlar | Effects, Particles, animatsiyalar |
| 7 | [07-kolliziya.md](07-kolliziya.md) | Kolliziya | Collision Detection, Hitboxlar |
| 8 | [08-hodisalar-input.md](08-hodisalar-input.md) | Hodisalar | Events, gestures, klaviatura, sichqoncha |
| 9 | [09-bridge-paketlar.md](09-bridge-paketlar.md) | Bridge Paketlar | Audio, Physics, Tiled va boshqalar |

---

## O'qish Tartibi (Tavsiya etilgan)

```
  BOSHLANG'ICH               O'RTA                    ILGARI
  ─────────────────          ─────────────────         ─────────────────
  01 Kirish           ──►    04 Komponentlar    ──►    06 Effektlar
       │                           │                        │
       ▼                           ▼                        ▼
  02 Arxitektura      ──►    05 Kamera/Dunyo    ──►    07 Kolliziya
       │                           │                        │
       ▼                           ▼                        ▼
  03 Game Loop        ──►    08 Hodisalar       ──►    09 Bridge Paketlar
```

---

## Tezkor Ma'lumotnoma

```
  FlameGame
  ├── CameraComponent (kamera)
  │   ├── Viewport    (ko'rish oynasi)
  │   └── Viewfinder  (kamera pozitsiyasi)
  ├── World           (o'yin dunyosi)
  │   ├── Player      (o'yinchi)
  │   ├── Enemy       (dushman)
  │   └── ...
  └── HUD             (ekran ustidagi interfeys)
```

---

> Bu qo'llanma Flame Engine v1.x asosida yozilgan.
> Muallif: Claude (AI yordamchi)
> Sana: 2026-07-07
