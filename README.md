# StavLab

Appka na stavebnú fyziku a návrh rodinného domu. Beží lokálne na macOS, Windows a Linuxe a sama sa aktualizuje.

## Stiahnuť StavLab 0.2.1

| Systém | Súbor |
|---|---|
| macOS, čip Apple (M1 a novší) | [StavLab_0.2.1_aarch64.dmg](https://github.com/vand4me/stavlab-releases/releases/download/v0.2.1/StavLab_0.2.1_aarch64.dmg) |
| macOS, Intel | [StavLab_0.2.1_x64.dmg](https://github.com/vand4me/stavlab-releases/releases/download/v0.2.1/StavLab_0.2.1_x64.dmg) |
| Windows 10 a 11 | [StavLab_0.2.1_x64-setup.exe](https://github.com/vand4me/stavlab-releases/releases/download/v0.2.1/StavLab_0.2.1_x64-setup.exe) |
| Linux | [StavLab_0.2.1_amd64.AppImage](https://github.com/vand4me/stavlab-releases/releases/download/v0.2.1/StavLab_0.2.1_amd64.AppImage) |

Ostatné súbory vo vydaní slúžia na automatické aktualizácie, netreba ich sťahovať.

## Inštalácia

Appka zatiaľ nie je podpísaná certifikátom, systém preto pri prvom spustení varuje. Pri prvom spustení si stiahne výpočtové jadrá EnergyPlus a Radiance, treba na to internet.

### macOS 11 a novší

1. Ktorý čip máš, zistíš v ponuke Apple, položka O tomto Macu.
2. Otvor stiahnutý súbor .dmg a pretiahni StavLab do Applications.
3. Otvor Terminál a spusti `xattr -dr com.apple.quarantine /Applications/StavLab.app`
4. Spusti StavLab z Applications.

Bez Terminálu: skús StavLab otvoriť, potom v Systémových nastaveniach v časti Súkromie a bezpečnosť klikni dole na Aj tak otvoriť.

### Windows 10 a 11

1. Spusti stiahnutý súbor. Inštaluje sa pre aktuálneho používateľa, práva správcu netreba.
2. Ak sa zobrazí okno Systém Windows chránil váš počítač, klikni na Ďalšie informácie a potom na Spustiť aj tak.

### Linux

1. `chmod +x StavLab_*.AppImage`
2. Spusti súbor. Na Ubuntu 22.04 a novšom treba balík `libfuse2`.

## Staršie verzie

[Všetky vydania](https://github.com/vand4me/stavlab-releases/releases)
