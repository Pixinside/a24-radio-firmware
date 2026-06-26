# a24-radio-firmware

Binaires de firmware **OTA** des radios A24 (ESP32). Le **code source reste dans
les dépôts privés** de chaque radio ; ce dépôt public ne contient que les `.bin`
compilés, publiés en **Releases**, pour que les radios puissent les télécharger en
OTA sans authentification.

## Convention de nommage des releases

Une release par **radio + version** :

| Radio | Tag exemple | Asset |
|-------|-------------|-------|
| Vive (Saba WebRadio Yellow v2) | `vive-v1.0.0` | `saba_radio.bin` |
| Commissaire | `commissaire-v1.0.0` | `*.bin` |
| Reveuse | `reveuse-v1.0.0` | `*.bin` |

L'URL de téléchargement d'un asset (à coller dans la PWA → Réglages → Maintenance
→ Mise à jour du firmware) :

```
https://github.com/Pixinside/a24-radio-firmware/releases/download/<tag>/<asset>.bin
```

Exemple Vive :
```
https://github.com/Pixinside/a24-radio-firmware/releases/download/vive-v1.0.0/saba_radio.bin
```

## Publier une nouvelle version (depuis le dépôt source de la radio)

```bash
idf.py build                       # produit build/<projet>.bin
gh release create vive-v1.0.1 \
    build/saba_radio.bin \
    --repo Pixinside/a24-radio-firmware \
    --title "Vive v1.0.1" \
    --notes "Changements…"
```

Puis dans la PWA : coller l'URL de l'asset et « Mettre à jour ». La radio télécharge,
vérifie, redémarre sur le nouveau slot, et confirme l'image après 30 s (sinon
rollback automatique). Cf. `LOTS/LOT_D_OTA.md` dans le dépôt source.

> ⚠️ La **première** mise en service d'une radio en OTA exige un flash USB de
> transition (nouvelle table de partitions). Ensuite seulement, tout passe en OTA.
