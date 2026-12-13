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

Version **2026.0.6.377**
Build revision: `f69f40158a114a9491bbe182a55917f2897600f7`.

| Platform | ZIP | SHA-256 |
| --- | --- | --- |
| Windows x64 | [txr2-2026.0.6.377-Windows-x64.zip](downloads/txr2-2026.0.6.377-Windows-x64.zip) | `3480b5ddf3937f3f445803d5587a7dee46e412cfbc1cc4114230c059509d5b13` |
| Linux x64 | [txr2-2026.0.6.377-Linux-x64.zip](downloads/txr2-2026.0.6.377-Linux-x64.zip) | `3d5366607a37b538daa5271ca45500a70aad691b49fc0232a529039d50bd504e` |

## This build

Optional Parking Area Contracts are now available in normal Quest play.

- Eight contract types pay CP, with one active contract across all PAs.
- Three persistent offers, starter eligibility, requirements/rank/reward details, completed markers and Default/CP sorting.
- Native driving, contact, battle and directional road gates supply progress. Time Trial uses the native countdown above the speedometer; battle entry ends its attempt.
- Automatic CP settlement and contract history are authenticated and saved together, with safe retries and compatibility for older careers.
- Shared Menu, PlayStation button artwork, selected contract icons and the approved smoothed HUD text.
- Includes the post-356 gauntlet, rival entrance/recovery, Assist/HUD, nearby streetlight, Quest progression, PA reward/shop and lighting fixes.

### Known limits

This remains a 0.6 development build. Parking Area challenge replay recording remains paused during its storage redesign. Contracts bind the existing Komatugawa PA; no new PA entrances are added. Android remains outside distribution. Android Contracts touch and physical-phone performance remain unqualified. Broader Quest progression and native Linux hardware/controller/audio coverage remain open.

### Package qualification

Both final ZIPs passed package audits, version checks, platform smoke and normal intro-to-title startup with 1ST_READ.BIN and IP.BIN physically absent. Developer aura and PA replay diagnostics are disabled. Linux uses the system OpenSSL 3 runtime; its qualification used WSL, software Vulkan, Xvfb and dummy audio. Both Linux programs have mode 0755. The extractor files match upstream v0.1.1. Native physical checks cover all eight contract types and every timed/precision route tier; source, save, settlement, Menu and HUD regressions pass.

The matched desktop active/inactive performance receipt is recorded in the source qualification notes. The Android emulator and all build jobs were stopped for those measurements. The source review and signing-secret audits passed. An unrelated pre-existing generic Menu visitor-count fixture remains recorded separately.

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
| `--model-viewer` | Open the model viewer. Press B to return. |
| `--capture-car <ID>`, `--capture-rival <ID>` | Capture one model with `--capture`. Use `all` and `--capture-dir <path>` for the full set. |
| `--skip-splashscreens` | Start at the title screen. |
| `--battle-entrance-test` | Open the battle entrance diagnostic. |
| `--native-vulkan-startup` | Run the native startup diagnostic. Use with `--title-frames <N>` or `--graphics-test-frames <N>`. |
| `--native-vulkan-startup` | Run the native startup diagnostic. Use with `--title-frames <N>` or `--graphics-test-frames <N>`. |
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

![Drone Chase replay with custom wheel colours](screenshots/gameplay.png)

![Contracts in the Parking Area](screenshots/contracts.png)

![Native contract countdown](screenshots/contracts-hud.png)
