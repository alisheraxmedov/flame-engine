# 08 — Hodisalar va Input Boshqaruvi

```
  ╔══════════════════════════════════════════════════════╗
  ║         EVENTS & INPUT — FOYDALANUVCHI BILAN         ║
  ║     "Foydalanuvchi nima qildi?"                      ║
  ╚══════════════════════════════════════════════════════╝
```

---

## Input Turlari

```
  ┌──────────────────────────────────────────────────────────────┐
  │                   INPUT TURLARI                              │
  │                                                              │
  │  TEGINISH (TOUCH)              KLAVIATURA                    │
  │  ─────────────────             ─────────────────             │
  │  Tap (oddiy teginish)          KeyDown                       │
  │  DragStart/Update/End          KeyUp                         │
  │  Scale/Pan (ikkita barmoq)     KeyRepeat                     │
  │  LongPress                                                   │
  │                                                              │
  │  SICHQONCHA (MOUSE)            GAMEPAD                      │
  │  ─────────────────             ─────────────────             │
  │  MouseMove                     Button presses                │
  │  MouseButtonDown/Up            Analog sticks                 │
  │  Scroll                        Triggers                      │
  │  Hover                                                       │
  └──────────────────────────────────────────────────────────────┘
```

---

## Flame Hodisa Tizimi

Flame hodisalarni Flutter dan oladi va Komponentlarga tarqatadi:

```
  ┌──────────────────────────────────────────────────────────────┐
  │  HODISA OQIMI                                                │
  │                                                              │
  │  Foydalanuvchi ──► Flutter Gesture      ──► GameWidget       │
  │  (ekranga bosdi)    (GestureDetector)                        │
  │                                              │               │
  │                                              ▼               │
  │                                         FlameGame            │
  │                                              │               │
  │                                     ┌────────┴────────┐      │
  │                                     ▼                 ▼      │
  │                               Kamera bo'y.      World bo'y.  │
  │                             tekshiriladi         tekshiriladi│
  │                                     │                 │      │
  │                                     ▼                 ▼      │
  │                               Viewport da?    Component da?  │
  │                               (HUD element)    (O'yin ob'ekt)│
  │                                     │                 │      │
  │                                     ▼                 ▼      │
  │                              onTapDown()       onTapDown()   │
  │                              chaqiriladi       chaqiriladi   │
  └──────────────────────────────────────────────────────────────┘
```

---

## Tap Hodisalari (Teginish)

### TapCallbacks mixin
```dart
class MyButton extends PositionComponent with TapCallbacks {

  @override
  Future<void> onLoad() async {
    // Teginish uchun hitbox shart!
    add(RectangleHitbox());
  }

  @override
  void onTapDown(TapDownEvent event) {
    // Barmog'i ekranga tegdi
    scale = Vector2.all(0.9);  // bosib qo'ygandek
  }

  @override
  void onTapUp(TapUpEvent event) {
    // Barmog'i ko'tarildi
    scale = Vector2.all(1.0);  // normal
    print('Tugma bosildi!');
  }

  @override
  void onTapCancel(TapCancelEvent event) {
    // Teginish bekor qilindi (siljib ketdi)
    scale = Vector2.all(1.0);
  }
}
```

---

## Drag Hodisalari (Siljitish)

```
  DragStart  ─► DragUpdate ─► DragUpdate ─► DragEnd
  (boshlandi)   (harakatda)   (harakatda)   (tugadi)
  
  ┌──────────────────────────────────────────────────┐
  │                                                  │
  │  ●────────────────────────────────────────●      │
  │  DragStart                                DragEnd│
  │                                                  │
  │  DragUpdate.delta = har harakatdagi farq         │
  │  DragUpdate.localPosition = joriy nuqta          │
  └──────────────────────────────────────────────────┘
```

```dart
class DraggableObject extends PositionComponent with DragCallbacks {

  @override
  void onDragUpdate(DragUpdateEvent event) {
    // Ob'ektni barmog' bilan harakatlantiramiz
    position += event.localDelta;
  }
}
```

---

## Klaviatura Boshqaruvi

```dart
// 1. O'yinda klaviaturani yoqish
class MyGame extends FlameGame with KeyboardEvents {

  @override
  bool onKeyEvent(KeyEvent event, Set<LogicalKeyboardKey> keysPressed) {
    // keysPressed - hozir bosib turilgan barcha tugmalar
    
    if (keysPressed.contains(LogicalKeyboardKey.space)) {
      player.jump();
    }
    
    return true;  // hodisani qabul qilindi
  }
}

// 2. Komponent darajasida
class Player extends PositionComponent with KeyboardHandler {
  
  final speed = 200.0;
  
  @override
  bool onKeyEvent(KeyEvent event, Set<LogicalKeyboardKey> keysPressed) {
    velocity = Vector2.zero();
    
    if (keysPressed.contains(LogicalKeyboardKey.arrowLeft)) {
      velocity.x = -speed;
    }
    if (keysPressed.contains(LogicalKeyboardKey.arrowRight)) {
      velocity.x = speed;
    }
    if (keysPressed.contains(LogicalKeyboardKey.arrowUp)) {
      velocity.y = -speed;
    }
    if (keysPressed.contains(LogicalKeyboardKey.arrowDown)) {
      velocity.y = speed;
    }
    
    return true;
  }
  
  @override
  void update(double dt) {
    position += velocity * dt;
  }
}
```

---

## Hover (Sichqoncha Ustiga Kelish)

```dart
class HoverButton extends PositionComponent with HoverCallbacks {

  @override
  Future<void> onLoad() async {
    add(RectangleHitbox());
  }

  @override
  void onHoverEnter() {
    // Sichqoncha ustimga keldi
    paint.color = Colors.yellow;  // rang o'zgaradi
  }

  @override
  void onHoverExit() {
    // Sichqoncha ketdi
    paint.color = Colors.white;
  }
}
```

---

## Scroll (O'rama)

```dart
class ScrollableMap extends Component with ScrollDetector {

  @override
  void onScroll(PointerScrollEvent event) {
    final scrollAmount = event.scrollDelta.dy;
    // Zoom ni o'zgartirish:
    camera.viewfinder.zoom += scrollAmount * 0.01;
    camera.viewfinder.zoom = camera.viewfinder.zoom.clamp(0.5, 3.0);
  }
}
```

---

## Scale va Pan (Ikkita Barmoq)

```dart
class PinchableGame extends FlameGame with ScaleDetector {

  double _startZoom = 1.0;

  @override
  void onScaleStart(ScaleStartInfo info) {
    _startZoom = camera.viewfinder.zoom;
  }

  @override
  void onScaleUpdate(ScaleUpdateInfo info) {
    camera.viewfinder.zoom = _startZoom * info.scale.global.x;
  }
}
```

---

## HardwareKeyboardDetector — Qurilma Klaviaturasi

```
  ┌──────────────────────────────────────────────────────────┐
  │  KLAVIATURA HODISALAR OQIMI                              │
  │                                                          │
  │  Fiz. tugma → HardwareKeyboardDetector                  │
  │                       │                                  │
  │               ┌───────┴────────┐                         │
  │               ▼                ▼                         │
  │        onKeyDown()      onKeyUp()                        │
  │        (bosila boshladi) (qo'yib yuborildi)              │
  │                                                          │
  │  Foyda: key mapping, WASD harakat, shortcut              │
  └──────────────────────────────────────────────────────────┘
```

---

## Joystick Komponenti

Mobil o'yinlar uchun virtual joystick:

```dart
// Ekranga virtual joystick qo'shish
final joystick = JoystickComponent(
  knob: CircleComponent(radius: 30, paint: Paint()..color = Colors.white),
  background: CircleComponent(radius: 80, paint: Paint()..color = Colors.grey),
  margin: const EdgeInsets.only(left: 40, bottom: 40),
);

camera.viewport.add(joystick);

// Joystick dan foydalanish:
class Player extends PositionComponent {
  final JoystickComponent joystick;
  
  @override
  void update(double dt) {
    if (joystick.direction != JoystickDirection.idle) {
      position += joystick.relativeDelta * speed * dt;
    }
  }
}
```

```
  Ekranda joystick:
  ┌──────────────────────────────────────────────────┐
  │                                                  │
  │                                                  │
  │  ╭──────╮                                        │
  │  │  ╭╮  │   ← virtual joystick                  │
  │  │ ╭●╮  │                                        │
  │  │  ╰╯  │                                        │
  │  ╰──────╯                                        │
  └──────────────────────────────────────────────────┘
```

---

## Gamepad Qo'llab-Quvvatlash (flame_gamepads)

```dart
// flame_gamepads paketi kerak
import 'package:flame_gamepads/flame_gamepads.dart';

class MyGame extends FlameGame with GamepadDetector {

  @override
  void onButtonDown(GamepadButton button, GamepadDevice gamepad) {
    if (button == GamepadButton.buttonSouth) {  // A/Cross tugma
      player.jump();
    }
  }

  @override
  void onAxisChanged(GamepadAxis axis, double value, GamepadDevice gamepad) {
    if (axis == GamepadAxis.leftX) {
      player.velocity.x = value * speed;
    }
  }
}
```

---

## Router — Ekranlar Orasida O'tish

```
  ┌──────────────────────────────────────────────────────────┐
  │  ROUTER TIZIMI                                           │
  │                                                          │
  │  MainMenuRoute ──► GameRoute ──► PauseRoute             │
  │  (asosiy menyu)   (o'yin)      (pauza)                  │
  │                       │                                  │
  │                       └──► GameOverRoute                 │
  │                            (o'yin tugadi)               │
  └──────────────────────────────────────────────────────────┘
```

```dart
class MyGame extends FlameGame {
  late final RouterComponent router;

  @override
  Future<void> onLoad() async {
    router = RouterComponent(
      initialRoute: 'main_menu',
      routes: {
        'main_menu': Route(MainMenuPage.new),
        'game':      Route(GamePage.new),
        'pause':     OverlayRoute(PauseMenu.builder),
      },
    );
    add(router);
  }
}

// Ekranga o'tish:
router.pushNamed('game');
router.pop();  // orqaga
```

---

## Hodisalar Xaritasi

```
  ┌──────────────────────────────────────────────────────────┐
  │  QAYSI MIXIN QAYSI HODISA UCHUN?                         │
  │                                                          │
  │  TapCallbacks        → onTapDown, onTapUp, onTapCancel   │
  │  DragCallbacks       → onDragStart, onDragUpdate, onEnd  │
  │  HoverCallbacks      → onHoverEnter, onHoverExit         │
  │  ScaleDetector       → onScaleStart/Update/End           │
  │  ScrollDetector      → onScroll                          │
  │  KeyboardHandler     → onKeyEvent                        │
  │  DoubleTapCallbacks  → onDoubleTapDown/Up                │
  │  LongPressCallbacks  → onLongTapDown                     │
  └──────────────────────────────────────────────────────────┘
```

---

**Oldingi:** [07 — Kolliziya](07-kolliziya.md)
**Keyingi:** [09 — Bridge Paketlar](09-bridge-paketlar.md)
