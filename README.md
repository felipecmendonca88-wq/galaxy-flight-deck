# Galaxy Flight Deck

[English](#english) · [Português (Brasil)](#português-brasil) · [Responsive layout](#responsive-layout-and-windowed-use) / [Layout responsivo](#layout-responsivo-e-uso-em-janela) · [Tablet mode](#tablet-mode) / [Modo tablet](#usar-no-tablet) · [Changelog / Histórico de mudanças](CHANGELOG.md)

## English

**A project by Hiddan.**

> **Unofficial fan project.** GFD is independently developed and is not affiliated with, sponsored by, or endorsed by Cloud Imperium or RSI. Star Citizen brands, ships, and other elements belong to their respective owners. Visit the [official Star Citizen website](https://robertsspaceindustries.com/).

> **Before downloading:** This is an experimental release. Specific authorization for the telemetry integration and redistribution of the Complete edition's ship models has not been confirmed. See [Rights and permissions](#rights-and-permissions). These notices do not replace any required permissions.

**Your Star Citizen instrument panel in a resizable browser window.**

**Galaxy Flight Deck (GFD)** is a local dashboard with an English and Brazilian Portuguese interface. In flight, it brings together instruments, system status, and a 3D view of your ship. As a gunner, it prioritizes station weapons, power, and readiness. On foot or in EVA, it automatically switches to the available player readings. It runs in your browser on a monitor or tablet, with key readings up front and a look that follows the ship manufacturer.

### Windows downloads

| Edition | ZIP size | Ship models | Download |
| --- | --- | --- | --- |
| **Lite (Leve)** | **22.6 MB** | **None included.** The model downloads the first time its ship is identified and is then cached. | **[Download Lite](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/download/v0.7.1-beta/Galaxy-Flight-Deck-Leve-Windows.zip)** |
| **Complete (Completa)** | **730.9 MB** | **251 models** in the `Modelos` folder next to the executable. Uses local files first; an internet connection may be needed for a missing model. | **[Download Complete](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/download/v0.7.1-beta/Galaxy-Flight-Deck-Completa-Windows.zip)** |

Both editions use the same program, with **no ship models embedded in the EXE**. Both include the generic player avatar, catalog, fonts, and interface. Lite also excludes the 12 models included in beta.1.

**[Release history](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases)** · **[ZIP checksums](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/download/v0.7.1-beta/SHA256.txt)** · **[List of 251 models and hashes](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/download/v0.7.1-beta/MODELOS-Completa.json)**

**New in `0.7.1-beta`** — Both editions have a redesigned Windows launcher with a dark sidebar. Select **Dashboard** to reopen the panel in your browser, **Tablet** to share it, or **Settings** to see the local address and telemetry setup instructions. The launcher shows the app version and the status of telemetry and tablet access. Tablet access continues to use the [saved password](#tablet-mode). The portable dashboard runs on the PC without installing Python. Windows may request administrator approval when enabling tablet access.

![GFD in ship mode: F7A Hornet Mk II, instruments, weapons, countermeasures, and flight assists](docs/images/01-painel-anvil.jpg)

*Ship mode with the Anvil theme. All screenshots in this README show simulated data, as marked in the images. Appearance may vary with the version and fonts available on the computer.*

### Getting started

#### Requirements

- A 64-bit Windows PC with Star Citizen installed.
- A game build that exposes the local telemetry API.
- A WebGL-capable browser for 3D models.
- For tablet access, connect the tablet to the same trusted local network as the PC.
- An internet connection to download the program. Lite also downloads uncached ship models on first use. Complete includes all 251 catalog models and only needs a connection for a model if the local file is missing and there is no cached copy.

#### First run

1. Choose **Lite** or **Complete** under [Windows downloads](#windows-downloads) and extract the entire ZIP. For Complete, keep the **Modelos** folder next to **Galaxy Flight Deck.exe**.
2. Open **Galaxy Flight Deck.exe**.
3. On first setup, the launcher enables telemetry for your Windows user.
4. **Fully close Star Citizen and the RSI Launcher**, including the launcher icon in the system tray. Open the launcher again and enter the game to apply the setting.
5. The dashboard opens in your PC browser. Resize the window, press **F11** to fill the monitor, or follow the [tablet setup](#tablet-mode).
6. Keep the GFD launcher window open while using the panel. Its exit button stops the server it started.

If the browser does not open automatically, visit **<http://127.0.0.1:8420/>** on the same computer.

The first-run setup persists the `GRPC_CLIENT_SERVER_ENABLED=true` environment variable for your Windows user only. You do not need to repeat this each time you open the dashboard.

### Responsive layout and windowed use

The dashboard adapts as you resize the browser. Instruments and the 3D view sit side by side on wide and 21:9 ultrawide screens. On tall screens, including 9:21 portrait ultrawide, primary readings come first and the ship model sits below. Compact windows keep the main readings up front and let you scroll to the remaining sections.

To pin the browser window above other windows, enable Microsoft PowerToys **Always On Top**, focus the GFD window, and press **Win + Ctrl + T**. In-game overlay testing is pending. [Microsoft PowerToys documentation](https://learn.microsoft.com/en-us/windows/powertoys/always-on-top)

[View the 9:21 dashboard at 1080 × 2520 with simulated telemetry](docs/images/18-ultrawide-vertical-pt.jpg)

### Tablet mode

1. Connect the tablet to the same trusted local network as the Windows PC running Star Citizen and GFD. The PC can use Ethernet while the tablet uses Wi-Fi.
2. In the GFD launcher, select **Use on tablet**, choose the network adapter, and select **Enable access**. If Windows marks the network as Public, confirm that you trust it. Approve the Windows Firewall prompt if it appears.
3. Scan the QR code with the tablet camera or enter the displayed `http://` address in its browser. Use `gfd` and the password shown on the PC.
4. Keep the sharing window open. Select **Disable access** or close that window to end the session.

GFD creates a password on first activation and protects it in your Windows profile. Closing the sharing window ends the read-only session. The password stays the same when you enable access again or reopen GFD under the same Windows user. If your tablet browser offers to save the login, save it for the same address.

The Windows Firewall rule is scoped to GFD, its TCP port, the selected adapter, network profile, and local subnet.

**Known issue in 0.7.1-beta** — The launcher’s **Passphrase** card still reads **Not configured** after activation. Use the password displayed in **Use on tablet**.

The screenshots show the Brazilian Portuguese interface from an earlier release. The address and password are examples, and the dashboard uses simulated telemetry.

![Choose the PC network adapter and enable tablet access](docs/images/15-tablet-selecao-rede.jpg)

![Scan the QR code to open GFD on the tablet](docs/images/16-tablet-qr-code.jpg)

![Tablet dashboard in Approach mode with simulated telemetry](docs/images/17-tablet-aproximacao.png)

[Portuguese tablet guide](#usar-no-tablet) · [Tablet release notes](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/tag/v0.6.1)

### Dashboard language

The launcher and dashboard follow the **Windows display language**: English when Windows is set to English, Brazilian Portuguese otherwise. In the browser dashboard settings (⚙), choose **Automatic (Windows)**, **Português**, or **English**. The dashboard remembers your manual choice in that browser.

### How GFD follows you

| In-game situation | Dashboard behavior |
| --- | --- |
| Seated in an identified ship, outside Gunner mode | Shows flight instruments, systems, the 3D ship model, and the manufacturer's theme. |
| Seated with the GUNNER role in an identified ship | Prioritizes station weapons, power, and readiness, with shared ship data below. |
| On foot | Shows available personal readings and a standing placeholder avatar. |
| In EVA | Keeps the personal dashboard and uses the illustrative EVA pose. |
| Health explicitly reads zero | Shows the zero-health state with the avatar lying down. It does not distinguish incapacitation from permanent death. |
| Disconnected or insufficient data | Shows a waiting screen and does not present demo data as real readings. |

Modes switch automatically. When you leave the seat or change ships, GFD clears previous readings as appropriate so data from different ships does not get mixed.

### Automatic Gunner module — beta.5

**Included in both current downloads: Lite and Complete.** When the game identifies your role as **GUNNER** while seated in an identified ship, GFD automatically opens the gunner station.

- Station weapons take priority. Each weapon has separate **power** and **readiness** indicators. The summary counts only weapons with both confirmed; unknown readings are identified separately.
- The roster is scoped by ship, role, and seat. Changing turrets clears the old station list; temporary missing readings do not imply destruction.
- The real 3D ship model, RADR/MISL alerts, and ship systems are shared with Flight. Speed, altitude, and radar height move to a compact bottom strip. Recognized seat position tokens receive a friendly name.
- Manufacturer themes, English/Portuguese localization, reduced motion, and responsive layout use the same components as the other screens.
- Approach cannot replace Gunner. Returning to the pilot seat restores Flight or Approach according to telemetry. On foot, EVA, zero health, and loss of signal retain their existing behavior.
- No aiming reticle, target data, turret angles, ammunition estimates, or firing controls are added. Readiness does not establish that ammunition is available or that a shot was fired.

![Gunner station in English: Ironclad, two weapons, ship systems and shared instruments; simulated telemetry](docs/images/11-gunner-en-1920.png)

*Actual implemented interface rendered with simulated telemetry, not the generated concept image. Two Shredder S3 weapons are powered and ready in this example. The active missile warning is simulated independently.*

The GUNNER role, the Ironclad forward turret seat, and two Shredder S3 weapons were observed in 60 real API packets. The interface and automatic transitions were validated with simulated telemetry. **43 JavaScript tests, 49 Python tests, ten browser configurations, and the executable self-tests for both editions passed.** See the [bilingual Gunner validation report](docs/gunner-validation.md) and [changelog](CHANGELOG.md#english).

### Flight instruments

Ship mode highlights **speed** and **altitude**. Depending on game data, it also shows:

- **Radar altitude** in a separate card from primary altitude.
- **Heading**, with a compass and cardinal direction.
- **Vertical speed**, including whether you are climbing or descending.
- **G-force**.
- **Speed history** for the last 60 seconds.
- **Hydrogen and boost reserves**.
- **Quantum fuel**, when the game reports it.
- Available flight states such as Coupled mode and landing gear.

Hydrogen and boost show **—** until the first reading. If the game stops reporting them while you remain in the same ship, the dashboard may keep the previous value marked as the last reading. Leaving the seat or changing ships clears it.

**QDRV** reports the quantum drive state. It does not by itself confirm quantum travel or a jump-point transit.

The **landing gear indicator flashes red** when **radar altitude is below 100 m** and the gear is not fully down. The warning stops when the gear is fully down or radar altitude is no longer below the threshold. It does not trigger at exactly 100 m, without valid radar altitude, or when the gear state is unknown. Primary altitude is not used as a substitute.

This rule was checked using simulated telemetry. The radar altitude reading still needs an in-flight comparison on the installed build.

### Automatic Approach module

**Included in both current ZIP downloads: Lite and Complete.** Approach is a separate automatic module. The existing Flight module keeps its layout and resumes when Approach ends.

- **Enter:** outside Gunner mode, seated in an identified ship, with valid radar height **below 150 m** and a valid negative vertical speed (descending).
- **Stay:** leveling off, climbing, losing only the vertical-speed reading, or moving between **150 and 180 m inclusive** keeps an already active Approach module open.
- **Leave:** radar height **above 180 m**, unavailable or expired radar height, a ship change, leaving the seat, or disconnection. Primary altitude never substitutes for radar height, and previous-ship readings are not reused.

Radar height becomes the largest number, next to vertical speed, its unit, arrow, and reported direction. Zero shows level flight; an unavailable value shows no climb or descent. A full-width landing gear strip shows **UP**, **IN TRANSIT**, **DOWN**, or **NO DATA**, based on telemetry. Known gear that is not fully down is amber until the existing independent warning rule applies: red **strictly below 100 m**, never at exactly 100 m, with fully lowered gear, or with unknown gear state. The same gear indicator is reused; no second alert is added.

Heading stays compact at the top. Speed and primary altitude move to a secondary row; the smaller 3D model retains its controls, with reserves, systems, and assists below. Active ship warnings remain visible. Manufacturer colors and typography, English/Portuguese localization, reduced-motion preferences, and narrow-screen reflow are preserved. The olive color in this screenshot belongs to the Anvil theme.

![Approach in English at 1920×1080, with simulated telemetry](docs/images/06-approach-en-1920.png)

*Beta.4 screenshot using simulated telemetry: radar height 128 m, descent 4.2 m/s, gear up in amber, and the landing gear warning inactive. Red RADAR/MISSILE indicators are separate simulated active ship warnings. No mockup image is used as a background.*

Beta.4 Approach validation: **39 JavaScript tests**, **49 Python tests**, and **five browser configurations** passed, covering English and Portuguese at 1920×1080 and 1366×768, a narrow screen, reduced motion, threshold transitions, missing readings, and manufacturer changes. Both packaged executables also passed their simulated-gRPC self-tests; packaged dashboard hashes match the tested source, and ZIP integrity and 0/251 model counts were verified. See the [bilingual validation report and screenshots](docs/approach-validation.md) and [changelog](CHANGELOG.md#english). Radar readings, vertical-speed sign, gear transitions, and automatic module changes still require comparison during a real flight on the installed game build.

### Systems and flight assists

#### Ship systems

GFD displays the reported states of engines, weapons, shields, cooling, radar, life support, and the quantum drive. A system may show as on, off, or without a reading, depending on what the game sends.

This release does not assign power pips or let you switch these systems on or off from the dashboard.

#### Flight assists

The dashboard shows Coupled, G-safe, ESP, Cruise, the speed limiter, proximity and landing assists, gravity compensation, stability, wind compensation, Core, and command mode.

| State | Meaning |
| --- | --- |
| **Active** | The game reports the assist as active. |
| **Standby** | The assist is enabled but not reported as active. |
| **Disabled** | The reported signals indicate the assist is disabled and inactive. |
| **No reading** | There is not enough information to determine its state. |

These signals can remain active with the engines off. They do not establish that a force is being applied to the ship at that moment.

### Weapons, countermeasures, and alerts

#### Identified weapons

Above the 3D model, the dashboard groups identified weapons by name and count. Each weapon has its own power indicator: **ON**, **OFF**, or unknown, depending on the reading.

A weapon that temporarily disappears from telemetry is not treated as destroyed. The dashboard may retain its identity and mark its current state as unknown. The API does not provide ammunition, individual condition, or mount position for this view.

#### Countermeasures

Remaining **decoy** and **noise** counts appear next to the 3D model when the game reports them. The dashboard does not infer a percentage or maximum capacity.

#### Radar, missile, and impact alerts

Radar and missile indicators in the 3D area follow alerts from the game. The missile indicator can be steady or blink depending on the reported state. These indicators do not reveal the attacker's identity or distance.

When the API reports a new **HIT** transition, the model can briefly flash red. It signals the reported event and does not measure damage or identify which part was hit. Hits not reported through this indicator do not trigger the effect.

### 3D ship model

GFD identifies your ship from the internal class reported by the game, regardless of the name you gave it. The catalog includes **251 GLB models** from FleetYards / CIG.

- Drag to rotate the model, or use the scroll wheel to zoom.
- Switch among perspective, top, and aft views. Top is the default.
- Enable automatic rotation if desired.

**Lite:** No ship model files are included. When a ship is first identified and its model is not already cached, GFD downloads the model and keeps it in the cache.

**Complete:** The **251 catalog models** are included in the `Modelos` folder next to the executable. GFD uses those local files first. If a file is missing and there is no cached copy, it can download the model into the cache.

Both editions reuse the existing cache. Lite does not remove already downloaded models. Ship models are stored outside the executable in both editions; the illustrative human avatar is still included.

The model is a visual reference. It does not track the ship's actual orientation or show damage by part. A catalog entry does not mean the model was validated on every game build. If a model cannot be loaded, the dashboard reports the problem and lets you retry.

### Manufacturer themes

The identified ship sets the dashboard's colors, visual accents, and font profiles. There are themes for **RSI, ARGO, Gatac, Anvil, Aegis, Drake, Crusader, Origin, MISC, Mirai, Banu, Esperia, Tumbril, Consolidated Outland, and Aopoa**. The Prowler and Prowler Utility have their own red variant. Unknown ship classes use a neutral theme.

The palettes are GFD's own visual interpretations and remain provisional until checked against cockpit screenshots from a known build. Fonts fall back to local alternatives if the preferred family is not installed. Themes preserve the meaning of warnings and alerts.

#### RSI / Galaxy

![GFD with the blue RSI theme and a 3D Galaxy model](docs/images/02-tema-rsi.jpg)

#### Gatac / Syulen

![GFD with the purple Gatac theme and a 3D Syulen model](docs/images/03-tema-gatac.jpg)

### Player mode: on foot and in EVA

Outside the ship seat, GFD shows available personal readings:

- **Health and oxygen**.
- **Heart rate and body temperature**.
- **Nutrition and hydration**.
- **UEC balance**, when reported.
- **Outside temperature and gravity**.
- **Whether the atmosphere is breathable**, when known.
- **Pressure and radiation**, when reported, shown to two decimal places with a note that the units have yet to be validated.

![GFD in player mode, showing vital signs, a 3D human avatar, and environmental data](docs/images/04-modo-jogador.jpg)

The generic 3D human avatar illustrates the on-foot, EVA, and zero-health states. It does not reproduce your character's appearance, armor, limb injuries, or actual body position. Drag the avatar to rotate it or double-click to reset the view.

When two valid readings show a **drop in health**, the avatar flashes red twice over one second and returns to its normal color. The initial reading, healing, repeated packets, and reconnecting after a loss of signal do not trigger the effect. With reduced motion enabled, the avatar stays red for that second without flashing.

Without an atmosphere reading, the dashboard does not assume conditions are breathable. The intoxication indicator is not available because the verified installation did not report that reading.

### Connection and compatibility

GFD reads the **local Star Citizen telemetry API** and updates the dashboard automatically. It reconnects to the game when needed.

| Component | Address or folder |
| --- | --- |
| PC dashboard | `http://127.0.0.1:8420/` |
| Tablet dashboard | Address displayed by **Use on tablet** in the launcher |
| Game telemetry | `127.0.0.1:2942` |
| Downloaded model cache | `%LOCALAPPDATA%\Galaxy Flight Deck\models` |
| Complete edition models | `Modelos` next to `Galaxy Flight Deck.exe` |

The installation used for verification was **LIVE, build 4.10.201.48085**. Updates to the game may change individual fields or disable telemetry. This check does not establish compatibility with all builds.

Missing fields do not automatically mean zero, off, or safe. Depending on the section, GFD hides the value, shows that there is no reading, or labels the last known value. Old data expires according to the reading type and the player's context.

### Troubleshooting

| Problem | What to check |
| --- | --- |
| Dashboard is waiting for a connection | Make sure the game is running and both Star Citizen and the RSI Launcher were fully restarted after first setup. The game build must expose the API. |
| Dashboard did not open | Visit `http://127.0.0.1:8420/` on the same PC and keep the GFD launcher open. |
| Tablet cannot connect | Check the selected adapter and Windows Firewall approval. Both devices must be on the same network. Guest Wi-Fi can isolate clients, and managed PCs can require IT approval. |
| Ship mode does not appear | Sit in the ship and wait for telemetry to identify the seat and vehicle. |
| An instrument is missing or has no reading | The game may not be sending that field. It does not confirm a fault or a zero value. |
| The 3D model did not load | In Lite, check your internet connection for the first download. In Complete, check that `Modelos` was extracted next to the EXE. Check model availability and browser WebGL support. Use the model reload button if shown. |
| An update still looks like the old dashboard | Close the previous GFD instance before opening the new EXE. An already running instance is reused. |

To report a problem, [open an issue](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/issues) with the GFD version, Star Citizen build, ship, expected behavior, and a screenshot if possible. Remove personal information before attaching files.

### Updates

See the [changelog](CHANGELOG.md#english) for 0.7.1-beta and earlier releases.

**Updates are manual in this release. There is no automatic updater yet.**

Check the [release history](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases), close the old GFD instance, and download the new ZIP for your edition. Extract the entire archive before opening the executable. In Complete, keep `Modelos` next to the program. The downloaded model cache is separate and can be reused by both editions.

**SHA256.txt** lets you check the integrity of the downloaded ZIP. It does not replace a publisher's digital signature; the current executable is unsigned.

### Local operation and privacy

The PC dashboard uses `127.0.0.1` by default. **Use on tablet** opens a separate password-protected HTTP listener on the selected local IP for normalized read-only telemetry. Closing the sharing window ends that session.

GFD does not capture your screen, read process memory, or inject code into the game. It enables telemetry using a Windows environment setting without changing game files. The dashboard has no game macros.

GFD does not send telemetry packets or logs to FleetYards. When downloading a new model, that service receives the model request and the usual HTTP connection metadata. Models already included or cached can be reused without another download.

### Uninstalling

Close GFD and delete the extracted folder. Optionally remove the cache at `%LOCALAPPDATA%\Galaxy Flight Deck\models`.

To remove a saved tablet firewall rule, locate **Galaxy Flight Deck - Tablet** under **Inbound Rules** in Windows Defender Firewall with Advanced Security.

To remove the saved telemetry setting, run in PowerShell:

```powershell
[Environment]::SetEnvironmentVariable('GRPC_CLIENT_SERVER_ENABLED', $null, 'User')
```

Then fully close and reopen the game and the RSI Launcher to apply the change.

### Project and credits

**Galaxy Flight Deck was created by Hiddan.**

This credit covers the creation and organization of the GFD dashboard. Ship models, brands, data, and third-party components remain subject to their respective owners, credits, and terms.

### Rights and permissions

Documentation reviewed on **December 10, 2026**. These open questions are neither a finding of infringement nor a certification of compliance.

| Item | Documented status |
| --- | --- |
| Game telemetry | No official authorization specific to GFD's telemetry integration was found. The [RSI fandom FAQ](https://support.robertsspaceindustries.com/hc/en-us/articles/115013196127-Fandom-FAQ-Videos-writing-and-more) says fan tools are not automatically authorized and may be subject to measures under the terms. |
| Ship models | The EXE contains no ship models. Lite ships without these files; Complete distributes **251 GLBs outside the EXE**. Specific redistribution permission remains unconfirmed. Availability on FleetYards and packaging the files separately do not establish that permission. See the [RSI fan policy](https://support.robertsspaceindustries.com/hc/en-us/articles/360006895793-Star-Citizen-Fankit-and-Fandom-FAQ). |
| Screenshots and visual identity | The screenshots show a fan interface with simulated data. The models and brands shown belong to their respective owners. The images do not indicate CIG/RSI endorsement. The community identification in the images still needs review against the [fan policy](https://support.robertsspaceindustries.com/hc/en-us/articles/360006895793-Star-Citizen-Fankit-and-Fandom-FAQ). |

The existence of the API, attribution, and free distribution do not replace any required permission. Review the [Terms of Service](https://robertsspaceindustries.com/en/tos/) and the [EULA](https://robertsspaceindustries.com/en/eula). This page does not guarantee legal compliance or that no measures will be taken.

### Third-party components

| Component or reference | Credit, license, and available materials |
| --- | --- |
| Ship models and catalog | [FleetYards](https://fleetyards.net/) / CIG and the respective owners. Redistribution permission has not been confirmed. |
| 3D rendering | Three.js and its authors, MIT license. See `Terceiros/vendor/THREE-LICENSE.txt` in the ZIP. |
| Model decoding | Draco and its authors, Apache-2.0. See `Terceiros/vendor/draco/LICENSE`. |
| Telemetry schema | [SC Telemetry Deck by Sokren](https://github.com/Sokren/sc-telemetry-deck), upstream under MPL-2.0. The bundled `sc_extrait.desc` was checked against the referenced upstream revision. See the [readable schema](https://github.com/Sokren/sc-telemetry-deck/blob/2e307429786a830a991cdae64a26bfde86806012/schema/sc_extrait.proto), [descriptor](https://github.com/Sokren/sc-telemetry-deck/blob/2e307429786a830a991cdae64a26bfde86806012/schema/sc_extrait.desc), and [license at that revision](https://github.com/Sokren/sc-telemetry-deck/blob/2e307429786a830a991cdae64a26bfde86806012/LICENSE). Copies of the descriptor and license are in `Terceiros/vendor`. |
| Human avatar | CC0 data from the MakeHuman Community; see `Licencas/MAKEHUMAN-CC0.txt`. |
| Class references | [SCunpacked](https://github.com/StarCitizenWiki/scunpacked-data). |
| Tablet QR code | Segno, BSD-3-Clause. See `Licencas/segno-LICENSE` in the ZIP. |
| Executable runtime and libraries | Notices and licenses for Python, Tcl/Tk, grpcio, protobuf, and other components are in `Licencas` in the ZIP. |

The MPL-2.0 preserves rights over its covered parts, including access to the corresponding source. It does not automatically make all of GFD's own code open source. See the [MPL-2.0 license](https://www.mozilla.org/en-US/MPL/2.0/) and [FAQ](https://www.mozilla.org/en-US/MPL/2.0/FAQ/). A third-party software license does not itself grant rights over CIG content.

This repository publishes downloads, screenshots, instructions, and release history. **GFD's own source code is not included in this repository or the current download.** Third-party source code is governed by its respective licenses.

---

## Português (Brasil)

**Projeto de Hiddan.**

> **Projeto de fã não oficial.** O GFD é desenvolvido de forma independente, sem afiliação, patrocínio ou aprovação da Cloud Imperium ou da RSI. Marcas, naves e outros elementos de Star Citizen pertencem aos respectivos titulares. Conheça o [site oficial do Star Citizen](https://robertsspaceindustries.com/).

> **Antes de baixar:** esta é uma versão experimental. A autorização específica para a integração de telemetria e a redistribuição dos modelos da edição Completa permanece pendente de confirmação. Veja [Direitos e permissões](#direitos-e-permissões). Os avisos desta página não substituem as autorizações aplicáveis.

**Seu painel de instrumentos do Star Citizen em uma segunda tela.**

O **Galaxy Flight Deck (GFD)** é um painel local, com interface em português e inglês, que acompanha a telemetria do Star Citizen. Durante o voo, reúne instrumentos, estados dos sistemas e uma visualização 3D da nave. Como artilheiro, prioriza as armas da estação, alimentação e prontidão. A pé ou em EVA, muda automaticamente para as informações disponíveis do jogador.

Funciona no navegador do PC ou do tablet, com os principais números em destaque e uma identidade visual que acompanha o fabricante da nave.

### Downloads para Windows

| Edição | Tamanho do ZIP | Modelos de naves | Download |
| --- | --- | --- | --- |
| **Leve** | **22,6 MB** | **Nenhum incluído.** Baixa no primeiro uso de cada nave e reutiliza o cache. | **[Baixar Leve](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/download/v0.7.1-beta/Galaxy-Flight-Deck-Leve-Windows.zip)** |
| **Completa** | **730,9 MB** | **251 modelos** na pasta `Modelos`, ao lado do executável. Usa os arquivos locais primeiro; pode precisar de internet se faltar um modelo. | **[Baixar Completa](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/download/v0.7.1-beta/Galaxy-Flight-Deck-Completa-Windows.zip)** |

Escolha uma edição. As duas usam o mesmo programa, **sem modelos de naves dentro do EXE**. O avatar genérico do jogador, o catálogo, as fontes e a interface acompanham ambas. A Leve também exclui os 12 modelos que estavam incluídos na beta.1.

**[Ver versões e mudanças](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases)** · **[Checksums dos ZIPs](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/download/v0.7.1-beta/SHA256.txt)** · **[Lista dos 251 modelos e hashes](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/download/v0.7.1-beta/MODELOS-Completa.json)**

**Novidade da `0.7.1-beta`** — As duas edições têm um novo lançador para Windows com barra lateral escura. Use **Painel** para reabrir o navegador, **Tablet** para compartilhar o painel ou **Configurações** para consultar o endereço local e as instruções de telemetria. O lançador mostra a versão do aplicativo e o estado da telemetria e do acesso pelo tablet. O acesso pelo tablet continua usando a [senha salva](#usar-no-tablet). O painel portátil roda no PC sem instalar Python. O Windows pode pedir autorização de administrador ao habilitar o acesso para tablet.

![GFD no modo nave: F7A Hornet Mk II, instrumentos, armas, contramedidas e assistências](docs/images/01-painel-anvil.jpg)

*Modo nave com tema Anvil. As imagens deste README são capturas de demonstração com dados simulados, identificados nas próprias imagens. A apresentação pode variar conforme a versão e as fontes disponíveis no computador.*

### Como começar

#### O que você precisa

- Um PC com Windows 64 bits e Star Citizen instalado.
- Uma versão do jogo que disponibilize a API local de telemetria.
- Um navegador com WebGL disponível para os modelos 3D.
- Para usar no tablet, conecte-o à mesma rede local de confiança do PC.
- Internet para baixar o programa. Na edição Leve, o primeiro uso de cada modelo de nave exige download; depois, ele é reutilizado do cache. A Completa já inclui os 251 modelos do catálogo e só precisa de internet para obter um modelo se ele faltar na pasta `Modelos` e não estiver no cache.

#### Primeira execução

1. Escolha **Leve** ou **Completa** na seção [Downloads para Windows](#downloads-para-windows) e extraia a pasta inteira. Na Completa, mantenha a pasta **Modelos** ao lado de **Galaxy Flight Deck.exe**.
2. Abra **Galaxy Flight Deck.exe**.
3. Na primeira configuração, o lançador habilita a telemetria para o seu usuário do Windows.
4. **Feche completamente o Star Citizen e o RSI Launcher**, incluindo o ícone do launcher próximo ao relógio. Abra o launcher novamente e entre no jogo para aplicar a configuração.
5. O painel abre no navegador do PC. Redimensione a janela, pressione **F11** para preencher o monitor ou siga as [instruções para tablet](#usar-no-tablet).
6. Mantenha a janela do lançador do GFD aberta durante o uso. O botão **Encerrar** fecha o servidor iniciado por ela.

Se o navegador não abrir automaticamente, acesse **<http://127.0.0.1:8420/>** no mesmo computador.

A configuração inicial corresponde à variável de ambiente `GRPC_CLIENT_SERVER_ENABLED=true`, persistida somente para o usuário do Windows. Depois de aplicada, não é necessário refazer esse passo a cada abertura do painel.

### Layout responsivo e uso em janela

O painel se adapta ao redimensionar o navegador. Os instrumentos e o 3D ficam lado a lado em telas wide e ultrawide horizontal (21:9). Em telas altas, incluindo ultrawide vertical (9:21), as leituras principais vêm primeiro e o modelo da nave fica abaixo. Nas janelas compactas, as leituras principais continuam no início e as demais seções ficam disponíveis por rolagem.

Para fixar o navegador por cima de outras janelas, ative **Sempre Visível** no Microsoft PowerToys, coloque a janela do GFD em foco e pressione **Win + Ctrl + T**. O teste de sobreposição dentro do jogo está pendente. [Documentação do Microsoft PowerToys](https://learn.microsoft.com/pt-br/windows/powertoys/always-on-top)

[Veja o painel em 9:21 a 1080 × 2520, com telemetria simulada](docs/images/18-ultrawide-vertical-pt.jpg)

### Usar no tablet

1. Conecte o tablet à mesma rede de confiança do PC que executa o Star Citizen e o GFD. O PC pode estar ligado por cabo e o tablet pelo Wi-Fi.
2. No lançador, clique em **Usar no tablet**, escolha o adaptador dessa rede e clique em **Ativar acesso**. Se o Windows marcar a rede como Pública, confirme que você confia nela. Autorize o Firewall do Windows se solicitado.
3. Leia o QR code com a câmera ou digite no navegador do tablet o endereço `http://` exibido. Use `gfd` e a senha mostrada no PC.
4. Mantenha a janela de compartilhamento aberta. **Desativar acesso** ou fechar a janela encerra a sessão.

O GFD cria uma senha na primeira ativação e a protege no perfil do Windows. Fechar a janela encerra a sessão de leitura. A senha continua a mesma ao reativar o acesso ou abrir o GFD novamente com o mesmo usuário do Windows. Se o navegador oferecer a opção de salvar o login, use-a para as próximas visitas ao mesmo endereço.

A regra do Firewall do Windows é limitada ao GFD, à sua porta TCP, ao adaptador, ao perfil de rede e à sub-rede selecionados.

**Limitação da 0.7.1-beta** — O cartão **Passphrase** do lançador continua mostrando **Não configurada** após a ativação. Use a senha exibida na janela **Usar no tablet**.

![Tela de seleção da rede no GFD](docs/images/15-tablet-selecao-rede.jpg)

![Janela de acesso com QR code e senha de demonstração](docs/images/16-tablet-qr-code.jpg)

![Painel no tablet em modo Aproximação, com telemetria simulada](docs/images/17-tablet-aproximacao.png)

*As capturas são de uma versão anterior. O endereço e a senha são exemplos.*

[Notas da versão do modo tablet](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/tag/v0.6.1)

### Idioma do painel

O lançador e o painel acompanham o **idioma de exibição do Windows**: inglês quando o Windows está em inglês, português nos demais casos. Nas configurações do painel no navegador (⚙), escolha **Automático (Windows)**, **Português** ou **English**. A escolha manual do painel fica salva neste navegador.

### Como o GFD acompanha você

| Situação no jogo | Comportamento do painel |
| --- | --- |
| Sentado em nave identificada, fora do modo Artilheiro | Exibe instrumentos de voo, sistemas, modelo 3D e tema do fabricante. |
| Sentado em nave identificada com função GUNNER | Prioriza armas da estação, alimentação e prontidão, com dados da nave na faixa inferior. |
| A pé | Exibe as leituras pessoais disponíveis e o avatar ilustrativo em pé. |
| Em EVA | Mantém o painel pessoal e usa a pose ilustrativa de EVA. |
| Saúde explicitamente igual a zero | Mostra o estado **SAÚDE ZERO** com o avatar deitado. Esse estado não distingue incapacitação de morte permanente. |
| Sem conexão ou sem estado suficiente | Exibe uma tela de espera, sem apresentar dados de demonstração como leituras reais. |

A seleção dos modos é automática. Ao sair do assento ou trocar de nave, o GFD descarta as leituras anteriores conforme o contexto para evitar misturar veículos.

### Módulo Artilheiro automático — beta.5

**Incluído nos dois downloads atuais: Leve e Completa.** Quando o jogo identifica a função **GUNNER**, com o jogador sentado em uma nave identificada, o GFD abre automaticamente a estação de artilharia.

- As armas da estação recebem destaque. Cada arma tem indicadores separados de **alimentação** e **prontidão**. O resumo conta apenas armas com ambos confirmados; leituras desconhecidas são identificadas separadamente.
- A lista é separada por nave, função e assento. Trocar de turret limpa a lista anterior; ausência temporária de leitura não significa destruição.
- O modelo 3D real, os avisos RADR/MISL e os sistemas da nave são compartilhados com Voo. Velocidade, altitude e altura de radar ficam numa faixa inferior compacta. Assentos reconhecidos recebem um nome amigável de posição.
- Temas dos fabricantes, tradução PT/EN, movimento reduzido e layout responsivo seguem os mesmos componentes das outras telas.
- Aproximação não substitui Artilheiro. Voltar ao piloto restaura Voo ou Aproximação conforme a telemetria. A pé, EVA, saúde zero e perda de sinal mantêm as regras existentes.
- Não foram acrescentados mira, dados de alvo, ângulos de turret, estimativa de munição ou comandos de disparo. Prontidão não comprova munição disponível nem que houve um disparo.

![Estação de artilheiro em português: Ironclad, duas armas, sistemas e instrumentos compartilhados; telemetria simulada](docs/images/10-artilheiro-pt-1920.png)

*Interface implementada, renderizada com telemetria simulada; não é a imagem conceitual gerada. Neste exemplo, duas Shredder S3 estão alimentadas e prontas. O aviso ativo de míssil é uma simulação independente.*

A função GUNNER, o assento da turret dianteira da Ironclad e duas Shredder S3 foram observados em 60 pacotes reais da API. A interface e as transições automáticas foram validadas com telemetria simulada. **Passaram 43 testes JavaScript, 49 testes Python, dez configurações de navegador e os autotestes do executável nas duas edições.** Veja o [relatório bilíngue do Artilheiro](docs/gunner-validation.md) e o [changelog](CHANGELOG.md#português-brasil).

### Instrumentos de voo

O modo nave dá destaque à **velocidade** e à **altitude**. Também apresenta, quando recebidos:

- **Altura de radar**, em um cartão separado da altitude principal, quando recebida.
- **Rumo**, com bússola e direção cardinal.
- **Velocidade vertical**, com indicação de subida ou descida.
- **Força G**.
- **Histórico de velocidade** dos últimos 60 segundos.
- **Reservas de hidrogênio e boost**.
- **Combustível quantum**, quando o jogo envia a leitura.
- Estados de voo disponíveis, como Coupled e trem de pouso.

Hidrogênio e boost mostram **—** antes da primeira leitura. Se o jogo deixar de enviá-los durante o uso da mesma nave, o último valor pode permanecer identificado como **ÚLTIMA LEITURA**. Sair do assento ou mudar de nave limpa essa referência.

O indicador **QDRV** informa o estado recebido do drive quantum. Ele não confirma, sozinho, uma viagem em quantum ou a travessia de um ponto de salto.

Quando a **altura de radar fica abaixo de 100 m** e o trem ainda não está completamente baixado, o indicador do **trem de pouso pisca vermelho**. O aviso cessa quando o trem está totalmente baixado ou a leitura sai dessa faixa. Em 100 m ele não dispara. Sem altura válida ou estado conhecido do trem, não há aviso; a altitude principal não substitui essa leitura.

A regra foi conferida com telemetria simulada. A leitura de radar ainda precisa ser comparada em voo na build instalada.

### Módulo Aproximação automático

**Incluído nos dois ZIPs atuais: Leve e Completa.** Aproximação é um módulo automático separado. O módulo Voo mantém seu layout e volta a aparecer quando a Aproximação termina.

- **Entrada:** fora do modo Artilheiro, jogador sentado em uma nave identificada, altura de radar válida **abaixo de 150 m** e velocidade vertical válida negativa (descida).
- **Permanência:** nivelar, subir, perder somente a leitura de velocidade vertical ou ficar entre **150 e 180 m, inclusive**, mantém a Aproximação já ativa.
- **Saída:** altura de radar **acima de 180 m**, radar indisponível ou expirado, troca de nave, saída do assento ou desconexão. A altitude principal nunca substitui o radar, e leituras da nave anterior não são reaproveitadas.

A altura de radar passa a ser o maior número, ao lado da velocidade vertical, unidade, seta e direção recebida. Zero indica voo nivelado; um valor indisponível não indica subida nem descida. A faixa de largura inteira do trem mostra **RECOLHIDO**, **EM TRÂNSITO**, **BAIXADO** ou **SEM LEITURA**, conforme a telemetria. Trem conhecido não totalmente baixado fica em âmbar até a regra independente existente: vermelho **estritamente abaixo de 100 m**, nunca em 100 m exatos, com trem totalmente baixado ou estado desconhecido. O mesmo indicador do trem é reutilizado, sem criar um segundo alerta.

O rumo fica compacto no topo. Velocidade e altitude principal ficam numa linha secundária; o modelo 3D menor mantém seus controles, com reservas, sistemas e assistências abaixo. Avisos ativos da nave continuam visíveis. Cores e tipografia do fabricante, tradução PT/EN, movimento reduzido e reorganização em telas estreitas foram preservados. O verde-oliva desta captura pertence ao tema Anvil.

![Aproximação em português em 1920×1080, com telemetria simulada](docs/images/05-aproximacao-pt-1920.png)

*Captura da beta.4 com telemetria simulada: radar a 128 m, descida a 4,2 m/s, trem recolhido em âmbar e alerta do trem desligado. Os indicadores vermelhos RADAR/MÍSSIL são avisos ativos independentes simulados. A imagem do mockup não é usada como fundo.*

Validação da Aproximação na beta.4: **39 testes JavaScript**, **49 testes Python** e **cinco configurações de navegador** passaram, cobrindo português e inglês em 1920×1080 e 1366×768, tela estreita, movimento reduzido, transições dos limites, ausência de leitura e troca de fabricante. Os executáveis das duas edições também passaram nos autotestes com gRPC simulado; os hashes do painel empacotado coincidem com as fontes testadas, e integridade dos ZIPs e contagens de 0/251 modelos foram verificadas. Veja o [relatório bilíngue de validação e capturas](docs/approach-validation.md) e o [changelog](CHANGELOG.md#português-brasil). Ainda é necessário comparar em voo real, na build instalada, a altura de radar, o sinal da velocidade vertical, as transições do trem e a troca automática entre módulos.

### Sistemas e assistências

#### Sistemas da nave

O GFD apresenta os estados dos **motores, armas, escudos, refrigeração, radar, suporte de vida e drive quantum**. Cada sistema pode aparecer como ligado, desligado ou sem leitura, conforme a informação disponível.

Esta seção acompanha os estados informados pelo jogo. A versão atual não oferece alocação de pips de energia nem comandos para ligar ou desligar esses sistemas pelo painel.

#### Assistências de voo

O painel acompanha Coupled, G-safe, ESP, Cruise, limitador de velocidade, assistências de proximidade e pouso, compensação de gravidade, estabilidade, compensação de vento, Core e modo de comando.

| Estado | Significado |
| --- | --- |
| **ATIVO** | O jogo informou o sinal de assistência ativa. |
| **EM ESPERA** | A assistência está habilitada, mas sem o sinal de ativa. |
| **DESATIVADO** | Os sinais recebidos indicam que a assistência está desabilitada e inativa. |
| **SEM LEITURA** | Não há informação suficiente para determinar o estado. |

Esses sinais podem continuar ativos com os motores desligados. Eles não comprovam que uma força esteja sendo aplicada à nave naquele instante.

### Armas, contramedidas e alertas

#### Armas identificadas

Acima do modelo 3D, o painel agrupa as armas identificadas pelo nome e pela quantidade. Cada arma tem seu próprio indicador de alimentação, com estado **ON**, **OFF** ou desconhecido conforme a leitura.

Uma arma que deixe de aparecer temporariamente nos pacotes não é considerada destruída. A lista pode manter a identificação e indicar que seu estado atual é desconhecido. A API utilizada não fornece munição, integridade individual nem posição de montagem para essa visualização.

#### Contramedidas

As quantidades restantes de **decoys** e **noise** aparecem ao lado do modelo 3D quando recebidas. São contagens, sem uma porcentagem ou capacidade máxima presumida.

#### Radar, míssil e impacto

Os indicadores de **radar** e **míssil** aparecem na área 3D e acendem conforme os avisos transmitidos pelo jogo. O alerta de míssil pode ficar fixo ou piscar, de acordo com o estado recebido. Eles não informam identidade ou distância do atacante.

Quando a API transmite uma nova transição do indicador **HIT**, o modelo pode apresentar um breve flash vermelho. Esse efeito sinaliza o evento recebido: não mede o dano nem identifica uma peça atingida. Um impacto que o jogo não transmitir por esse indicador não produzirá o efeito.

### Modelo 3D da nave

O GFD identifica a nave pela classe interna informada pelo jogo, independentemente do nome personalizado que você deu a ela. O catálogo inclui **251 modelos GLB** provenientes do FleetYards / CIG.

Você pode:

- Arrastar o modelo para girá-lo.
- Usar a roda do mouse para aproximar ou afastar.
- Alternar entre as vistas **Perspectiva**, **Superior** e **Popa**.
- Ativar a rotação automática.

A vista superior é o padrão.

- **Leve:** não inclui nenhum arquivo de modelo de nave. Baixa o modelo quando a nave é identificada pela primeira vez e o guarda no cache.
- **Completa:** inclui os **251 modelos deste catálogo** na pasta `Modelos`, ao lado do executável. O GFD usa esses arquivos locais primeiro. Se algum modelo estiver ausente e não houver cópia no cache, o programa pode baixá-lo para o cache.
- As duas edições reutilizam o cache existente. A Leve não apaga modelos já baixados.
- Os modelos de naves ficam fora do executável nas duas edições. O avatar humano ilustrativo continua incluído.

O modelo é uma referência visual: não acompanha a atitude real da nave e não representa dano por peça. A existência de um modelo no catálogo não significa que ele tenha sido validado em todas as versões do jogo. Quando o arquivo não está disponível, o painel informa o problema e permite tentar carregá-lo novamente.

### Temas por fabricante

A identificação da nave também seleciona automaticamente as cores, os detalhes visuais e os perfis de fontes do painel.

Há temas para **RSI, ARGO, Gatac, Anvil, Aegis, Drake, Crusader, Origin, MISC, Mirai, Banu, Esperia, Tumbril, Consolidated Outland e Aopoa**. Prowler e Prowler Utility têm uma variação vermelha própria; classes desconhecidas usam o tema neutro.

As paletas são interpretações visuais do GFD e permanecem provisórias até validação com capturas de cockpit e identificação da build. As fontes usam alternativas locais quando a família preferida não está instalada. Os temas preservam o significado dos avisos e alertas.

#### RSI / Galaxy

![GFD com o tema azul da RSI e modelo 3D da Galaxy](docs/images/02-tema-rsi.jpg)

#### Gatac / Syulen

![GFD com o tema roxo da Gatac e modelo 3D da Syulen](docs/images/03-tema-gatac.jpg)

### Modo jogador: a pé e em EVA

Fora do assento da nave, o GFD apresenta as informações pessoais disponíveis:

- **Saúde e oxigênio**.
- **Frequência cardíaca e temperatura corporal**.
- **Alimentação e hidratação**.
- **Saldo em UEC**, quando informado.
- **Temperatura externa e gravidade**.
- **Condição respirável da atmosfera**, quando conhecida.
- **Pressão e radiação**, quando recebidas, com duas casas decimais e indicação de que as unidades ainda não foram validadas.

![GFD no modo jogador, com sinais vitais, avatar humano 3D e informações do ambiente](docs/images/04-modo-jogador.jpg)

O avatar humano 3D é genérico e ilustrativo. Suas poses acompanham os estados a pé, EVA e saúde zero; ele não reproduz a aparência do personagem, a armadura, lesões por membro ou a posição real do corpo. É possível arrastá-lo para girar e usar duplo clique para restaurar a vista.

Ao receber uma **diminuição de saúde**, o avatar pessoal pisca vermelho duas vezes durante um segundo e volta à cor normal. A primeira leitura, cura, pacotes repetidos e retorno após perda de sinal não disparam o efeito. Com movimento reduzido, o vermelho permanece fixo durante esse segundo.

Sem leitura da atmosfera, o painel não presume que o ambiente é respirável. O indicador de intoxicação não está disponível nesta interface, pois a leitura correspondente não foi transmitida na instalação verificada.

### Conexão e compatibilidade

O GFD consulta a **API local de telemetria do Star Citizen** e atualiza a interface automaticamente. A conexão com o jogo é refeita quando necessário.

| Componente | Endereço ou pasta |
| --- | --- |
| Painel no PC | `http://127.0.0.1:8420/` |
| Painel no tablet | Endereço mostrado em **Usar no tablet** no lançador |
| Telemetria do jogo | `127.0.0.1:2942` |
| Cache dos modelos baixados | `%LOCALAPPDATA%\Galaxy Flight Deck\models` |
| Modelos da edição Completa | Pasta `Modelos`, ao lado de `Galaxy Flight Deck.exe` |

A instalação utilizada na verificação foi a **LIVE, build 4.10.201.48085**. A disponibilidade da API e de cada leitura depende da versão do Star Citizen; atualizações do jogo podem mudar campos ou desativar a telemetria. Essa verificação não garante compatibilidade com todas as builds.

Campos ausentes não significam automaticamente zero, desligado ou ambiente seguro. Dependendo da seção, o GFD oculta a leitura, mostra **SEM LEITURA** ou identifica o último valor conhecido. Dados antigos expiram conforme o tipo de informação e o contexto do jogador.

### Problemas comuns

| Problema | O que verificar |
| --- | --- |
| O painel está aguardando conexão | Confirme que o jogo está aberto e que o Star Citizen e o RSI Launcher foram completamente reiniciados após a primeira configuração. A build também precisa disponibilizar a API. |
| O painel não abriu no navegador | Acesse `http://127.0.0.1:8420/` no mesmo PC e mantenha o lançador do GFD aberto. |
| O tablet não conecta | Confira o adaptador e a autorização do Firewall do Windows. O PC e o tablet devem estar na mesma rede. Redes de convidados podem isolar os dispositivos, e PCs gerenciados podem exigir autorização da TI. |
| O modo nave não aparece | Sente-se na nave e aguarde a identificação do assento e do veículo pela telemetria. |
| Um instrumento está ausente ou sem leitura | O jogo pode não estar enviando aquele campo. Isso não confirma um defeito ou valor zero na nave. |
| O modelo 3D não carregou | Na Leve, verifique a internet no primeiro download. Na Completa, confira se a pasta `Modelos` foi extraída ao lado do EXE. Verifique também a disponibilidade do modelo e o suporte a WebGL. Use **Recarregar modelo** quando o botão aparecer. |
| Uma atualização parece mostrar o painel antigo | Encerre a instância anterior do GFD antes de abrir o novo executável. Uma instância já em execução é reutilizada. |

Para relatar um problema, **[abra uma issue](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/issues)** com a versão do GFD, a build do Star Citizen, a nave, o comportamento esperado e uma captura de tela, se possível. Remova informações pessoais antes de anexar arquivos.

### Atualizações

O [histórico de mudanças](CHANGELOG.md#português-brasil) reúne as alterações da 0.7.1-beta e das versões anteriores.

**A atualização é manual nesta versão. O atualizador automático ainda não está implementado.**

Consulte o **[histórico de versões](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases)**, feche o GFD anterior e baixe o novo ZIP da edição desejada. Extraia a pasta inteira antes de abrir o executável. Na Completa, mantenha `Modelos` junto ao programa. Os modelos baixados no cache continuam separados do pacote e podem ser reutilizados pelas duas edições.

O arquivo **SHA256.txt**, disponível junto ao download, permite conferir a integridade do ZIP. Ele não substitui uma assinatura digital de editor; o executável atual não possui essa assinatura.

### Funcionamento local e privacidade

O painel do PC usa `127.0.0.1` por padrão. **Usar no tablet** abre um acesso HTTP separado no IP local selecionado, protegido por senha, para compartilhar a telemetria normalizada em modo somente leitura. Fechar a janela de compartilhamento encerra a sessão.

O GFD não captura a tela, não lê memória do processo e não injeta código no jogo. A habilitação da telemetria usa a configuração de ambiente do Windows, sem modificar arquivos do Star Citizen. Não há macros de jogo no painel.

Pacotes de telemetria e logs não são enviados ao FleetYards. Ao baixar um modelo novo, o serviço recebe a solicitação daquele modelo e os metadados normais de uma conexão HTTP. Modelos já incluídos ou em cache podem ser reutilizados sem novo download.

### Como remover

Feche o GFD e apague a pasta extraída. Se desejar, remova também o cache em `%LOCALAPPDATA%\Galaxy Flight Deck\models`.

Para remover a regra salva do modo tablet, localize **Galaxy Flight Deck - Tablet** em **Regras de Entrada**, no Firewall do Windows Defender com Segurança Avançada.

Para desabilitar a configuração persistida de telemetria, execute no PowerShell:

```powershell
[Environment]::SetEnvironmentVariable('GRPC_CLIENT_SERVER_ENABLED', $null, 'User')
```

Depois, feche completamente o jogo e o RSI Launcher e abra novamente para aplicar a remoção.

### Projeto e créditos

**Autoria e criação do Galaxy Flight Deck: Hiddan.**

O crédito identifica a criação e a organização do painel GFD. Os modelos de naves, marcas, dados e componentes de terceiros conservam seus próprios titulares, créditos e condições de uso.

### Direitos e permissões

Conferência documental em **10 de dezembro de 2026**. As pendências abaixo não constituem uma declaração de infração nem uma certificação de conformidade.

| Item | Situação verificada |
| --- | --- |
| Telemetria do jogo | Não foi localizada autorização oficial específica para esta integração do GFD. A [FAQ de código de fãs da RSI](https://support.robertsspaceindustries.com/hc/en-us/articles/115013196127-Fandom-FAQ-Videos-writing-and-more) informa que ferramentas de fãs não são automaticamente autorizadas e podem estar sujeitas a medidas previstas nos termos. |
| Modelos de naves | O EXE não contém modelos de naves. A Leve não inclui esses arquivos; a Completa distribui **251 GLBs externos ao EXE**. A permissão específica para redistribuir os modelos no GFD permanece não confirmada. A disponibilidade no FleetYards e a separação em outra pasta não comprovam esse direito. Consulte a [política de fãs da RSI](https://support.robertsspaceindustries.com/hc/en-us/articles/360006895793-Star-Citizen-Fankit-and-Fandom-FAQ). |
| Imagens e identidade visual | As capturas mostram uma interface de fã com dados simulados. Modelos e marcas exibidos continuam pertencendo aos respectivos titulares; as imagens não demonstram endosso da CIG/RSI. A identificação comunitária nas próprias imagens ainda precisa ser revisada conforme a [política de fãs](https://support.robertsspaceindustries.com/hc/en-us/articles/360006895793-Star-Citizen-Fankit-and-Fandom-FAQ). |

A existência técnica da API, os créditos e a distribuição gratuita não substituem uma permissão quando ela for exigida. O uso deve ser avaliado conforme os [Termos de Serviço](https://robertsspaceindustries.com/en/tos/) e a [EULA](https://robertsspaceindustries.com/en/eula). Esta página não promete ausência de sanções nem garantia jurídica.

### Componentes de terceiros

| Componente ou referência | Crédito, licença e material disponível |
| --- | --- |
| Modelos e catálogo de naves | [FleetYards](https://fleetyards.net/) / CIG e respectivos titulares. A permissão para redistribuir os modelos permanece pendente de confirmação. |
| Visualização 3D | Three.js e seus autores, licença MIT. Aviso em `Terceiros/vendor/THREE-LICENSE.txt` no ZIP. |
| Decodificação dos modelos | Draco e seus autores, licença Apache-2.0, incluída em `Terceiros/vendor/draco/LICENSE`. |
| Esquema de telemetria | [SC Telemetry Deck, de Sokren](https://github.com/Sokren/sc-telemetry-deck), distribuído upstream sob MPL-2.0. O arquivo `sc_extrait.desc` incluído foi conferido como idêntico ao upstream consultado. [Esquema legível](https://github.com/Sokren/sc-telemetry-deck/blob/2e307429786a830a991cdae64a26bfde86806012/schema/sc_extrait.proto), [descritor](https://github.com/Sokren/sc-telemetry-deck/blob/2e307429786a830a991cdae64a26bfde86806012/schema/sc_extrait.desc) e [licença dessa revisão](https://github.com/Sokren/sc-telemetry-deck/blob/2e307429786a830a991cdae64a26bfde86806012/LICENSE). Cópias do descritor e da licença acompanham o ZIP em `Terceiros/vendor`. |
| Avatar humano | Dados CC0 do MakeHuman Community; texto CC0 em `Licencas/MAKEHUMAN-CC0.txt`. |
| Referências de classes | [SCunpacked](https://github.com/StarCitizenWiki/scunpacked-data). |
| QR code do tablet | Segno, licença BSD-3-Clause, em `Licencas/segno-LICENSE` no ZIP. |
| Ambiente e bibliotecas do executável | Python, Tcl/Tk, grpcio, protobuf e demais componentes têm seus avisos e licenças na pasta `Licencas` do ZIP. |

A licença MPL-2.0 preserva os direitos sobre as partes cobertas por ela, inclusive o acesso às fontes correspondentes. Isso não torna automaticamente todo o código próprio do GFD aberto. Consulte a [licença MPL-2.0](https://www.mozilla.org/en-US/MPL/2.0/) e seus [esclarecimentos](https://www.mozilla.org/en-US/MPL/2.0/FAQ/). Uma licença de software de terceiros também não concede, por si só, direitos sobre conteúdo da CIG.

Este repositório publica os downloads, as imagens, as instruções e o histórico de versões. **O código-fonte próprio do aplicativo GFD não faz parte deste repositório nem do pacote de download atual.** As fontes dos componentes de terceiros seguem suas respectivas licenças.
