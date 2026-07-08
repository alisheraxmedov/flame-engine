# 09 — Bridge Paketlar (Kengaytmalar)

```
  ╔══════════════════════════════════════════════════════╗
  ║         BRIDGE PACKAGES — EKOTIZIM                   ║
  ║     "Flame ni kuchaytiradigan qo'shimchalar"         ║
  ╚══════════════════════════════════════════════════════╝
```

---

## Bridge Paket Nima?

Bridge paket — Flame bilan boshqa kutubxonalarni **oson birlashtirish** uchun yaratilgan oraliq paket.

```
  flame         ← yadro
      │
      ├── flame_audio ────► audioplayers (ovoz kutubxonasi)
      ├── flame_forge2d ──► forge2d (fizika kutubxonasi)
      ├── flame_tiled ────► tiled (tile map)
      └── flame_bloc ─────► bloc (holat boshqaruvi)
      
  Siz faqat flame_audio import qilasiz →
  ichida audioplayers bilan integratsiya tayyor!
```

---

## flame_audio — Ovoz Tizimi

```
  ┌──────────────────────────────────────────────────────────┐
  │  OVOZ TURLARI                                            │
  │                                                          │
  │  BGM (Background Music)   ← fon musiqasi (uzun, loop)   │
  │  SFX (Sound Effects)      ← effekt tovushlari (qisqa)   │
  │                                                          │
  │  Format qo'llab-quvvatlash:                              │
  │  MP3, OGG, WAV, AAC, FLAC                                │
  └──────────────────────────────────────────────────────────┘
```

```dart
// Sozlash:
void main() async {
  await FlameAudio.bgm.initialize();
  runApp(GameWidget(game: MyGame()));
}

// Foydalanish:
class MyGame extends FlameGame {

  // Fon musiqasi
  FlameAudio.bgm.play('music/theme.mp3');
  FlameAudio.bgm.pause();
  FlameAudio.bgm.resume();
  FlameAudio.bgm.stop();

  // Effekt tovushi
  FlameAudio.play('sfx/jump.wav');
  FlameAudio.play('sfx/explosion.mp3', volume: 0.8);

  // Bir vaqtda ko'p tovush
  await FlameAudio.playLongAudio('sfx/long.mp3');
}
```

---

## flame_forge2d — Fizika Simulatsiyasi

```
  ┌──────────────────────────────────────────────────────────┐
  │  FORGE2D (Box2D ga asoslangan)                           │
  │                                                          │
  │  Oddiy Flame kolliziyadan farq:                          │
  │                                                          │
  │  Flame collision:    forge2d:                            │
  │  "Tegishdi?" faqat   Og'irlik kuchi                      │
  │                       Sürtünüş (ishqalanish)             │
  │                       Elyastiklik (sakrash)              │
  │                       Ko'plab jism fizikasi              │
  │                       Joints (birikma/sharnir)           │
  └──────────────────────────────────────────────────────────┘
```

```dart
// Forge2D game
class PhysicsGame extends Forge2DGame {
  @override
  Future<void> onLoad() async {
    // Yerga tushadigan to'p
    final ball = BallBody();
    world.add(ball);

    // Er (statik)
    final ground = GroundBody();
    world.add(ground);
  }
}

// Fizik jism (Body)
class BallBody extends BodyComponent {
  @override
  Body createBody() {
    final bodyDef = BodyDef()
      ..type = BodyType.dynamic   // harakatlanuvchi
      ..position = Vector2(5, 0); // boshlang'ich joyi

    final body = world.createBody(bodyDef);

    final shape = CircleShape()..radius = 0.5;
    final fixtureDef = FixtureDef(shape)
      ..density = 1.0      // zichlik
      ..restitution = 0.7  // elyastiklik (0 = yumshoq, 1 = to'liq sakrash)
      ..friction = 0.3;    // ishqalanish

    body.createFixture(fixtureDef);
    return body;
  }
}
```

---

## flame_tiled — Tile Map Xaritalar

```
  ┌──────────────────────────────────────────────────────────┐
  │  TILED NIMA?                                             │
  │                                                          │
  │  Tiled — bu o'yin xaritalarini grafik muharrirda        │
  │  yaratish uchun vosita. .tmx yoki .json formatda saqlaydi│
  │                                                          │
  │  Xarita qatlamlari:                                      │
  │  ┌───────────────────────────────────────────────────┐   │
  │  │  [HUD layer]      ← interfeys qatlami             │   │
  │  │  [Objects layer]  ← dushman, oltin pozitsiyalari  │   │
  │  │  [Collision layer]← to'qnashuv zonalari           │   │
  │  │  [Decoration]     ← bezak, fonlar                 │   │
  │  │  [Ground layer]   ← asosiy yer qatlami            │   │
  │  └───────────────────────────────────────────────────┘   │
  └──────────────────────────────────────────────────────────┘
```

```dart
class MapGame extends FlameGame with HasCollisionDetection {
  @override
  Future<void> onLoad() async {
    // Tiled xaritasini yuklash
    final tiledMap = await TiledComponent.load(
      'level1.tmx',
      Vector2.all(16),  // tile o'lchami
    );
    world.add(tiledMap);

    // Collision layer dan to'qnashuv zonalarini yaratish
    final objectGroup = tiledMap.tileMap.getLayer<ObjectGroup>('Collision');
    for (final obj in objectGroup!.objects) {
      world.add(CollisionBlock(obj));
    }

    // Objects layer dan dushmanlar yaratish
    final enemyLayer = tiledMap.tileMap.getLayer<ObjectGroup>('Enemies');
    for (final enemy in enemyLayer!.objects) {
      world.add(Enemy(position: Vector2(enemy.x, enemy.y)));
    }
  }
}
```

---

## flame_bloc — Holat Boshqaruvi

```
  ┌──────────────────────────────────────────────────────────┐
  │  BLoC + FLAME = Oddiy holat boshqaruvi                  │
  │                                                          │
  │  BLoC:                                                   │
  │  Event → Bloc → State → UI yangilanadi                  │
  │                                                          │
  │  flame_bloc bilan:                                       │
  │  Event → Bloc → State → Komponent yangilanadi            │
  │                                                          │
  │  Misol:                                                  │
  │  PlayerDied → GameBloc → GameOver → GameOverScreen       │
  └──────────────────────────────────────────────────────────┘
```

```dart
// Game BLoC
class ScoreBloc extends Bloc<ScoreEvent, ScoreState> {
  ScoreBloc() : super(ScoreState(0)) {
    on<IncreaseScore>((event, emit) {
      emit(ScoreState(state.score + event.amount));
    });
  }
}

// flame_bloc bilan komponent
class ScoreDisplay extends TextComponent
    with FlameBlocReader<ScoreBloc, ScoreState> {

  @override
  void onNewState(ScoreState state) {
    // Holat o'zgarganda avtomatik chaqiriladi
    text = 'Ball: ${state.score}';
  }
}
```

---

## flame_rive — Interaktiv Animatsiya

```
  Rive — bu animatsiya yaratish uchun maxsus vosita.
  Oddiy sprite animatsiyasidan farq:
  
  Sprite animatsiya:           Rive animatsiya:
  ──────────────────           ─────────────────────────────
  Oldindan tayyor kadrlar      Suyak (bone) asosida
  Faqat tayyor animatsiya      Holatga qarab o'zgaradi
                               Masshtablanadi
                               Interaktiv (state machine)
```

```dart
// Rive animatsiya yuklash
class RivePlayer extends RiveComponent {
  @override
  Future<void> onLoad() async {
    await super.onLoad();
    // Animatsiya holatlarini boshqarish:
    artboard?.addController(
      SimpleAnimation('Run'),
    );
  }
}
```

---

## flame_jenny — Dialog Tizimi

```
  ┌──────────────────────────────────────────────────────────┐
  │  JENNY — O'yin Dialoglar uchun Skript Tili               │
  │                                                          │
  │  Yarn Spinner formatida yozilgan dialoglar               │
  │                                                          │
  │  example.yarn fayli:                                     │
  │  ─────────────────                                       │
  │  title: VillageElder                                     │
  │  ---                                                     │
  │  Keksa: Salom, qo'rqmas botir!                           │
  │  Keksa: Ajdahoni o'ldira olasanmi?                       │
  │  -> Ha, albatta!                                         │
  │      Botir: Men unga bora olaman.                        │
  │  -> Yo'q, men ojizman.                                   │
  │      Botir: Men qo'rqaman.                               │
  │  ===                                                     │
  └──────────────────────────────────────────────────────────┘
```

---

## flame_lottie — Lottie Animatsiya

```dart
// Lottie JSON animatsiyasini Flame da ishlatish
class LoadingAnimation extends LottieComponent {
  LoadingAnimation()
      : super(
          LottieComposition.fromAsset('assets/loading.json'),
          size: Vector2(200, 200),
        );
}
```

---

## flame_svg — SVG Rasmlar

```dart
// SVG faylini yuklash va ko'rsatish
class SvgIcon extends SvgComponent {
  @override
  Future<void> onLoad() async {
    svg = await Svg.load('icon.svg');
    size = Vector2(64, 64);
  }
}
```

---

## flame_texturepacker — Sprite Atlas

```
  TexturePacker — bu ko'p rasmlarni bitta katta rasm (atlas) ga
  birlashtiruvchi vosita. GPU xotirasi tejaydi.
  
  Ko'p alohida rasm:          Bitta atlas:
  ──────────────────           ──────────────────────────────
  player.png                   ┌──────────────────────────┐
  enemy.png          ──►       │ [player] [enemy] [coin]  │
  coin.png                     │ [tree]   [house] [rock]  │
  tree.png                     └──────────────────────────┘
  house.png                    (bitta atlas.png)
  rock.png
```

---

## flame_oxygen — Entity Component System (ECS)

```
  ┌──────────────────────────────────────────────────────────┐
  │  ECS (Entity Component System) Arxitekturasi             │
  │                                                          │
  │  ENTITY   = ID (shunchaki raqam)                         │
  │  COMPONENT = Ma'lumot (faqat data, mantiq yo'q)          │
  │  SYSTEM    = Mantiq (faqat mantiq, data yo'q)            │
  │                                                          │
  │  Flame FCS bilan farq:                                   │
  │  Flame: Object Oriented (OOP)                            │
  │  Oxygen/ECS: Data Oriented (DOP) — kattaroq o'yinlar    │
  └──────────────────────────────────────────────────────────┘
```

---

## flame_isolate — Ko'p Ish Zarrachasi

```
  ┌──────────────────────────────────────────────────────────┐
  │  Dart Isolate = alohida thread (ish zarrachasi)          │
  │                                                          │
  │  Asosiy thread:    ─── update ─── render ─── update ─── │
  │  Isolate thread:       ─── og'ir hisob ─────────────►   │
  │                                                          │
  │  Qachon ishlatish:                                       │
  │  • Pathfinding (yo'l topish) hisobi                      │
  │  • Protsedural dunyo generatsiyasi                       │
  │  • AI qidirish algoritmlari                              │
  └──────────────────────────────────────────────────────────┘
```

---

## flame_3d — 3D Qo'llab-Quvvatlash (Beta)

```
  ⚠️  DIQQAT: flame_3d hali beta bosqichida!

  ┌──────────────────────────────────────────────────────────┐
  │  flame_3d imkoniyatlari:                                 │
  │  • 3D model yuklash (.obj, .gltf)                        │
  │  • 3D kamera                                             │
  │  • Asosiy shader qo'llab-quvvatlash                      │
  │  • Flutter GPU API orqali                                │
  │                                                          │
  │  Cheklashlar:                                            │
  │  • Murakkab 3D o'yinlar uchun emas                       │
  │  • Hali to'liq fizika yo'q                               │
  └──────────────────────────────────────────────────────────┘
```

---

## Barcha Bridge Paketlar Xulasasi

```
  ┌───────────────────────────────────────────────────────────────┐
  │  PAKET          │  VAZIFA          │  ISHLATISH HOLATI         │
  ├─────────────────┼──────────────────┼───────────────────────────┤
  │ flame_audio     │ Ovoz             │ Har bir o'yin uchun        │
  │ flame_forge2d   │ Fizika           │ Platformer, simulatsiya    │
  │ flame_tiled     │ Tile xarita      │ RPG, platformer, puzzle    │
  │ flame_bloc      │ Holat boshq.     │ Murakkab holat tizimi      │
  │ flame_rive      │ Animatsiya       │ Sifatli animatsiya         │
  │ flame_jenny     │ Dialog           │ RPG, story-based o'yinlar  │
  │ flame_svg       │ Vektor rasm      │ UI elementlar              │
  │ flame_lottie    │ JSON animatsiya  │ UI animatsiyalar           │
  │ flame_gamepads  │ Gamepad          │ Konsol tarzida o'yin       │
  │ flame_isolate   │ Ko'p thread      │ Og'ir hisob                │
  │ flame_oxygen    │ ECS              │ Katta miqyosli o'yinlar    │
  │ flame_3d        │ 3D (beta)        │ Eksperimental              │
  │ flame_test      │ Test API         │ Har bir loyiha             │
  │ flame_devtools  │ Debug            │ Rivojlantirishda            │
  └───────────────────────────────────────────────────────────────┘
```

---

**Oldingi:** [08 — Hodisalar](08-hodisalar-input.md)
**Indeks:** [00 — Bosh sahifa](00-index.md)
