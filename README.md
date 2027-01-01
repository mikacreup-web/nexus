# NEXUS Desktop · Crystal 0.2.0

**Transformation du bureau Windows 10 et 11 — Rust + Tauri**

NEXUS est une couche de personnalisation du bureau, pas un remplacement d'Explorer. Après activation, le panneau de configuration se masque et les surfaces indépendantes restent sur le bureau.

## Téléchargement

[Compilation Windows Desktop 0.2](https://github.com/mikacreup-web/nexus/actions/runs/53186095049) · Lorsque le build réussit, téléchargez l'artefact `NEXUS-Desktop-0.2-Windows-x64` : portable, installateur et archive source. Les exécutables ne sont pas signés.

## Fonctionnalités

- Dock flottant Crystal, menu d'applications installé sur le bureau.
- Recherche des raccourcis du menu Démarrer Windows, horloge et métriques CPU/RAM.
- Masquage automatique optionnel de la barre des tâches par l'API native Windows.
- Thèmes Windows clair/sombre et deux fonds Crystal originaux.
- Démarrage avec la session facultatif.
- Sauvegarde des paramètres pris en charge avant toute transformation et restauration depuis le dock.

Explorer, le menu Démarrer et les protections Windows restent accessibles. Les widgets sont des fenêtres indépendantes et peuvent être recouverts par les autres applications. NEXUS ne modifie pas les paramètres de sécurité ni les composants système. Le fond d'écran initial est sauvegardé lorsque possible ; les diaporamas, Spotlight et configurations multi-écran ne sont pas entièrement restaurés. Décocher le changement de fond dans ces cas. Les actions natives doivent être testées sur un PC Windows.

## Code source / build

`NEXUS-Desktop-source-0.2.zip.b64` est une archive ZIP encodée en Base64 contenant le projet complet et la licence MIT. Le workflow [Windows](.github/workflows/windows.yml) vérifie son SHA-256 avant compilation. L'artefact contient aussi la version ZIP lisible des sources. L'ancien fichier `NEXUS-source.zip.b64` correspond à la version 0.1.

Pour compiler les sources localement : Node.js, Rust stable MSVC, outils C++ MSVC et WebView2, puis `npm install` et `npm run build`.

## Utilisation

Lancer NEXUS Desktop, choisir les options, cliquer sur **Transformer Windows**. Pour désactiver ou changer de thème, ouvrir les réglages depuis le dock et **Restaurer Windows** avant une nouvelle activation. Restaurer les modifications avant mise à jour ou désinstallation.

Licence MIT.
