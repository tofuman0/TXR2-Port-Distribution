# Tokyo Xtreme Racer 2 Native Port

**Tokyo Xtreme Racer 2 Native Port** is an unofficial fan project by Tofuman.
Tofuman and this project are unaffiliated with Genki. This is a bring-your-own-ROM
release. No original game assets are distributed.

## Native C++ engine

TXR2 Port runs natively in C++20 on Windows, Linux and Android without Dreamcast CPU emulation. These complete functions come directly from the production game code.

<details>
<summary>Smoothing the driving controls</summary>

Moves an input channel toward its target, resets the accumulated response when direction changes and clamps the result to prevent overshoot.

From `src/race_physics.cpp`.

```cpp
void AdvanceRaceControlChannel(RaceControlChannel& channel, std::int32_t target, float step)
{
    RequireFinite(channel.m_AccumulatedStep);
    Require(std::isfinite(step) && step > 0, "Invalid source input response step");
    auto next = channel;
    const float current = static_cast<float>(channel.m_Value);
    if (target > channel.m_Value)
    {
        if (next.m_AccumulatedStep < 0)
        {
            next.m_AccumulatedStep = 0;
        }
        next.m_AccumulatedStep = RoundFloat(next.m_AccumulatedStep + step);
        next.m_Value = ConvertToInt(RoundFloat(current + next.m_AccumulatedStep));
        if (next.m_Value >= target)
        {
            next.m_Value = target;
            next.m_AccumulatedStep = 0;
        }
    }
    else
    {
        if (next.m_AccumulatedStep > 0)
        {
            next.m_AccumulatedStep = 0;
        }
        next.m_AccumulatedStep = RoundFloat(next.m_AccumulatedStep - step);
        next.m_Value = ConvertToInt(RoundFloat(current + next.m_AccumulatedStep));
        if (next.m_Value <= target)
        {
            next.m_Value = target;
            next.m_AccumulatedStep = 0;
        }
    }
    channel = next;
}
```

</details>

<details>
<summary>Converting a PNG into a sticker</summary>

Centre-crops the image, resizes it with area filtering and alpha coverage, then reduces the colours to the sticker palette. Transparent edge colours do not bleed into the result.

From `src/quest_sticker_import.cpp`.

```cpp
QuestStickerImage ConvertQuestStickerImage(const Image& source)
{
    if (source.m_Width == 0 || source.m_Height == 0 || source.m_Width > 2048 || source.m_Height > 2048 ||
        source.m_Rgba.size() != size_t(source.m_Width) * source.m_Height * 4)
    {
        throw std::runtime_error("Invalid sticker image dimensions");
    }
    // Fill the square canvas from the centered square crop. Area filtering in
    // premultiplied alpha avoids bleeding hidden RGB into transparent edges.
    const double side = std::min(source.m_Width, source.m_Height);
    const double originX = (source.m_Width - side) * 0.5;
    const double originY = (source.m_Height - side) * 0.5;
    const double scale = side / 64;
    std::array<uint16_t, 4096> pixels{};
    std::array<bool, 4096> opaque{};
    for (size_t y = 0; y < 64; ++y)
    {
        const double top = originY + y * scale;
        const double bottom = top + scale;
        for (size_t x = 0; x < 64; ++x)
        {
            const double left = originX + x * scale;
            const double right = left + scale;
            double alpha = 0;
            std::array<double, 3> channels{};
            for (uint32_t row = static_cast<uint32_t>(top); row < std::min(source.m_Height,
                static_cast<uint32_t>(std::ceil(bottom))); ++row)
            {
                const double vertical = std::min(bottom, double(row + 1)) - std::max(top, double(row));
                for (uint32_t column = static_cast<uint32_t>(left); column < std::min(source.m_Width,
                    static_cast<uint32_t>(std::ceil(right))); ++column)
                {
                    const double weight = vertical * (std::min(right, double(column + 1)) - std::max(left, double(column)));
                    const size_t offset = (size_t(row) * source.m_Width + column) * 4;
                    const double coverage = weight * source.m_Rgba[offset + 3];
                    alpha += coverage;
                    for (size_t channel = 0; channel < 3; ++channel)
                    {
                        channels[channel] += source.m_Rgba[offset + channel] * coverage;
                    }
                }
            }
            const size_t target = (63 - y) * 64 + x;
            opaque[target] = alpha >= 128 * scale * scale;
            if (opaque[target])
            {
                for (size_t channel = 0; channel < 3; ++channel)
                {
                    const auto component = static_cast<uint16_t>(std::clamp(
                        std::lround(channels[channel] / (alpha * 8)), 0L, 31L));
                    pixels[target] |= static_cast<uint16_t>(component << ((2 - channel) * 5));
                }
            }
        }
    }
    QuestStickerImage image;
    for (size_t index = 1; index < image.m_Palette.size(); ++index)
    {
        image.m_Palette[index] = { 255, 0, 0, 0 };
    }
    QuantizeSticker(image, pixels, opaque);
    return image;
}
```

</details>

<details>
<summary>Validating the Time Attack route</summary>

Tracks mandatory sections in order. Crossing a later section cannot advance the route until the player passes the next required checkpoint.

From `src/race_time_attack.cpp`.

```cpp
bool PassedRouteCheckpoints(RaceTimeAttackState& state, const RaceTimeAttackGlobals& globals,
    TrackPosition position)
{
    if (state.m_State10 != 25 || globals.m_Course != 4)
    {
        return true;
    }

    const auto& route = globals.m_Direction == 0 ? ExpresswayFrom466 : ExpresswayFrom186;
    if (state.m_NextCheckpoint >= route.size())
    {
        return true;
    }

    const auto& checkpoint = route[state.m_NextCheckpoint];
    const bool onSection = position.m_Road >= checkpoint.m_FirstRoad && position.m_Road <= checkpoint.m_LastRoad;
    const bool before = onSection && position.m_Offset < checkpoint.m_Sample;
    if (state.m_BeforeCheckpoint && onSection && !before)
    {
        state.m_NextCheckpoint++;
    }
    state.m_BeforeCheckpoint = before;
    return state.m_NextCheckpoint == route.size();
}
```

</details>

## Documentation

Explore cars, rivals, courses, and game mechanics in the [TXR2 documentation](https://tofuman0.github.io/txr2-documentation/).

## Downloads

Version **2027.0.7.460**

Built from `798e0f63b73b24ba80860e4e007f354d6622c8b9`.

| Platform | Download | SHA-256 |
| --- | --- | --- |
| Windows x64 | [txr2-2027.0.7.460-Windows-x64.zip](downloads/txr2-2027.0.7.460-Windows-x64.zip) | `2565a007adfd4c6d3bfc6dca8b3bfaedda21ac909e676b8d9f905738bd913e28` |
| Linux x64 | [txr2-2027.0.7.460-Linux-x64.zip](downloads/txr2-2027.0.7.460-Linux-x64.zip) | `e8a6d80a88c5ff1c19cc3f76d0021d07ef394db362fbe4fdc5e10d5dd6511069` |
| Android ARM64 | [txr2-2027.0.7.460-Android-arm64-v8a.apk](downloads/txr2-2027.0.7.460-Android-arm64-v8a.apk) | `792da818547dec952d227691127f5e98e405e4584a6734096bbf5fd2bf8c7545` |

## This build

- **0.7 — Quest complete:** a Windows player reported 100% Quest completion and all achievements, complementing the existing progression, ending and save/reload checks. Wider original-feature and cross-platform release qualification continues.
- Controller shortcuts add rival warps and instant wins, including during battle countdowns.
- Android adds touch cheat activation and a paused rival-warp menu, with centred text using the normal pause menu font and fixes for taps on options and OK/Back.
- Android rear-light and licence-plate depth flicker fixes are included.
- Dry asphalt uses a rougher, more diffuse reflection and lighting response.

## Getting started

**Android ARM64** — Download and open the APK. If prompted, allow installation from your browser or file manager. Extract your own US Dreamcast disc (`T40211N V1.002`) on a computer, copy the extracted files to your device and select their folder on first launch. You can select an existing extracted folder already on your phone.

For a new installation or a normal update, use **TXR2**. Install updates over the existing app to keep your progress. Keep the older Android app installed if it contains progress you need. Separate installations do not share saves automatically.

**Options > Data Transfer** opens the Android file picker. Importing a backup replaces all progress after confirmation. The game first saves a copy of the current profile in **Downloads/TXR2**, keeps your device settings and restarts automatically.

**Windows and Linux** — Download and extract the ZIP for your operating system. Place your own extracted
game files directly in `data` beside the executable. The bundled Dreamcast
Disc Extractor is in `Disc Extractor`. Choose your disc image as ROM In and
the game's `data` folder as Data Out. Use the supported US
Dreamcast release `T40211N V1.002`. The port runs without `1ST_READ.BIN` or `IP.BIN`.
Launch `txr2.exe` on Windows or `./txr2` on
Linux. A Vulkan-capable graphics driver is required. Linux also requires the OpenSSL 3 runtime (`libcrypto.so.3`). To use a different folder,
pass `--rom-dir <path>`.

## Cheats

### Enable a cheat save

On Quest's **New Game / Load Game** screen:

- **Controller:** hold both triggers while confirming **New Game**.
- **Keyboard defaults:** hold **Q + E** and press **Space** to confirm **New Game**.
- **Android touch:** hold **three fingers for 0.5 seconds** to toggle cheat mode, then choose **New Game**. The red border shows it is enabled; repeat the hold to turn it off.

Loading an existing save retains its saved cheat state. This gesture applies to a new game. **Cheat-enabled saves cannot unlock achievements.** Cheat use is recorded in the run/save history.

### Keyboard and controller

Keyboard controls below use the defaults. Controllers work on Windows, Linux and Android. **R3** is the right-stick click; **RB/LB** are the right/left shoulders (R1/L1 on PlayStation controllers).

| Action | Keyboard | Controller |
| --- | --- | --- |
| Warp behind a rival | **3** | Hold **R3 + RB**, then press **D-pad Left** |
| Warp ahead of a rival | **4** | Hold **R3 + RB**, then press **D-pad Right** |
| Instant win in a battle or countdown | **F7** | Hold **R3 + RB**, then press **LB** |
| Hyperspeed forwards | Hold **1** | Hold **L3** |
| Hyperspeed against traffic | Hold **2** | Hold **R3** |

Release the chord buttons before using their ordinary actions again. Rival warps require Quest cruising, an eligible rival and safe placement; they are unavailable during a battle. Instant win applies to Quest and Quick Race battles. For command-line testing, `--cheats-enabled` enables cheats for the current run.

### Android touch

With cheats enabled:

- **Quick three-finger tap:** instant win during a battle or its countdown.
- **Three-finger hold for 0.5 seconds while driving:** pause and open **Rival warp**.
- **Tap an available warp option once:** activate it on release. The bottom **OK** and **Back** icons and labels are also tappable.

Unavailable warps are greyed out. A warp resumes through the normal pause transition; Back returns to the ordinary pause menu. Moving the fingers or adding a fourth cancels the three-finger gesture.

## Command-line arguments

| Arguments | Purpose |
| --- | --- |
| `--rom-dir <path>` | Use extracted game files from a different folder. |
| `--settings <path>` | Use a different settings file. |
| `--log-level error\|info\|verbose` | Set logging detail. Release defaults to `error`. |
| `--cheats-enabled` | Enable test cheats, including hold 1 or 2 for hyperspeed. |
| `--help`, `--platform-smoke` | Print usage or run platform diagnostics. Use alone. |
| `--validate`, `--list-resources`, `--resource-id <decimal-or-hex>` | Validate game files, list resources or inspect a resource. Choose one operation. |
| `--graphics-test`, `--graphics-test-motion` | Open Graphics Test in its standard or repeatable motion mode. |
| `--graphics-test-seed <N>`, `--graphics-test-frames <N>` | Set the test seed or stop after a fixed number of frames. |
| `--capture <image.png>` | Write a PNG capture in a supported test mode. |
| `--model-viewer` | Open the model viewer. Press B to return. |
| `--capture-car <ID>`, `--capture-rival <ID>` | Capture one model with `--capture`. Use `all` and `--capture-dir <path>` for the full set. |
| `--skip-splashscreens` | Start at the title screen. |
| `--battle-entrance-test` | Open the battle entrance diagnostic. |
| `--native-vulkan-startup` | Run the native startup diagnostic. Use with `--title-frames <N>` or `--graphics-test-frames <N>`. |
| `--preview-quest-reveal` | Play the standalone Quest reveal. |
| `--title-frames <N>` | Limit title frames for automated testing. |
| `--frontend-script <path>`, `--frontend-capture-dir <path>` | Run scripted frontend input and set its PNG output folder. |
| `--startup-capture-dir <path>`, `--startup-report-dir <path>` | Set startup test capture and report folders. |
| `--startup-test-delay-ms <N>`, `--startup-test-quit-ms <N>` | Delay startup preparation or quit after a test interval. |
| `--play`, `--preview-quest-course` | Compatibility flags. Both allow normal startup. |

In Graphics Test, F10 toggles the fixed Genki reflection target in the
adjacent lane. The target starts hidden.

## Community testing

Useful checkpoints are the first team and save/reload, the first boss and new areas,
Wanderer requirements, and ending/restart. Please report the build version,
platform, steps, expected and actual behaviour, and an affected save and log.
Say whether cheats were enabled. Fresh, cheats-off playthroughs provide the most
useful normal progression coverage. Do not upload ROMs or original game assets.

## Screenshots

![Port startup splash](screenshots/startup.png)

![Quest garage](screenshots/garage.png)

![Drone Chase replay with custom wheel colours](screenshots/gameplay.png)

![Contracts in the Parking Area](screenshots/contracts.png)

![Native contract countdown](screenshots/contracts-hud.png)
