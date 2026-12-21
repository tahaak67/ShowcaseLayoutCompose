![Maven Central](https://img.shields.io/maven-central/v/ly.com.tahaben/showcase-layout-compose)
[![Android Weekly](https://androidweekly.net/issues/issue-739/badge)](https://androidweekly.net/issues/issue-739)
[![GitHub issues](https://img.shields.io/github/issues/tahaak67/ShowcaseLayoutCompose)](https://github.com/tahaak67/ShowcaseLayoutCompose/issues)
[![GitHub stars](https://img.shields.io/github/stars/tahaak67/ShowcaseLayoutCompose)](https://github.com/tahaak67/ShowcaseLayoutCompose/stargazers)
[![GitHub license](https://img.shields.io/github/license/tahaak67/ShowcaseLayoutCompose)](https://github.com/tahaak67/ShowcaseLayoutCompose/blob/main/LICENSE)
[![Compose Multiplatform](https://img.shields.io/badge/Compose%20Multiplatform-v1.13.0-blue)](https://github.com/JetBrains/compose-multiplatform)
![badge-android](http://img.shields.io/badge/platform-android-3DDC84.svg)
![badge-ios](http://img.shields.io/badge/platform-ios-CDCDCD.svg)
![badge-desktop](http://img.shields.io/badge/platform-desktop-DB413D.svg)
![badge-web](https://img.shields.io/badge/platform-web-orange?logoColor=gray)


# Showcase Layout Compose

Create beautiful animated showcase effects for your compose UIs easily!

**Now with multiplatform support and two different showcase layouts to choose from:**
- **ShowcaseLayout**: Classic full-screen overlay with cutouts
- **TargetShowcaseLayout**: Modern targeted highlighting with customizable shapes

## Demo

<p align="center">
  <img src="metadata/gif/bank_tour.gif" alt="Lumen Bank onboarding tour" width="300" />
</p>

<details>
<summary><b>More tours: Now Playing and Messages</b></summary>
<br>
<p align="center">
  <img src="metadata/gif/music_tour.gif" alt="Now Playing onboarding tour" width="300" />&nbsp;&nbsp;&nbsp;&nbsp;
  <img src="metadata/gif/messages_tour.gif" alt="Messages onboarding tour" width="300" />
</p>
</details>

The demo app ships three small apps, each with an onboarding tour built on the library, plus a playground
that exposes every parameter. [Try it in your browser](https://tahaak67.github.io/ShowcaseLayoutCompose/index.html)
or jump straight into a tour:

| Scenario | What it shows | Source |
|:--|:--|:--|
| **Lumen Bank** · [open](https://tahaak67.github.io/ShowcaseLayoutCompose/index.html?scenario=banking) | `TargetShowcaseLayout` morphing between a card and a round button, custom message cards, and a locked "tap the eye icon to continue" step | [`BankingScreen.kt`](shared/src/commonMain/kotlin/scenarios/banking/BankingScreen.kt) |
| **Now Playing** · [open](https://tahaak67.github.io/ShowcaseLayoutCompose/index.html?scenario=music) | A dark UI with a light overlay, `TargetShape.CIRCLE`, the pulse ring, and a locked step on the play button | [`MusicScreen.kt`](shared/src/commonMain/kotlin/scenarios/music/MusicScreen.kt) |
| **Messages** · [open](https://tahaak67.github.io/ShowcaseLayoutCompose/index.html?scenario=chat) | `ShowcaseLayout` with a locked step on a text field: the keyboard works under the overlay and the tour continues once a message is sent | [`ChatScreen.kt`](shared/src/commonMain/kotlin/scenarios/chat/ChatScreen.kt) |

<p align="center">
  <img src="metadata/screenshots/scenarios-hero.png" alt="The three demo scenarios: Lumen Bank, Now Playing and Messages" width="760" />
</p>

Every scenario can be switched between the two layouts from its menu, and `&autoplay=1` on any of the
links above plays the tour hands-free. The message cards are ordinary composables, see
[`TourUi.kt`](shared/src/commonMain/kotlin/scenarios/TourUi.kt).

## Setup

Showcase Layout Compose can be used in **both** Jetpack Compose (native Android) or Compose Multiplatform (Kotlin Multiplatform) projects.


> Compose multiplatform support starts at version `1.0.5-alpha-8` and up.

Add the dependency to your module's `build.gradle` file like below

``` kotlin
implementation("ly.com.tahaben:showcase-layout-compose:{latest-version}")
```
> Latest version ![Maven Central](https://img.shields.io/maven-central/v/ly.com.tahaben/showcase-layout-compose)
 or see [Releases](https://github.com/tahaben/showcase-layout-compose/releases).

### Requirements

- **Android:** `minSdk` 24 (Android 7.0) or higher, starting from version 1.4.0. This is the minimum required by Compose Multiplatform 1.13. If your app still supports API 23, stay on version 1.3.0.

## AI agent skill

This repo ships an [Agent Skill](https://agentskills.io) that teaches coding agents (Claude Code,
Codex, Cursor, Gemini CLI, GitHub Copilot, ...) how to use Showcase Layout Compose correctly: which
layout to pick, where to put it, how to number targets, locked steps, custom message cards,
scrolling screens, UI tests, and the pitfalls that make a tour end early or highlight the wrong
spot. Install it in your project, then ask your agent for a tour in plain words, for example
*"Add a first-run tour to HomeScreen that highlights search, the filter chips and the FAB, and only
show it once"*.

| Agent | Install |
|:--|:--|
| Any agent ([skills CLI](https://github.com/vercel-labs/skills)) | `npx skills add tahaak67/ShowcaseLayoutCompose --skill showcase-layout-compose` |
| Any agent (GitHub CLI) | `gh skill install tahaak67/ShowcaseLayoutCompose showcase-layout-compose` |
| Claude Code | `/plugin install showcase-layout-compose --marketplace tahaak67/ShowcaseLayoutCompose`<br>or `/plugin marketplace add tahaak67/ShowcaseLayoutCompose` then `/plugin install showcase-layout-compose@showcase-layout-compose` |
| Gemini CLI | `gemini skills install https://github.com/tahaak67/ShowcaseLayoutCompose.git --path skills/showcase-layout-compose` |

Or copy the [`skills/showcase-layout-compose`](skills/showcase-layout-compose) folder into your
project yourself:

| Agent | Project folder | User folder |
|:--|:--|:--|
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| Codex | `.agents/skills/` | `~/.agents/skills/` |
| Cursor | `.agents/skills/` or `.cursor/skills/` | `~/.cursor/skills/` |
| Gemini CLI | `.agents/skills/` or `.gemini/skills/` | `~/.gemini/skills/` |
| GitHub Copilot | `.agents/skills/` or `.github/skills/` | `~/.copilot/skills/` |

The skill is versioned with the library and describes the latest release. When you upgrade the
library, update the skill too (`npx skills update`, or copy the folder again).

## Usage

#### Step 1

Create a ShowcaseLayout and make it the root composable (put all screen composables inside it)

```kotlin
    var isShowcasing by remember {
    mutableStateOf(true)
}
ShowcaseLayout(
    isShowcasing = isShowcasing,
    onFinish = { isShowcasing = false }
) {
    // screen content here
    Column(
        modifier = Modifier
            .fillMaxSize()
    ) {
        Text(text = "ShowcaseLayout Test 1")
        Spacer(modifier = Modifier.height(16.dp))
        Text(text = "ShowcaseLayout Test 2")
        Spacer(modifier = Modifier.height(16.dp))
        Text(text = "ShowcaseLayout Test 3")
    }
}
```

#### Step 2

In composables you want to showcase on the modifier use `Modifier.showcase()`, Lets say we want to
showcase the first
text "ShowcaseLayout Test 1"

```kotlin

Text(
    modifier = Modifier.showcase(
        // should start with 1 and increment with 1 for each time you use Modifier.showcase()
        index = 1,
        message = ShowcaseMsg(
            "This is a showcase message",
            textStyle = TextStyle(color = Color.White)
        )
    ),
    text = "ShowcaseLayout Test 1"
)

```

you also use the old method by wrap the composables you want to showcase with `Showcase()`

#### Step 3

You have 2 ways of showcasing, showcase everything subsequently or showcasing each item manually  
<details>

<summary> <b> Showcase all items subsequently</b>  </summary>
Start showcasing by making <code>isShowcasing = true</code>, and stop showcasing by making it false 
above we stop showcasing after we showcase the last item using `onFinished` which is called whenever
all items are showcased,
</details>

<details>

<summary> <b>Showcase a single item (1.0.5 and up)</b> </summary>
After you attach the index and showcase message to your components you can simply call <code>showcaseItem(i)</code> where i is the index of the item you want to showcase

```kotlin
    val coroutineScope = rememberCoroutineScope()

    coroutineScope.launch{
        showcaseItem(1)
    }
```
similarly you can show a greeting using <code>showGreeting</code> and passing the message

```kotlin
    val coroutineScope = rememberCoroutineScope()

    coroutineScope.launch{
        showGreeting(
            ShowcaseMsg(
            text = "I like compose bro <3",
            textStyle = TextStyle(color = Color.White)
            )
        )
    }
```
</details>


Done, our text is now showcased!, customize it further with Additional parameters.

## TargetShowcaseLayout (New!)

Starting from version 1.0.6, Showcase Layout Compose now offers a new layout option: `TargetShowcaseLayout`. This layout provides a different visual approach to showcasing UI elements by highlighting specific targets with customizable shapes rather than the full-screen approach of the original ShowcaseLayout.

### Key Features

- Highlights target elements with customizable shapes (circle, rectangle, or rounded rectangle)
- Smooth animations between targets
- Pulsing effect around the target for better visibility
- The same customization options as the original ShowcaseLayout, except arrows (`ShowcaseMsg.arrow` is a `ShowcaseLayout` feature)

### Usage

You can use TargetShowcaseLayout directly:

```kotlin
var isShowcasing by remember { mutableStateOf(true) }

TargetShowcaseLayout(
    isShowcasing = isShowcasing,
    onFinish = { isShowcasing = false },
    targetShape = TargetShape.ROUNDED_RECTANGLE, // CIRCLE, RECTANGLE, or ROUNDED_RECTANGLE
    cornerRadius = 8.dp, // Only used with ROUNDED_RECTANGLE
    animateToNextTarget = true, // Smooth animation between targets
    greeting = ShowcaseMsg(
        "Welcome to TargetShowcaseLayout!",
        textStyle = TextStyle(color = Color.White)
    )
) {
    // Your UI content here
    Column {
        Text(
            modifier = Modifier.showcase(
                index = 1,
                message = ShowcaseMsg(
                    "This element is highlighted with TargetShowcaseLayout",
                    textStyle = TextStyle(color = Color.White)
                )
            ),
            text = "Target Showcase Example"
        )
    }
}
```

|                              TargetShowcaseLayout with CIRCLE shape                              |                          TargetShowcaseLayout with RECTANGLE shape                           |                           TargetShowcaseLayout with ROUNDED_RECTANGLE shape                            |
|:------------------------------------------------------------------------------------------------:|:--------------------------------------------------------------------------------------------:|:------------------------------------------------------------------------------------------------------:|
| ![screenshot-targetshocase-circle.png](metadata/screenshots/screenshot-targetshocase-circle.png) | ![screenshot-targetshocase-rect.png](metadata/screenshots/screenshot-targetshocase-rect.png) | ![screenshot-targetshocase-roundrect.png](metadata/screenshots/screenshot-targetshocase-roundrect.png) |

### TargetShowcaseLayout vs ShowcaseLayout

| Feature | TargetShowcaseLayout | ShowcaseLayout |
|---------|---------------------|----------------|
| Visual style | Highlights specific targets with shapes | Full-screen overlay with cutouts |
| Target shapes | Circle, Rectangle, Rounded Rectangle | Circle, Rectangle, Rounded Rectangle |
| Animations | Smooth transitions between targets | Fade transitions |
| Pulsing effect | Yes | No |
| Arrows | No | Yes |
| Text message background (`msgBackground`) | Tints the overlay for that step | A card behind the text |
| Use cases | Focused UI tours, precise element highlighting | General app tours, feature introductions |

### TargetShowcaseLayout Parameters

In addition to the parameters shared with ShowcaseLayout, TargetShowcaseLayout offers the ones
below. It draws no arrows, so it ignores `ShowcaseMsg.arrow`, and its `lineThickness` parameter is
deprecated since 1.3.0.

```kotlin
TargetShowcaseLayout(
    // Common parameters (same as ShowcaseLayout)
    isShowcasing = isShowcasing,
    colors = ShowcaseLayoutDefaults.colors(),
    initIndex = 0,
    animationDuration = 1000,
    onFinish = { isShowcasing = false },
    greeting = ShowcaseMsg(
        "Welcome to TargetShowcaseLayout!",
        textStyle = TextStyle(color = Color.White)
    ),

    // TargetShowcaseLayout specific parameters
    targetShape = TargetShape.CIRCLE, // CIRCLE, RECTANGLE, or ROUNDED_RECTANGLE
    cornerRadius = 8.dp, // Only used with ROUNDED_RECTANGLE
    targetPadding = 4.dp, // Space around each target (the default); 0.dp for the exact bounds
    animateToNextTarget = true // Smooth animation between targets, otherwise shrink and expand on each target
) {
    // Your UI content here
}
```


The same banking screen on `TargetShowcaseLayout` (left) and `ShowcaseLayout` (right):

<p align="center">
  <img src="metadata/screenshots/banking-target-vs-showcase.png" alt="TargetShowcaseLayout and ShowcaseLayout highlighting the same balance card" width="520" />
</p>

#### Additional parameters

#### colors

Controls the color and alpha of the dimming overlay (and, for `TargetShowcaseLayout`, the color of
the pulsing ring). Build a `ShowcaseLayoutDefaults.Colors` with `ShowcaseLayoutDefaults.colors(...)`.
The overlay color's own alpha is honored, so you have full control over transparency. The default is
`Color.Black.copy(alpha = 0.9f)`; for a dark UI, pass a light overlay color.

```kotlin
ShowcaseLayout(
    isShowcasing = isShowcasing,
    onFinish = { isShowcasing = false },
    colors = ShowcaseLayoutDefaults.colors(
        overlayColor = Color.White.copy(alpha = 0.9f), // light overlay for a dark UI
        pulseColor = Color.White                       // TargetShowcaseLayout only
    )
)
```

> **Migrating from `isDarkLayout`:** the `isDarkLayout` parameter is deprecated and will be removed in
> a future release. Replace `isDarkLayout = true` with
> `colors = ShowcaseLayoutDefaults.colors(overlayColor = Color.White.copy(alpha = 0.9f))`. Leaving
> `colors` at its default reproduces the previous `isDarkLayout = false` look.

<p align="center">
overlayColor = Color.White.copy(alpha = 0.9f) <br/>
    <img src="metadata/screenshots/screenshot-4.png" alt="Screenshot" height="530"  width="250" /> <img src="metadata/screenshots/screenshot-5.png" alt="Light overlay example"  height="530" width="250" />
</p>

#### greeting

A customizable greeting message of type `showcaseMsg()`

```kotlin

ShowcaseLayout(
    isShowcasing = isShowcasing,
    onFinish = { isShowcasing = false },
    greeting = ShowcaseMsg(
        "Welcome to my app, lets take you on a quick tour!, tap anywhere to continue",
        textStyle = TextStyle(color = Color.White)
    )
)

```

<p align="center">
 <img src="metadata/screenshots/screenshot-7.jpg" alt="Greeting msg example"  width="250" />
 </p>

#### initIndex

the initial value of what index will showcase first.

#### animationDuration

total animation time taken when switching from current to next target in milliseconds(default is
1000ms).

```kotlin
    val greetingString = buildAnnotatedString {
    append("Welcome to ")
    pushStyle(SpanStyle(fontWeight = FontWeight.Bold))
    append("My App")
    pop()
    append(", let's take you on a quick tour!")
    pushStyle(SpanStyle(fontWeight = FontWeight.Bold))
    append("\n Tap anywhere")
    pop()
    append(" to continue")
}
ShowcaseLayout(
    isShowcasing = isShowcasing,
    onFinish = { isShowcasing = false },
    greeting = ShowcaseMsg(
        text = greetingString, // You can use an annotated string or a normal string here
        textStyle = TextStyle(color = Color.White, textAlign = TextAlign.Center)
    ),
    animationDuration = 1000
) 
```

#### advanceOnTargetTapOnly

By default a tap anywhere on the screen advances to the next target (or dismisses the showcase). Set
`advanceOnTargetTapOnly = true` to only advance when the user taps **inside the highlighted target
shape** — taps elsewhere are ignored. Useful when you want the user to actually interact with (or
notice) the highlighted element before moving on. The greeting/initial screen still advances on any
tap. Defaults to `false`. Available on both `ShowcaseLayout` and `TargetShowcaseLayout`.

```kotlin
ShowcaseLayout(
    isShowcasing = isShowcasing,
    onFinish = { isShowcasing = false },
    advanceOnTargetTapOnly = true
)
```

#### canProceed (locked steps)

Starting from version 1.2.0 a step can be **locked** until the user does something: taps a specific
button, types a valid value, toggles a switch, ... Pass `canProceed = false` to `Modifier.showcase()`
(or `Showcase()`) and the step behaves like this:

- Tapping the overlay no longer advances or dismisses the showcase.
- Touches **inside the target's bounds** go straight to the target, as if the overlay was not there: a
  text field gets focus and the soft keyboard opens, a button clicks, a list scrolls. Touches outside
  the target are still swallowed.
- As soon as `canProceed` becomes `true` the showcase advances by itself (or dismisses the item when
  showing a single item with `showcaseItem()`).

`canProceed` is a plain `Boolean`, so read it from snapshot state and let recomposition do the rest.
Pair it with `onProceed`, which is called once when the showcase leaves the step, to clean up after
it, for example to hide the soft keyboard the step opened so users (iOS in particular) are not left
with it on screen:

```kotlin
var typed by remember { mutableStateOf("") }
val keyboard = LocalSoftwareKeyboardController.current
val focusManager = LocalFocusManager.current

OutlinedTextField(
    value = typed,
    onValueChange = { typed = it },
    modifier = Modifier.showcase(
        index = 2,
        message = ShowcaseMsg("Type your name to continue"),
        canProceed = typed.isNotBlank(),
        onProceed = {
            focusManager.clearFocus()
            keyboard?.hide()
        }
    )
)
```

Notes:

- A step whose `canProceed` is already `true` when it is reached behaves like any other step. Only a
  step that is locked when reached waits for the condition and then advances on its own.
- The pass-through area is the target's rectangular bounds. With `TargetShape.CIRCLE` the visible
  cutout can be a bit larger than that; touches in the extra area are swallowed.
- `next()`, `previous()` and `skip()` from a [custom composable message](#custom-composable-messages)
  still work while a step is locked, so you can keep a "Skip" escape hatch. If you don't want a
  "Next" button to bypass the lock, disable it with `enabled = canProceed`.
- `onProceed` is not tied to locked steps: any step can use it. It fires whatever ends the step: a
  tap, `next()`/`previous()`/`skip()`, the condition being met, the last step finishing, or a single
  item being dismissed.
- Available on both `ShowcaseLayout` and `TargetShowcaseLayout`.

#### ShowcaseMsg

Use `ShowcaseMsg()` to add a message and customize it with arrow, background and more.

```kotlin
ShowcaseMsg(
    // the message text to be displayed
    "Track your phone usage from here",
    // text style for the message text. Since 1.3.0, leaving the color unset draws the text white
    // or black, whichever reads better on the background card or the overlay
    textStyle = TextStyle(color = Color(0xFF827717)),
    // a background color for the text
    msgBackground = MaterialTheme.colors.primary,
    // control corner radius of msgBackground
    roundedCorner = 15.dp,
    // determine if the message will be displayed above or below the target composable
    gravity = Gravity.Bottom,
    // adds an arrow to be displayed with the message (ShowcaseLayout only)
    arrow = Arrow(color = MaterialTheme.colors.primary),
    // starting from version 1.0.3 ShowcaseMsg will have an enter and exit animation of FadeInOut by default you can disable it by using MsgAnimation.None
    enterAnim = MsgAnimation.FadeInOut(),
    exitAnim = MsgAnimation.FadeInOut()
)
```

<p align="center">

| ShowcaseMsg | without ShowcaseMsg |
| :---------------: | :---------------: |
|<img src="metadata/screenshots/screenshot-8.jpg" alt="Screenshot" height="530"  width="250" />|<img src="metadata/screenshots/screenshot-6.jpg" alt="Screenshot" height="530"  width="250" />|

</p>

#### Custom composable messages

Starting from version 1.2.0 a message can be any composable instead of text: an image, a card with an icon, a message with buttons, ... Use the trailing-lambda constructor of `ShowcaseMsg`:

```kotlin
Modifier.showcase(
    index = 2,
    message = ShowcaseMsg(
        gravity = Gravity.Bottom,
        arrow = Arrow(color = Color.White)
    ) {
        Card {
            Column(Modifier.padding(16.dp)) {
                Row {
                    Icon(Icons.Default.Info, contentDescription = null)
                    Text("Tap here to open the menu")
                }
                Row {
                    TextButton(onClick = { previous() }, enabled = hasPrevious) { Text("Back") }
                    TextButton(onClick = { skip() }) { Text("Skip") }
                    Button(onClick = { next() }) { Text("Next") }
                }
            }
        }
    }
)
```

The same works for the `greeting` parameter and for `showGreeting(ShowcaseMsg { ... })`.

- The composable owns its own look, so `text`, `textStyle` and `roundedCorner` are ignored. `msgBackground` is ignored by `ShowcaseLayout`; in `TargetShowcaseLayout` it still acts as the overlay color of that step.
- `gravity`, `arrow`, `enterAnim` and `exitAnim` keep working. The arrow starts from the edge of your composable that faces the target, and if `Gravity.Auto` has to move the composable to the other side of the target a `Side.Top`/`Side.Bottom` arrow points at the edge facing it instead of crossing the target. The composable is always kept on screen.
- The lambda receives a `ShowcaseMsgScope` so buttons inside it can drive the showcase: `next()` advances (or dismisses a single item / greeting), `previous()` goes back when `hasPrevious` is true, and `skip()` ends the whole showcase and calls `onFinish`. `next()` is not affected by `advanceOnTargetTapOnly` or by a [locked step](#canproceed-locked-steps).
- Taps on parts of the composable that are not clickable fall through and advance the showcase exactly like a tap anywhere else. Clickable parts (buttons, cards with `onClick`, ...) handle their own taps.
- The content is measured at most as wide as the screen minus a small margin, so prefer wrap-content sizes. Native interop views (e.g. `UIKitView`) inside the content are not supported.

#### Arrow

Used with ShowcaseMsg to add an arrow pointing to the target. Arrows are drawn by `ShowcaseLayout`
only; `TargetShowcaseLayout` ignores them.

```kotlin
arrow = Arrow(
    // From where the arrow will point at the target, can be: Top, Bottom, Right or Left
    targetFrom = Side.Top,
    // animates a curved arrow from the message to the target(if true targetFrom is ignored)
    // might not work properly depending on the location of the target on the screen
    curved = true,
    // if false then just draw a line (an arrow without head :P)
    hasHead = false,
    // color of the arrow
    color = MaterialTheme.colors.primary
)
``` 

|                                          Default Arrow                                           |                                         `curved = true`                                          |                                        `hasHead = false`                                         |
|:------------------------------------------------------------------------------------------------:|:------------------------------------------------------------------------------------------------:|:------------------------------------------------------------------------------------------------:|
| <img src="metadata/screenshots/screenshot-1.png" align="center" alt="Screenshot"  width="250" /> | <img src="metadata/screenshots/screenshot-2.png" align="center" alt="Screenshot"  width="250" /> | <img src="metadata/screenshots/screenshot-3.png" align="center" alt="Screenshot"  width="250" /> |

#### Head style
By default, an Arrow will have a triangle as the head to change this, set `head` in the arrow to one of these options

|                                                 `TRIANGLE`                                                 |                                                `CIRCLE`                                                 |                                                 `SQUARE`                                                 |                                                 `ROUND_SQUARE`                                                 |
|:----------------------------------------------------------------------------------------------------------:|:-------------------------------------------------------------------------------------------------------:|:--------------------------------------------------------------------------------------------------------:|:--------------------------------------------------------------------------------------------------------------:|
| <img src="metadata/screenshots/screenshot-12-triangle.png" align="center" alt="Screenshot"  width="250" /> | <img src="metadata/screenshots/screenshot-9-circle.png" align="center" alt="Screenshot"  width="250" /> | <img src="metadata/screenshots/screenshot-10-square.png" align="center" alt="Screenshot"  width="250" /> | <img src="metadata/screenshots/screenshot-11-round-square.png" align="center" alt="Screenshot"  width="250" /> |

You can also animate the arrow head and change the size, see the example below.
```kotlin
showcase(
    index = 5, 
    message = ShowcaseMsg(
        "A Circle !",
        textStyle = TextStyle(
            color = Color(0xFF827717),
            fontSize = 18.sp
        ),
        msgBackground = MaterialTheme.colors.primary,
        gravity = Gravity.Top,
        arrow = Arrow(
            color = MaterialTheme.colors.primary,
            targetFrom = Side.Top,
            head = Head.CIRCLE, // head style
            headSize = 11.dp, // the size of the circle (a Dp since 1.3.0, it was a pixel Float before)
            animSize = true // animates the arrow head size
        )
    )
)
```

## Migrating to 1.3.0

- `Arrow.headSize` is now a `Dp` (default `9.dp`) instead of a pixel `Float` (default `25f`). Divide
  an old value by about 2.75 for the same look on a typical phone, e.g. `headSize = 30f` becomes
  `headSize = 11.dp`.
- Message and arrow spacing is now defined in dp, so it looks the same on every screen density.
  Phones look like before; desktop, web and tablets get consistent spacing.
- When `textStyle` sets no color, messages are drawn white or black, whichever reads better on what
  is behind them. Explicit colors are unchanged.
- Message enter/exit fade durations (`MsgAnimation.FadeInOut(duration)`) are honored by both
  layouts.
- `TargetShowcaseLayout`'s `lineThickness` parameter is deprecated: it draws no arrows, so the value
  never had an effect. Remove the argument.
- Fixed: `Modifier.padding(..).showcase(..)` (any modifier chained before `.showcase()`) applied
  those modifiers twice, shrinking the element and its highlight.
- Fixed: `TargetShowcaseLayout` didn't show a custom composable message on step 1 when the tour was
  started on the first frame.
- Fixed: `ShowcaseLayout`'s highlight flew in from the top-left corner when the showcase started
  before its first target was laid out. It now appears on the target.
- New `targetPadding` on both layouts, default `4.dp`: space around every highlighted element, so
  the cutout doesn't sit tight against its edge or cut off its shadow (a FAB used to look cropped).
  The tap area and a locked step's touch area grow with it, and rounded corners stay concentric.
  Pass `targetPadding = 0.dp` for the exact bounds of earlier versions.
- An arrow with `targetFrom = Side.Top` or `Side.Bottom` now comes from the side its message is on,
  for text messages too (custom messages already did this). With the defaults (`Side.Bottom` and
  `Gravity.Auto`, which puts the text above when there is room) the arrow used to come from below
  while the text sat above. `Side.Left` and `Side.Right` are unchanged.

## Logging Events
In recent releases logs have been disabled by default, to print log statement of the current actions taken by compose layout register a listener in your ShowcaseLayout
```kotlin
        registerEventListener(object: ShowcaseEventListener {
            override fun onEvent(level: Level, event: String) {
                println("$level: $event")
            }
        })
```


## Complete Examples

### ShowcaseLayout Example
For a complete example of the original ShowcaseLayout, check out [MainScreen.kt](https://github.com/tahaak67/ShowcaseLayoutCompose/blob/main/app/src/main/java/ly/com/tahaben/showcaselayoutcompose/ui/MainScreen.kt).

### TargetShowcaseLayout Example
For an example of the new TargetShowcaseLayout, check out the [App.kt](https://github.com/tahaak67/ShowcaseLayoutCompose/blob/main/shared/src/commonMain/kotlin/App.kt) file in the shared module.

You can also clone/download this repository and run the demo app to see both layouts in action.



## Contributing

Contributions are always welcome!

## Used By

Showcase Layout is used by:

- [Farhan](https://github.com/tahaak67/Farhan)

Contact me on LinkedIn or open an issue if you used ShowcaseLayout in your app, and you want it added to this list
