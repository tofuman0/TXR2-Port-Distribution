# Tokyo Xtreme Racer 2 Native Port

**Tokyo Xtreme Racer 2 Native Port** is an unofficial fan project by Tofuman.
Tofuman and this project are unaffiliated with Genki. This is a bring-your-own-ROM
release. No original game assets are distributed.

## Native C++ engine

TXR2 Port runs natively in C++20 on Windows and Linux without Dreamcast CPU
emulation. These examples are taken directly from the production game code.

<details>
<summary>Buying car upgrades</summary>

The parts shop checks availability, existing ownership and credits before granting a part.

```cpp
QuestPartPurchaseResult QuestPartsSession::Buy(QuestPartSelection selection,
    std::span<uint8_t, QuestProgressBlockBytes> progress)
{
    const auto offer = GetOffer(selection);
    if (!offer)
    {
        return QuestPartPurchaseResult::Unavailable;
    }
    if (offer->m_Owned)
    {
        return QuestPartPurchaseResult::AlreadyOwned;
    }

    if (!DeductCredits(progress, offer->m_Price))
    {
        return QuestPartPurchaseResult::InsufficientCredits;
    }
    return Grant(selection);
}
```

</details>

<details>
<summary>Previewing modifications safely</summary>

The garage applies the candidate part to a copy, keeping the fitted car unchanged until the player confirms.

```cpp
std::optional<QuestCarRecord> QuestPartsSession::GetPartPreview(QuestPartSelection selection,
    std::optional<uint8_t> wheelSetting) const
{
    if (!GetOffer(selection) || (wheelSetting && (!IsWheel(selection) || *wheelSetting > 4)))
    {
        return {};
    }

    // 061480 temporarily applies the candidate to the workspace and
    // restores the fitted state after updating the preview.
    auto preview = m_Car;
    const auto& fields = *FindPartFields(selection);
    preview.m_Bytes[fields.m_Installed] = static_cast<uint8_t>(selection.m_Variant);
    if (wheelSetting)
    {
        preview.m_Bytes[WheelOffset] = *wheelSetting;
    }
    return preview;
}
```

</details>

<details>
<summary>Battle rewards</summary>

Battle payouts combine remaining SP, distance, rival priority and encounter history using the recovered game rules.

```cpp
BattleAward Battle::CalculateAward(const BattleResult& result, const BattleAwardRules& rules)
{
    constexpr std::array TypeMultipliers{ 0, 1, 2, 3, 3, 4, 5, 3, 0, 0 }; // 0B54C8
    const int32_t typeIndex = -int32_t(rules.m_RivalType);
    if (typeIndex < 0 || static_cast<std::size_t>(typeIndex) >= TypeMultipliers.size() ||
        result.m_PlayerSp < 0 || result.m_PlayerSp > 5000000)
    {
        throw std::invalid_argument("Invalid battle award rival type or SP");
    }

    const auto components = CalculateAwardComponents(result.m_Distance, result.m_PlayerSp,
        result.m_Outcome == BattleOutcome::Win);
    BattleAward award{};
    award.m_SpThousandths = components.m_SpThousandths;
    award.m_SpComponent = components.m_SpComponent;
    award.m_RawDistance = components.m_RawDistance;
    award.m_DistanceComponent = components.m_DistanceComponent;
    if (result.m_Outcome == BattleOutcome::Win)
    {
        award.m_ResultMultiplier = rules.m_Defeated ? 2 : rules.m_Encountered ? 4 : 5;
    }

    award.m_RivalComponent = (int32_t(rules.m_RivalPriority) + 1) * 2000;
    award.m_AdjustedSpComponent =
        static_cast<int32_t>(float(award.m_SpComponent) * (rules.m_SpBonus ? 1.5f : 1.0f)) / 100 * 100;
    award.m_TypeMultiplier = TypeMultipliers[static_cast<std::size_t>(typeIndex)];
    const float total = std::fma(float(award.m_RivalComponent), float(award.m_ResultMultiplier),
        float(award.m_AdjustedSpComponent)) + float(award.m_DistanceComponent);
    award.m_Cp = (static_cast<int32_t>(total) / 100) * award.m_TypeMultiplier;
    return award;
}
```

</details>

## Documentation

Explore cars, rivals, courses, and game mechanics in the [TXR2 documentation](https://tofuman0.github.io/txr2-documentation/).

## Downloads

Version **2026.0.6.291**
Build revision: `1da5070bf0b801549bc6299bdcd7c00657f2254a`.

| Platform | ZIP | SHA-256 |
| --- | --- | --- |
| Windows x64 | [txr2-2026.0.6.291-Windows-x64.zip](downloads/txr2-2026.0.6.291-Windows-x64.zip) | `2bc59fa8d9c93efd7f83b5815b6ef3d2e6ebdcb794d76107cf9efad3d8dba144` |
| Linux x64 | [txr2-2026.0.6.291-Linux-x64.zip](downloads/txr2-2026.0.6.291-Linux-x64.zip) | `6c63014eb20096b5ba567f15852c56d55d0dc85ff3cd1ee2148d184fed4e7a81` |

## This build

Changes since **2026.0.6.288**, including updates previously published in 6.289 and 6.290.

### Achievements

- Added the achievement system with 60 achievements, progress bars, secrets, unlock dates and individual antialiased icons.
- Added independent authenticated profile storage, save ownership checks, backups and cheat eligibility checks.
- Added the achievement overlay, Default/Name/Unlock Date sorting, and locked-first default ordering.
- Added animated unlock notifications using Sound Test SFX 14 with a 25% volume boost, respecting master volume and mute.
- Clean completed Quest battles now confirm achievements immediately.
- Opening achievements lowers music to 25% and pauses gameplay SFX.
- Improved text sizing, descriptions, spacing, icon presentation and panel layout.
- Added stock-car wins, racing earnings, battle challenges, team and Wanderer milestones, car mileage through 5,000 km, and more. Team milestones retain every distinct member and leader defeated across Keep Garage on the same save.

### Gameplay and saves

- Added an independent autosave checkpoint after winning a Quest battle.
- Added a bindable horn (H / LB / L1), including recording and playback in replays.
- Implemented original vibration patterns through both controller motors, respecting the vibration setting.
- Odometer and trip now follow the selected miles/kilometres setting.
- Improved save-name entry and editing.
- Corrected save-card day statistics and warning positioning.

### Quest and traffic

- Fixed terminal-exit detection while preserving driving through the exit fade.
- Added recovery for the missing selected-road closure error and recovered additional junction-closure status handling.
- Corrected C1 fork lane requests and added rival merge yielding.
- Restored original wrong-way automatic takeover behaviour.
- Added course-texture refreshes after Quest replays to mitigate intermittent texture corruption.

### Quick Race

- Fixed yellow-barrier collisions.
- Added direct Next Round continuation.
- Preserved SP between rounds and extended the displayed round count to 999.

### Options, presentation and builds

- Added VSync and frame-rate limit options, with frame-pacing adjustments.
- Applied custom HUD colours consistently to battle frames and SP displays.
- Added all 192 game SFX to Sound Test, numbered 1–192.
- Improved Sound Config sizing and scrollbar spacing.
- Reduced embedded shader size in Release executables.
- Made development checks opt-in and consolidated test runners/output.

### Known limitations

The replay texture mitigation needs longer gameplay confirmation; the underlying intermittent corruption is not proven resolved. Rival catch-up investigation remains open. Physical controller vibration and full normal-play coverage remain unverified. Linux WSL/software-renderer checks do not establish native Linux hardware, audio/controller or performance qualification.

### Package verification

Both Release packages passed final archive audits, platform smoke and intro-to-title checks with `1ST_READ.BIN` and `IP.BIN` absent. Linux checks used WSL with a software Vulkan renderer and dummy audio. Full native Linux gameplay, controller/audio hardware and performance qualification remain open.

## Getting started

Download and extract the ZIP for your operating system. Place your own extracted
game files directly in `data` beside the executable. The bundled Dreamcast
Disc Extractor is in `Disc Extractor`. Choose your disc image as ROM In and
the game's `data` folder as Data Out. Use the supported US
Dreamcast release `T40211N V1.002`. The port runs without `1ST_READ.BIN` or `IP.BIN`.
Launch `txr2.exe` on Windows or `./txr2` on
Linux. A Vulkan-capable graphics driver is required. Linux also requires the OpenSSL 3 runtime (`libcrypto.so.3`). To use a different folder,
pass `--rom-dir <path>`.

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
| `--battle-entrance-test` | Open the battle entrance diagnostic. |
| `--preview-quest-reveal` | Play the standalone Quest reveal. |
| `--title-frames <N>` | Limit title frames for automated testing. |
| `--frontend-script <path>`, `--frontend-capture-dir <path>` | Run scripted frontend input and set its PNG output folder. |
| `--startup-capture-dir <path>`, `--startup-report-dir <path>` | Set startup test capture and report folders. |
| `--startup-test-delay-ms <N>`, `--startup-test-quit-ms <N>` | Delay startup preparation or quit after a test interval. |
| `--play`, `--preview-quest-course` | Compatibility flags. Both allow normal startup. |

In Quick Race or Quest, press F7 during GO to use instant win with cheats enabled.
Using it marks the run as cheated.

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

![Snowy road and New Year fireworks](screenshots/gameplay.png)
