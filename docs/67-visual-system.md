# 67. БЫЛО И БЫЛО. — визуальная система v0.1

Статус: концептуальные брендборды созданы. Направление ещё не утверждено пользователем. Мастер-лист 3×3 пока не получен: генератор вместо него выдал дополнительные брендборды. Ни один брендборд не используется как готовый UI или источник автоматической нарезки.

## Арт-дирекшн

Кислотный абсурдизм × панк-зин × ретро-мультфильм. Рисованные антропоморфные предметы с выразительными глазами, толстыми чёрными контурами, резиновыми конечностями, несовершенной печатной текстурой, полутоновым растром и плоскими кислотными заливками. Юмор строится на ситуации и выражении лица, не на случайном визуальном шуме. Без логотипов сторонних брендов, политических символов и новогодней мишуры.

Логотип: огромный жирный 67. и непосредственно под ним «БЫЛО И БЫЛО.». 2026 EDITION — вторичная подпись. Главный цвет бренда — #DDF568, основной уровень — #B8A0F5, Hard — #FF786F, дополнительный розовый #FF57C8 и голубой #72D9FF, фон #171717, бумага #F4F4F4. Точный цвет и шрифт сверяются с библией проекта; визуальные брендборды являются концептами, а не технической спецификацией.

## UI

Мобильный вертикальный формат, тёмное окружение, карточка со светлой бумажной основой и одним крупным маскотом. Заголовок — жирный кириллический гротеск, вопрос — максимально читаемый шрифт. Текст, номер карты, метка участия и кнопки — HTML/CSS, а не изображение. Предлагаемые шрифты: Unbounded для бренда, Golos Text для интерфейса (проверить фактическую кириллицу и лицензию перед публикацией).

Главная → выбор одной из трёх колод → рубашка → лицевая карта → следующая карта → финальный экран. Никаких форм ввода. Прогресс хранится локально по правилам библии.

## Правила генерации и нарезки

Каждый мастер-лист — отдельное квадратное растровое изображение, желательно 1536×1536 или выше, 3×3 равных квадратных ячеек. Однотонный фон #F4F4F4, без разделителей и рамок, маскоты полностью внутри центральных 76% каждой ячейки. Никаких букв, цифр, UI, логотипов, карточек, дополнительных персонажей вне заданного сюжета. Принимаются только листы с корректными девятью позициями. Проверить каждую ячейку визуально до нарезки; при ошибке перегенерировать лист или конкретную ячейку. Картинки сохранять в WebP по путям из манифеста. Не вырезать маскотов из брендбордов.

Нарезка: x0=floor((column-1)*W/3), x1=floor(column*W/3), y0=floor((row-1)*H/3), y1=floor(row*H/3). Для пустых ячеек последнего листа экспорт не производится. Фон изображений и области арта карточки должен совпадать, чтобы избежать заметного прямоугольника. Внутренние отступы являются частью изображения.

## Промпты мастер-листов

Все восемь промптов ниже собраны автоматически из утверждённой структуры `67-mid-art-manifest.json`. Сюжеты не менялись. Перед массовой генерацией необходимо получить и утвердить первый лист.

### mid_sheet_01

```text
Create ONLY a square 3-by-3 production sprite sheet, exactly nine equal square cells, row-major order. No brand board, no app mockup, no playing cards, no type, no letters, no numbers, no labels, no gridlines or borders. Flat solid warm off-white #F4F4F4 background across the entire sheet. Each mascot is an isolated compact composition centered in its own cell, fully contained with generous 12% safety margins on all sides. Consistent hand-drawn acid absurdism, punk zine, retro rubber-hose cartoon, thick black ink outlines, expressive deadpan eyes, chunky shapes, subtle risograph halftone and grain. Neon lime, lavender, hot pink, coral, sky blue and black. The nine scenes must match the following exact positions:
R1C1: A smug brain mascot lecturing from a sofa while ignoring its own instruction manual
R1C2: A tiny proud trophy wearing a huge medal and oversized boots
R1C3: A wallet mascot hugging a ridiculous glittery rubber duck as banknotes flutter
R2C1: A calendar mascot feeding its pages into a hungry clock with teeth
R2C2: A nervous battery mascot lifting a gigantic barbell shaped like a lightning bolt
R2C3: A brain mascot with a miniature tornado in a transparent thought bubble and one bored eye
R3C1: A relaxed mirror mascot dropping a heavy tangled ball of worries
R3C2: A smiling slipper mascot hugging a tiny glowing sun
R3C3: A remote control mascot proudly displaying a crooked oversized button without lettering
```

### mid_sheet_02

```text
Create ONLY a square 3-by-3 production sprite sheet, exactly nine equal square cells, row-major order. No brand board, no app mockup, no playing cards, no type, no letters, no numbers, no labels, no gridlines or borders. Flat solid warm off-white #F4F4F4 background across the entire sheet. Each mascot is an isolated compact composition centered in its own cell, fully contained with generous 12% safety margins on all sides. Consistent hand-drawn acid absurdism, punk zine, retro rubber-hose cartoon, thick black ink outlines, expressive deadpan eyes, chunky shapes, subtle risograph halftone and grain. Neon lime, lavender, hot pink, coral, sky blue and black. The nine scenes must match the following exact positions:
R1C1: A heroic toothbrush mascot posing on a bathroom pedestal with a dramatic cape
R1C2: A suitcase mascot gently releasing a balloon shaped like a distant castle
R1C3: A two-headed mushroom mascot arguing with its own miniature reflection
R2C1: A panicking television mascot tangled in a curling film reel
R2C2: A blueprint mascot watching a tiny cardboard rocket collapse
R2C3: A shy streetlamp mascot offering a flower to a passing little boot
R3C1: A telephone handset mascot with one eye twitching and a knotted cord
R3C2: A grocery bag mascot navigating a tiny maze of shopping carts
R3C3: A cassette mascot cradling a tiny glowing diorama of friends around a table
```

### mid_sheet_03

```text
Create ONLY a square 3-by-3 production sprite sheet, exactly nine equal square cells, row-major order. No brand board, no app mockup, no playing cards, no type, no letters, no numbers, no labels, no gridlines or borders. Flat solid warm off-white #F4F4F4 background across the entire sheet. Each mascot is an isolated compact composition centered in its own cell, fully contained with generous 12% safety margins on all sides. Consistent hand-drawn acid absurdism, punk zine, retro rubber-hose cartoon, thick black ink outlines, expressive deadpan eyes, chunky shapes, subtle risograph halftone and grain. Neon lime, lavender, hot pink, coral, sky blue and black. The nine scenes must match the following exact positions:
R1C1: A triumphant wrench mascot standing atop a defeated tangled hose
R1C2: A grinning domino mascot accidentally toppling a miniature tower
R1C3: A sleepy pillow mascot stepping through a doorway into an exuberant tiny party
R2C1: A tiny shoe mascot standing beside a branching track of enormous footprints
R2C2: A gamepad mascot balancing a rewind spool and a hammock on a seesaw
R2C3: A cassette and a noodle bowl mascot competing in an absurd musical duel
R3C1: A phone mascot hiding behind a brain mascot holding a megaphone
R3C2: A three-armed battery mascot offering an hourglass, a coin and a tangled nerve-like spring
R3C3: A mirror mascot choosing between a cracked lens and a hidden gold star
```

### mid_sheet_04

```text
Create ONLY a square 3-by-3 production sprite sheet, exactly nine equal square cells, row-major order. No brand board, no app mockup, no playing cards, no type, no letters, no numbers, no labels, no gridlines or borders. Flat solid warm off-white #F4F4F4 background across the entire sheet. Each mascot is an isolated compact composition centered in its own cell, fully contained with generous 12% safety margins on all sides. Consistent hand-drawn acid absurdism, punk zine, retro rubber-hose cartoon, thick black ink outlines, expressive deadpan eyes, chunky shapes, subtle risograph halftone and grain. Neon lime, lavender, hot pink, coral, sky blue and black. The nine scenes must match the following exact positions:
R1C1: A film projector mascot holding two little scenes, solitary sunshine and friends under a cloud
R1C2: A three-faced service bell mascot wearing a chef hat, driving cap and headset
R1C3: An embarrassed eraser mascot shielding its face from a crowd of blank-eyed ghosts
R2C1: A future doorway mascot holding two sealed envelopes with abstract symbols only
R2C2: A trophy mascot in a crooked tie smiling as its tiny stage falls apart
R2C3: A heart mascot charging a second little heart through a bright curly cable
R3C1: A suitcase mascot riding a runaway shopping cart with a loaf of bread
R3C2: A modest little star mascot receiving a giant spotlight from a friendly lamp
R3C3: A frantic toolbox mascot wearing a tiny superhero cape and juggling bandages
```

### mid_sheet_05

```text
Create ONLY a square 3-by-3 production sprite sheet, exactly nine equal square cells, row-major order. No brand board, no app mockup, no playing cards, no type, no letters, no numbers, no labels, no gridlines or borders. Flat solid warm off-white #F4F4F4 background across the entire sheet. Each mascot is an isolated compact composition centered in its own cell, fully contained with generous 12% safety margins on all sides. Consistent hand-drawn acid absurdism, punk zine, retro rubber-hose cartoon, thick black ink outlines, expressive deadpan eyes, chunky shapes, subtle risograph halftone and grain. Neon lime, lavender, hot pink, coral, sky blue and black. The nine scenes must match the following exact positions:
R1C1: Two boot mascots peeking at a mysterious colorful open door
R1C2: A laughing phone mascot with a rubbery face reflected in a crowd of smaller screens
R1C3: A caterpillar mascot proudly admiring its newly sprouted roller-skate wings
R2C1: A television mascot wearing a director beret and holding a tiny clapperboard without text
R2C2: A glitchy robot mascot with a new shiny arm and one comically mismatched wheel
R2C3: Two screaming newspaper mascots with blank graphic blocks and oversized microphones
R3C1: A battered delivery box mascot holding crooked stars and a tiny torn ribbon
R3C2: A sock mascot and a coffee mug mascot striking absurd superhero poses
R3C3: A tiny bent spoon mascot displayed inside a grand museum glass case
```

### mid_sheet_06

```text
Create ONLY a square 3-by-3 production sprite sheet, exactly nine equal square cells, row-major order. No brand board, no app mockup, no playing cards, no type, no letters, no numbers, no labels, no gridlines or borders. Flat solid warm off-white #F4F4F4 background across the entire sheet. Each mascot is an isolated compact composition centered in its own cell, fully contained with generous 12% safety margins on all sides. Consistent hand-drawn acid absurdism, punk zine, retro rubber-hose cartoon, thick black ink outlines, expressive deadpan eyes, chunky shapes, subtle risograph halftone and grain. Neon lime, lavender, hot pink, coral, sky blue and black. The nine scenes must match the following exact positions:
R1C1: A perfume bottle mascot emitting tiny clouds shaped like coffee, chaos and a pillow
R1C2: A sleepy alarm clock mascot in a lawyer wig presenting a tiny blanket as evidence
R1C3: A wallet mascot wearing a flashy founder turtleneck pitching a ridiculous spring-loaded banana
R2C1: A sports microphone mascot with wild eyes and a tiny waving flag without symbols
R2C2: A camera mascot ejecting a surreal snapshot of a chair wearing sunglasses
R2C3: Two mismatched speech bubble mascots exchanging tangled abstract shapes without letters
R3C1: A rubber-hose mime mascot acting out a battle with a stubborn alarm clock
R3C2: A heart mascot presenting a gift box with a miniature hammock popping out
R3C3: Two cassette mascots sharing a microphone beside a tiny film projector
```

### mid_sheet_07

```text
Create ONLY a square 3-by-3 production sprite sheet, exactly nine equal square cells, row-major order. No brand board, no app mockup, no playing cards, no type, no letters, no numbers, no labels, no gridlines or borders. Flat solid warm off-white #F4F4F4 background across the entire sheet. Each mascot is an isolated compact composition centered in its own cell, fully contained with generous 12% safety margins on all sides. Consistent hand-drawn acid absurdism, punk zine, retro rubber-hose cartoon, thick black ink outlines, expressive deadpan eyes, chunky shapes, subtle risograph halftone and grain. Neon lime, lavender, hot pink, coral, sky blue and black. The nine scenes must match the following exact positions:
R1C1: A dancing cassette mascot with a miniature glowing memory scene inside its window
R1C2: A gang of tiny pillow mascots lounging on a conveyor belt
R1C3: A deflating balloon mascot with a comically oversized crown
R2C1: An open umbrella mascot catching tiny glowing gifts from a cloud
R2C2: A remote control mascot smashing a comically annoying squeaky toy with a tiny stop paddle
R2C3: A satellite dish mascot catching a tiny floating heart signal
R3C1: A friendly creature with six arms offering a book, headphones, a shoe and a tiny plant
R3C2: A calendar mascot swapping a shiny crown for a cozy cup
R3C3: A suitcase mascot kicking an unwanted heavy brick out of its open lid
```

### mid_sheet_08

```text
Create ONLY a square 3-by-3 production sprite sheet, exactly nine equal square cells, row-major order. No brand board, no app mockup, no playing cards, no type, no letters, no numbers, no labels, no gridlines or borders. Flat solid warm off-white #F4F4F4 background across the entire sheet. Each mascot is an isolated compact composition centered in its own cell, fully contained with generous 12% safety margins on all sides. Consistent hand-drawn acid absurdism, punk zine, retro rubber-hose cartoon, thick black ink outlines, expressive deadpan eyes, chunky shapes, subtle risograph halftone and grain. Neon lime, lavender, hot pink, coral, sky blue and black. The nine scenes must match the following exact positions:
R1C1: A crystal ball mascot with a delighted face showing tiny friends riding a ridiculous giant snail
R1C2: A happy battery mascot relaxing in a hammock between two little palms
R1C3: A smiling doorway mascot holding a little heart-shaped party horn and a sparkling glass of water
R2C1: A group of mismatched heart, mushroom, cassette and boot mascots stepping into a bright future doorway
R2C2: Empty plain off-white cell, no object.
R2C3: Empty plain off-white cell, no object.
R3C1: Empty plain off-white cell, no object.
R3C2: Empty plain off-white cell, no object.
R3C3: Empty plain off-white cell, no object.
```
