# 02 — Arxitektura va Loyiha Tuzilmasi

```
  ╔══════════════════════════════════════════════════════╗
  ║          FLAME MONOREPO ARXITEKTURASI                 ║
  ║     "Bitta repo, ko'p paketlar"                      ║
  ╚══════════════════════════════════════════════════════╝
```

---

## Monorepo Nima?

Flame loyihasi **monorepo** tuzilmasidan foydalanadi. Bu degani — barcha paketlar bitta Git repozitoriyda saqlanadi.

```
  MONOREPO (bitta repo)          MULTIREPO (ko'p repo)
  ─────────────────────          ─────────────────────────
  flame-engine/                  flame-engine/ (alohida repo)
  ├── packages/                  flame-audio/  (alohida repo)
  │   ├── flame/                 flame-forge2d/(alohida repo)
  │   ├── flame_audio/           ...
  │   ├── flame_forge2d/
  │   └── ...
  ├── examples/
  └── scripts/

  AFZALLIK: birgalikda o'zgartirish
  AFZALLIK: bir xil versiya nazorati
```

---

## Loyiha Papka Tuzilmasi

```
  flame-engine/                     ← asosiy katalog
  │
  ├── packages/                     ← barcha paketlar
  │   ├── flame/                    ← YADRO paketi
  │   │   ├── lib/
  │   │   │   ├── flame.dart        ← asosiy eksport
  │   │   │   └── src/              ← ichki kod
  │   │   │       ├── components/   ← komponentlar
  │   │   │       ├── camera/       ← kamera
  │   │   │       ├── effects/      ← effektlar
  │   │   │       ├── events/       ← hodisalar
  │   │   │       ├── game/         ← o'yin loop
  │   │   │       ├── collisions/   ← to'qnashuv
  │   │   │       ├── geometry/     ← geometriya
  │   │   │       ├── particles/    ← zarrachalar
  │   │   │       ├── rendering/    ← chizish
  │   │   │       └── extensions/   ← kengaytmalar
  │   │   └── pubspec.yaml
  │   │
  │   ├── flame_audio/              ← audio paketi
  │   ├── flame_forge2d/            ← fizika paketi
  │   ├── flame_tiled/              ← tile map paketi
  │   ├── flame_bloc/               ← holat boshqaruvi
  │   ├── flame_test/               ← test yordamchilari
  │   └── ... (30+ paket)
  │
  ├── examples/                     ← demo ilovalar
  ├── doc/                          ← hujjatlar
  ├── scripts/                      ← yordamchi skriptlar
  └── melos.yaml                    ← monorepo boshqaruvi
```

---

## Melos — Monorepo Boshqaruvchi

**Melos** — bu monorepo ichidagi ko'p paketlarni boshqarish uchun ishlatiladigan vosita.

```
  ┌────────────────────────────────────────────────────┐
  │  MELOS BUYRUQLARI                                   │
  │                                                    │
  │  melos bootstrap   → barcha paketlarni bog'lash    │
  │  melos test        → barcha testlarni ishga tush.  │
  │  melos analyze     → kod sifatini tekshirish       │
  │  melos pub get     → barcha pub get-larni bajaring │
  └────────────────────────────────────────────────────┘
```

---

## Yadro Paketi: `flame`

Bu eng muhim paket. Barcha boshqa paketlar `flame`-ni import qiladi.

```
  flame/lib/src/ qismlari:
  ┌──────────────────────────────────────────────────────┐
  │                                                      │
  │   GAME SUBSYSTEM                                     │
  │   ┌────────────┐  ┌────────────┐  ┌──────────────┐  │
  │   │ game.dart  │  │flame_game  │  │ game_loop    │  │
  │   │ (bazaviy)  │  │ (to'liq)   │  │ (vaqt sikli) │  │
  │   └────────────┘  └────────────┘  └──────────────┘  │
  │                                                      │
  │   COMPONENT SUBSYSTEM                                │
  │   ┌────────────┐  ┌────────────┐  ┌──────────────┐  │
  │   │ component  │  │ position   │  │ sprite       │  │
  │   │ (asosiy)   │  │ component  │  │ component    │  │
  │   └────────────┘  └────────────┘  └──────────────┘  │
  │                                                      │
  │   RENDERING SUBSYSTEM                                │
  │   ┌────────────┐  ┌────────────┐  ┌──────────────┐  │
  │   │ sprite     │  │ sprite     │  │ nine_tile    │  │
  │   │ (rasm)     │  │ animation  │  │ box          │  │
  │   └────────────┘  └────────────┘  └──────────────┘  │
  │                                                      │
  │   PHYSICS/COLLISION                                  │
  │   ┌────────────┐  ┌────────────┐                    │
  │   │ hitboxes   │  │ collision  │                    │
  │   │            │  │ detection  │                    │
  │   └────────────┘  └────────────┘                    │
  └──────────────────────────────────────────────────────┘
```

---

## Paketlar Xaritasi

```
  ┌─────────────────────────────────────────────────────────────────────┐
  │                        PAKETLAR XARITASI                            │
  │                                                                     │
  │   ╔══════════╗                                                      │
  │   ║  flame   ║  ← YADRO (barchasi shunga bog'liq)                  │
  │   ╚══════════╝                                                      │
  │        │                                                            │
  │   ┌────┴─────────────────────────────────────────────┐             │
  │   │                                                  │             │
  │   ▼    MEDIA/GRAFIKA             ▼  FIZIKA           │             │
  │ flame_audio    (ovoz)          flame_forge2d (Box2D) │             │
  │ flame_rive     (animatsiya)    flame_oxygen  (ECS)   │             │
  │ flame_lottie   (animatsiya)                          │             │
  │ flame_svg      (vektor)        ▼  MAP/DUNYO          │             │
  │ flame_fire_atlas(atlas)      flame_tiled   (tilemap) │             │
  │                              flame_jenny  (dialoglar)│             │
  │   ▼    HOLAT/STATE                                   │             │
  │ flame_bloc     (BLoC)          ▼  QURILMALAR         │             │
  │ flame_riverpod (Riverpod)    flame_gamepads(gamepad) │             │
  │                              flame_isolate (isolate) │             │
  │   ▼    RIVOJLANTIRISH                                │             │
  │ flame_test     (test API)                            │             │
  │ flame_lint     (kod qoidalar)                        │             │
  │ flame_devtools (debug vosita)                        │             │
  └──────────────────────────────────────────────────────┘             │
  └─────────────────────────────────────────────────────────────────────┘
```

---

## Har Bir Paket Tuzilmasi

Har bir paket standart Flutter/Dart paket tuzilmasiga ega:

```
  flame_audio/
  ├── lib/
  │   ├── flame_audio.dart       ← public API (eksportlar)
  │   └── src/                   ← ichki implementatsiya
  │       └── audio_pool.dart
  ├── test/                      ← testlar
  │   └── audio_test.dart
  ├── pubspec.yaml               ← bog'liqliklar
  └── CHANGELOG.md               ← versiya tarixi
```

---

## Bog'liqlik Grafigi

```
  Qaysi paket qaysiniga bog'liq?

  flame_test     ──► flame
  flame_lint     ──► (faqat lint qoidalar, bog'liqlik yo'q)
  flame_audio    ──► flame + audioplayers
  flame_bloc     ──► flame + bloc
  flame_forge2d  ──► flame + forge2d
  flame_tiled    ──► flame + tiled
  flame_rive     ──► flame + rive
  flame_svg      ──► flame + flutter_svg
  flame_oxygen   ──► flame + oxygen
  flame_lottie   ──► flame + lottie
  flame_jenny    ──► flame
  flame_gamepads ──► flame + gamepads
  flame_isolate  ──► flame
```

---

## Versiya Tizimi

Flame [Semantic Versioning](https://semver.org/) (SemVer) ishlatadi:

```
  v  1  .  20  .  3
  │  │      │    │
  │  │      │    └── Patch: xato tuzatish
  │  │      └─────── Minor: yangi xususiyat (orqaga mos)
  │  └────────────── Major: katta o'zgarish (nomutobiq)
  └───────────────── versiya belgisi
```

---

## Kod Sifati Qoidalari

```
  flame_lint paketi quyidagi qoidalarni o'z ichiga oladi:
  ┌──────────────────────────────────────────────────────┐
  │  • Dart rasmiy qoidalariga amal qilish               │
  │  • Konstruktorda named parameters afzal ko'riladi    │
  │  • Prefer const constructors                         │
  │  • Avoid print (debugPrint ishlat)                  │
  │  • Always declare return types                       │
  └──────────────────────────────────────────────────────┘
```

---

**Oldingi:** [01 — Kirish](01-kirish.md)
**Keyingi:** [03 — O'yin Sikli (Game Loop)](03-game-loop.md)
