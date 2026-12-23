# CityTac — download

Installatori di CityTac, GIS desktop per la pianificazione della sicurezza di eventi urbani. CityTac viene concesso agli enti che ne fanno richiesta: per la licenza vedi https://citytac.eu/licenza.

Scarica l'ultima versione dalla pagina **[Releases](../../releases/latest)**:

| Sistema | File |
|---|---|
| Windows 11 (64 bit) | `CityTac_<versione>_x64-setup.exe` |
| macOS Apple Silicon | `CityTac_<versione>_aarch64.dmg` |
| Linux (64 bit) | `CityTac_<versione>_amd64.AppImage` oppure `.deb` |

Dopo la prima installazione l'app propone da sola gli aggiornamenti.

## Primo avvio

Le app non sono ancora firmate con certificati Apple o Microsoft, quindi al primo avvio il sistema mostra un avviso:

- **macOS:** «sviluppatore non identificato». Fai clic destro sull'app → **Apri** → **Apri**. Se il sistema dice che l'app è «danneggiata», esegui nel Terminale `xattr -dr com.apple.quarantine /Applications/CityTac.app`.
- **Windows:** schermata di SmartScreen. Fai clic su **Ulteriori informazioni** → **Esegui comunque**.
- **Linux (AppImage):** rendi il file eseguibile (`chmod +x CityTac_*.AppImage`) e avvialo.

La release `updater` contiene i file che l'app usa per gli aggiornamenti automatici: non serve scaricarla.
