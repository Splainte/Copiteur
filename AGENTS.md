# Copiteur — guide de travail

Guide pour toute IA qui travaille sur le projet (Claude, Codex, Gemini…). Le mainteneur n'est pas
développeur : lui répondre en français, simplement, sans jargon.

Client de transfert SFTP en double explorateur, façon FileZilla, pour Windows et macOS, motorisé par rclone.
Il découpe un gros fichier en plusieurs flux, et lit aussi les téléphones Android en USB sous macOS.

**À lire avant de coder : [README.fr.md](README.fr.md)**, qui contient les décisions techniques, les pièges
rencontrés, la sécurité et la publication. Ce guide ne les répète pas.

## État (2026-12-26)
v1.5.2 publiée le 03/12/2026. Mise à jour intégrée et signée, canal beta séparé.

## Architecture (tout est dans `tauri/`)
Tauri v2, React 19, TypeScript, Vite.
- `src-tauri/src/rclone.rs` : lance rclone et filtre les commandes autorisées. `engine.rs` : serveurs,
  fichiers locaux, lecteurs, couleur d'accent.
- `vault.rs` (mots de passe chiffrés), `hostkeys.rs` (identité des serveurs), `edits.rs` (modifier un
  fichier distant), `journal.rs`, `mtp.rs` (téléphones), `beta.rs`, `i18n.rs`.
- `chrome.rs` et `chrome_mac.rs` : habillage natif des fenêtres.
- `src/App.tsx` : état général et file. `FilePane.tsx` : un panneau. `NavTree.tsx` : arbre.
  `TransfersPanel.tsx` : file. `files.ts` et `chemins.ts` : logique des fichiers et des chemins.
- `src/i18n/locales/{fr,en}/` : textes, mêmes clés dans les deux langues.
- `mtp/` : programme Go qui présente le téléphone comme un serveur WebDAV local.
- `scripts/` : `prepare-bins.mjs` (rclone, empreinte vérifiée), `build-mtp.mjs`, `make-icons.mjs`.

## Commandes (depuis `tauri/`)
```bash
npm install
npm run prepare-bins
npm run tauri dev
npx tsc --noEmit                      # types
(cd src-tauri && cargo test)          # tests Rust
(cd mtp && go test ./...)             # tests du moteur téléphone
```
`cargo build` seul ne reprend pas les changements du front : passer par `npm run tauri dev` ou
`npm run tauri build`.

## Publier une version
Procédure complète dans le README, « Publier une version ». L'essentiel :
- même numéro dans `tauri.conf.json`, `Cargo.toml` et `package.json` ;
- tag **annoté** : son message devient les notes affichées dans l'app ;
- le workflow *Release* prépare un **brouillon** ; le mainteneur teste, puis publie ;
- ne jamais toucher à la clé de signature des mises à jour, ni la remplacer.

## Pièges connus, en plus du README
- `dragDropEnabled: false` est indispensable : sinon Tauri intercepte le glisser-déposer sous Windows.
- `openPath` exige un périmètre déclaré dans `capabilities/default.json`, sinon tout est refusé.
- Menus et dialogues **opaques** : sur une fenêtre Mica transparente, `backdrop-filter` donne un rendu sale.
- Colonnes de la liste en pourcentage : en pixels, le tableau déborde.
- Pas de réglages rclone par copie : ils sont posés globalement.
- Registre Windows : la constante HKEY doit être étendue par des zéros, comme dans `hkcu_dword`
  (`engine.rs`). La forme `as i32 as isize` donne un handle invalide.
- Icônes : macOS veut une marge autour du dessin (environ 82 % du cadre), Windows un dessin plein cadre.
  Toujours passer par `make-icons.mjs`, jamais par `tauri icon` seul.
- Icônes par type de fichier seulement : les vignettes de contenu ont été écartées volontairement.

## Règles de travail
- Une branche par sujet, PR vers `main`, jamais de commit direct. Fusion seulement sur accord du mainteneur.
- Tout nouveau texte existe en français et en anglais.
- Dépôt **public** : aucun secret, adresse de serveur, donnée personnelle ni information interne dans le
  code, les captures, les commits ou les PR.
