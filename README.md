# valthera-launcher-manifests

Fichiers lus par le launcher Valthera. Ils sont signés : le launcher refuse tout fichier dont la signature ne correspond pas à la clé publique écrite dans son code.

| Fichier | Contenu |
|---|---|
| `manifest.json` + `manifest.json.sig` | Mods client synchronisés dans `mods/` : jar, version, URL, SHA-256 |
| `game.json` + `game.json.sig` | Jeu installé dans `game/` : JRE 25 par plateforme, bibliothèques, natives LWJGL 3, assets, arguments JVM |

Les releases de ce dépôt hébergent les jars qui doivent être publics pour que le launcher les télécharge sans authentification : les jars client Valthera (une release par version, ex. `valthera-mod-v0.1.0`) et une copie des jars LWJGL en snapshot (`lwjgl-<version>`). Leur intégrité est garantie par le SHA-256 inscrit dans le fichier signé, pas par l'hébergeur.

Ne modifie jamais un `.json` sans le re-signer : la procédure est dans `valthera-docs`, `guide-developpement.md` § 5.1. `game.json` se régénère avec `valthera-docs/tools/gen_game_manifest.py`, jamais à la main.
