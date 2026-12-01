# StageFlow — Notes de version / Release notes

## v2027.1.29 · 2026-11-29 · unspecified · original

# StageFlow 2027.1.29 — Windows

## Français

- Renforcement du verrouillage des projets StageFlow lors d’écritures simultanées.
- En session LIVE, les transferts de fichiers respectent des limites par projet, session et logiciel. StageFlow conserve aussi une réserve d’espace libre sur le poste qui héberge la session. Un transfert qui dépasse une limite est refusé sans modifier le projet.
- La commande **Optimiser les patchs…** et la restauration du patch d’origine d’un seul groupe restent disponibles.

## English

- Strengthened StageFlow project locking during concurrent writes.
- During a LIVE session, file transfers respect per-project, per-session and per-application limits. StageFlow also keeps storage space in reserve on the host computer. If a transfer exceeds a limit, StageFlow rejects it without changing the project.
- **Optimize patches…** and the option to restore a single band’s original patch remain available.

## macOS (Intel et Apple Silicon)

- L’optimisation des patchs et la restauration du patch d’origine d’un seul groupe sont disponibles sur Mac. Les transferts LIVE respectent les limites d’espace par projet et par session.
- Patch optimization and single-band patch restoration are available on Mac. LIVE transfers respect per-project and per-session storage limits.
- [Notes macOS en français et en anglais / macOS release notes in French and English](https://github.com/Mamat79/StageFlow/releases/download/v2027.1.29/RELEASE_NOTES_2027.1.29_MACOS.md)

Source : https://github.com/Mamat79/StageFlow/releases/tag/v2027.1.29

## v2027.1.29 · 2026-11-29 · unspecified · original

# StageFlow 2027.1.29 — Windows

## Français

- Renforcement du verrouillage des projets StageFlow lors d’écritures simultanées.
- En session LIVE, les transferts de fichiers respectent des limites par projet, session et logiciel. StageFlow conserve aussi une réserve d’espace libre sur le poste qui héberge la session. Un transfert qui dépasse une limite est refusé sans modifier le projet.
- La commande **Optimiser les patchs…** et la restauration du patch d’origine d’un seul groupe restent disponibles.

## English

- Strengthened StageFlow project locking during concurrent writes.
- During a LIVE session, file transfers respect per-project, per-session and per-application limits. StageFlow also keeps storage space in reserve on the host computer. If a transfer exceeds a limit, StageFlow rejects it without changing the project.
- **Optimize patches…** and the option to restore a single band’s original patch remain available.

Source : https://github.com/Mamat79/StageFlow/releases/tag/v2027.1.29

## v2027.1.28 · 2026-11-28 · unspecified · original

# StageFlow 2027.1.28 — Windows

## Français

Cette version est disponible sous Windows x64. La version macOS publiée est [2027.1.27](https://github.com/Mamat79/StageFlow/releases/tag/v2027.1.27).

- **Optimiser les patchs…**, à côté de **Importer des fiches…**, compare les patchs de plusieurs groupes, qu’ils aient été importés ou saisis à la main.
- Choisissez les groupes, un patch de référence si besoin et les options : paires communes entre groupes, stéréo gauche impaire/droite paire, microphonie et côté scène. L’aperçu explique les déplacements et signale les paires indisponibles. Vous pouvez verrouiller les entrées déjà câblées.
- Les variantes de micro sont présentées avec les demandes d’origine. Gardez les modèles de chaque groupe, choisissez un modèle commun ou saisissez le vôtre.
- **Restaurer un groupe…** rétablit uniquement son patch d’origine. Les autres groupes conservent leurs modifications. Le classeur Excel et la liste de matériel utilisent le patch actif.
- L’optimisation s’exécute localement sur un projet modifiable, LIVE arrêté. Vérifiez les brouillons des fiches techniques avant optimisation. Les libellés d’entrée génériques sont signalés et maintenus en place.

## English

This release is available for Windows x64. The current macOS release is [2027.1.27](https://github.com/Mamat79/StageFlow/releases/tag/v2027.1.27).

- **Optimize patches…**, next to **Import technical riders…**, compares patches across selected bands, whether the patches came from riders or were entered manually.
- Choose the bands, optionally select a reference patch, and set your options: shared input numbers, odd-left/even-right stereo, microphone choices and stage position. The preview explains moves and flags unavailable inputs. You can lock inputs that are already wired.
- Microphone choices show each band’s original request. Keep each band’s microphone, choose a shared model, or enter your own.
- **Restore a group…** restores only that group’s original patch. Other groups keep their changes. Excel exports and equipment lists use the active patch.
- Optimization runs locally on an editable project with LIVE stopped. Review rider drafts before optimizing. Generic input labels are flagged and kept in place.

Source : https://github.com/Mamat79/StageFlow/releases/tag/v2027.1.28

## v2027.1.27 · 2026-11-22 · unspecified · original

# StageFlow 2027.1.27 pour macOS / for macOS

## Français

### 2027.1.27 · macOS Apple Silicon et Intel

- **Importer des fiches techniques** accepte plusieurs PDF ou XLSX et la sélection d’un dossier avec ses sous-dossiers. Vérifiez la liste avant de lancer l’analyse.
- Après la première installation du modèle local, **OK** ramène directement à l’import si vous y avez lancé le téléchargement. **Plan de scène** se trouve juste après le bouton d’import.
- Ouvrez le plan du groupe, puis **Image du plan** pour régler sa taille et sa luminosité, la masquer ou rétablir ses réglages. L’image d’origine et les coordonnées des repères et tracés sont conservées. Ces réglages sont partagés avec StageMark 2027.1.17 pour macOS ou 2027.1.16 pour Windows.

### 2027.1.26 · Windows

- Import de dossiers et sous-dossiers, onglet **Plan de scène** par groupe, association d’une page PDF aux groupes existants et réglages de l’image du plan.

### 2027.1.25 · macOS

- Intégration du projet LIVE dans la fenêtre principale, modifications du patch dans les deux sens, repères et tracés partagés par groupe, ouverture de StageMark sur le même projet LIVE.

## English

### 2027.1.27 · Apple Silicon and Intel Macs

- **Import technical riders** accepts multiple PDF or XLSX files or a folder and its subfolders. Review the list before starting analysis.
- After the first local model installation, **OK** returns to import if you started the download there. **Stage plan** follows the import button.
- Open the group plan, then **Plan image** to resize, darken, hide, or reset the image. The source image and the positions of markers and paths are preserved. Settings are shared with StageMark 2027.1.17 for macOS or 2027.1.16 for Windows.

### 2027.1.26 · Windows

- Folder and subfolder import, a **Stage plan** tab for each group, attaching a PDF page to an existing group, and background image settings.

### 2027.1.25 · macOS

- LIVE projects in the main window, two-way patch editing, shared markers and paths per group, and opening StageMark in the same LIVE project.

Source : https://github.com/Mamat79/StageFlow/releases/tag/v2027.1.27

## v2027.1.26 · 2026-11-20 · unspecified · original

# StageFlow 2027.1.26 pour Windows

## Français

- **Importer des fiches techniques** accepte plusieurs PDF ou XLSX à la fois. **Ajouter un dossier** parcourt aussi ses sous-dossiers accessibles. Vérifiez la liste, retirez les fichiers inutiles, puis lancez l’analyse. Les fiches complémentaires d’un même groupe peuvent alimenter le même groupe.
- Lors de la première installation de l’IA locale depuis le bouton d’import, un message confirme que le modèle est installé. Cliquez sur **OK** pour ouvrir la liste d’import.
- **Plan de scène** se trouve juste après **Importer des fiches techniques**. Pour un groupe dont la fiche contient un plan importé, **Image du plan** permet de régler la taille, d’assombrir l’image, de la masquer ou de revenir aux réglages d’origine. La poignée bleue permet aussi de modifier la taille en conservant les proportions.
- Chaque groupe dispose d’un onglet **Plan de scène** pour retrouver l’image attachée. Si le plan manque dans un groupe existant, **Associer une page PDF** permet de récupérer la page du document en conservant le patch et les notes.
- **Vectoriser l’image** ajoute les contours détectés sous forme de tracés éditables. L’image d’origine reste disponible. Les réglages d’image, les tracés et les repères du plan du groupe se synchronisent avec StageMark 2027.1.15 pour Windows dans le projet local ou dans une session StageFlow LIVE compatible.
- L’ouverture de StageMark, StageDesk, StageMon ou Dante Config Editor depuis les commandes de la suite transmet le projet StageFlow courant au logiciel compatible. StageMark peut rejoindre directement la session LIVE du poste hôte ou d’un poste déjà connecté.

## English

- **Import technical riders** accepts multiple PDF or XLSX files at once. **Add folder** also looks through accessible subfolders. Review the list, remove any unwanted files, and start analysis. Complementary riders for the same group can be combined.
- When you install the local AI model for the first time from the import button, a message confirms that it is ready. Select **OK** to open the import queue.
- **Stage plan** now follows **Import technical riders**. For a group with an imported stage plot, **Plan image** lets you resize, darken, hide, or reset the original image. You can also drag the blue handle to resize while keeping the aspect ratio.
- Each group has a **Stage plan** tab to find the attached image. If an existing group is missing its plot, **Attach a PDF page** brings the page into that group and keeps its patch and notes.
- **Vectorize image** adds detected outlines as editable paths and retains the source image. Image settings, paths and markers sync with StageMark 2027.1.15 for Windows in a local project or compatible StageFlow LIVE session.
- Opening StageMark, StageDesk, StageMon or Dante Config Editor with the suite controls passes the current StageFlow project to the compatible application. StageMark can join the LIVE session directly from a host or joined workstation.

Source : https://github.com/Mamat79/StageFlow/releases/tag/v2027.1.26

## v2027.1.25 · 2026-11-19 · unspecified · original

# StageFlow 2027.1.25 pour macOS

## Français

- Depuis **Rejoindre une session**, ouvrez le projet LIVE dans la fenêtre principale de StageFlow. Le patch est éditable dans les deux sens avec un hôte compatible. **Synchroniser le patch** permet de conserver temporairement un brouillon local. À la reprise, choisissez de recevoir l’état de la session ou d’envoyer vos modifications. Les conflits sont signalés.
- Les plans importés sont partagés par groupe. Déplacez les repères du plan, tracez point par point ou suspendez la synchronisation du plan pour reprendre dans le sens choisi. StageMark 2027.1.14 pour macOS s’ouvre directement sur le même projet LIVE depuis un hôte ou un poste connecté StageFlow compatible.
- Les téléchargements Windows restent sur StageFlow 2027.1.24.

## English

- From **Join a session**, open the LIVE project in the main StageFlow window. Patch edits sync in both directions with a compatible host. Pause patch synchronization to work on a local draft. When resuming, choose to receive the session state or send your edits. Conflicts are reported.
- Imported plans are shared per group. Move markers, draw point by point, or pause plan synchronization and choose which direction to resume. StageMark 2027.1.14 for macOS opens the same LIVE project from a compatible StageFlow host or joined workstation.
- Windows downloads remain on StageFlow 2027.1.24.

Source : https://github.com/Mamat79/StageFlow/releases/tag/v2027.1.25

## v2027.1.24 · 2026-11-19 · unspecified · original

# StageFlow 2027.1.24 pour Windows

## Français

- **StageMark ouvre la session en cours.** Depuis StageFlow qui diffuse une session ou depuis un poste qui l’a rejointe, choisissez **Ouvrir StageMark** pour ouvrir le même projet LIVE dans StageMark 2027.1.13 pour Windows. StageMark protège le projet déjà ouvert avant la bascule.
- **Découverte sur le même PC.** La session StageFlow peut être détectée par StageMark sur le même ordinateur, depuis l’interface Wi-Fi ou Ethernet qui diffuse la session.
- **Reprise de la synchronisation.** Le patch et les plans de groupe se synchronisent dans les deux sens par défaut. Mettre la synchronisation en pause permet de garder les modifications sur le poste. À la reprise, choisissez de recevoir l’état de la session ou d’envoyer vos modifications locales. Les changements concurrents sont signalés.

Les téléchargements Mac Apple Silicon et Intel restent en 2027.1.21.

## English

- **StageMark opens the current session.** On either the StageFlow host or a joined workstation, choose **Open StageMark** to open the same LIVE project in StageMark 2027.1.13 for Windows. StageMark protects the currently open project before switching.
- **Discovery on the same computer.** StageMark can discover a StageFlow session on the same computer using the Wi-Fi or Ethernet interface broadcasting that session.
- **Resuming synchronization.** Patch and group plan edits are synchronized both ways by default. Pause synchronization to keep changes on the workstation. When resuming, choose to receive the session state or send your local changes. Concurrent edits are flagged.

Apple Silicon and Intel Mac downloads remain on 2027.1.21.

Source : https://github.com/Mamat79/StageFlow/releases/tag/v2027.1.24

## v2027.1.23 · 2026-11-19 · unspecified · original

# StageFlow 2027.1.23 pour Windows

## Français

- **Patch LIVE dans les deux sens.** Une saisie validée avec Entrée ou Tab sur le poste connecté rejoint le poste source. En session LIVE, Entrée et Tab valident et sélectionnent la cellule suivante. L’édition partagée est activée par défaut. Décochez **Envoyer mes modifications** pour continuer à recevoir le patch en lecture seule sur ce poste. Recochez pour reprendre l’écriture dans la même session.
- **Alertes par poste.** Une saisie depuis le poste connecté alerte les autres postes. Chacun peut acquitter ses alertes ou couper leur réception. Si l’hôte termine une saisie ou un enregistrement, StageFlow conserve la modification à envoyer. Une modification concurrente de la même cellule est signalée.
- **Plans de scène de groupe dans StageFlow et StageMark.** Ouvrez le plan importé du groupe sélectionné depuis le bandeau LIVE. Tracez point par point, déplacez les sommets ou les repères et placez les micros de votre choix. Les deux applications actualisent le même plan de groupe. Le partage de ces plans nécessite StageFlow 2027.1.23 pour Windows sur l’hôte et StageMark 2027.1.12 pour Windows pour l’édition dans StageMark.

Les téléchargements Mac Apple Silicon et Intel restent en 2027.1.21.

## English

- **Two-way LIVE patch editing.** Press Enter or Tab on the joined computer to send the confirmed edit to the host. In a LIVE session, Enter and Tab confirm the edit and select the next cell. Shared editing is on by default. Clear **Send my changes** to continue receiving patch updates in read-only mode. Select it again to resume editing in the same session.
- **Alerts by workstation.** Edits from the joined computer alert other workstations. Each workstation can acknowledge or mute its own alerts. If the host is finishing an edit or a save, StageFlow keeps the edit pending. Concurrent edits to the same cell are flagged.
- **Group stage plans in StageFlow and StageMark.** Open the selected group’s imported plan from the LIVE banner. Draw point by point, move vertices or markers, and place the microphones you choose. Both applications update the same group plan. Shared plan editing requires StageFlow 2027.1.23 for Windows on the host and StageMark 2027.1.12 for Windows in StageMark.

Apple Silicon and Intel Mac downloads remain on 2027.1.21.

Source : https://github.com/Mamat79/StageFlow/releases/tag/v2027.1.23

## v2027.1.22 · 2026-11-19 · unspecified · original

# StageFlow 2027.1.22 — Windows

## Français

- **Basculer dans la session LIVE.** Rejoignez d’abord la session dans l’aperçu en lecture seule. Cliquez sur **Basculer dans la session LIVE** pour ouvrir le projet diffusé dans la fenêtre principale. StageFlow propose d’enregistrer les modifications locales avant de basculer. Quitter la session rétablit le projet local.
- **Modifier le patch depuis les deux PC.** Avec StageFlow 2027.1.22 sur les deux postes Windows, les saisies effectuées dans la grille sont envoyées à l’hôte puis répercutées sur les postes connectés. StageFlow signale les modifications concurrentes d’une même cellule.
- **Gérer ses alertes.** Chaque poste peut recevoir, mettre en sourdine et acquitter ses alertes indépendamment. L’auteur d’une saisie ne reçoit pas sa propre alerte.

Les téléchargements Mac Apple Silicon et Intel restent en 2027.1.21.

## English

- **Switch to the LIVE session.** Join in the read-only preview, then select **Switch to LIVE session** to open the broadcast project in the main window. StageFlow offers to save local changes before switching. Leaving the session restores the local project.
- **Edit the patch from both PCs.** With StageFlow 2027.1.22 on both Windows computers, grid edits go to the host and update the connected computers. StageFlow reports conflicting edits to the same cell.
- **Manage your own alerts.** Each computer can receive, mute and acknowledge its alerts independently. The person who makes an edit does not receive their own alert.

Apple Silicon and Intel Mac downloads remain on 2027.1.21.

Source : https://github.com/Mamat79/StageFlow/releases/tag/v2027.1.22

## v2027.1.21 · 2026-11-19 · unspecified · original

# StageFlow 2027.1.21

## Français

- **Rejoindre une session StageFlow LIVE.** Depuis un autre poste, cliquez sur **Rejoindre une session LIVE…** dans StageFlow, sélectionnez le projet diffusé sur le réseau local et saisissez le code à six chiffres affiché chez l’hôte. Si le projet n’apparaît pas, saisissez l’adresse complète affichée chez l’hôte.
- **Suivre le patch en direct.** Choisissez le groupe à consulter. Le patch distant se met à jour dans une fenêtre en lecture seule, et le projet local reste ouvert. Fermez cette fenêtre ou cliquez sur **Quitter la session** pour vous déconnecter.

## English

- **Join a StageFlow LIVE session.** On another computer, select **Join a LIVE session…** in StageFlow, choose the project broadcast on the local network, and enter the host’s six-digit code. If the project is not listed, enter the full address shown on the host.
- **Follow the live patch.** Select the group to view. The remote patch updates in a read-only window, and your local project stays open. Close the window or click **Leave session** to disconnect.

Source : https://github.com/Mamat79/StageFlow/releases/tag/v2027.1.21

## v2027.1.21 · 2026-11-19 · unspecified · original

Windows 2027.1.21 est disponible. Les versions macOS Apple Silicon et Intel restent en 2027.1.20 pendant la qualification de la 2027.1.21.

# StageFlow 2027.1.21

## Français

- **Rejoindre une session StageFlow LIVE.** Depuis un autre poste, cliquez sur **Rejoindre une session LIVE…** dans StageFlow, sélectionnez le projet diffusé sur le réseau local et saisissez le code à six chiffres affiché chez l’hôte. Si le projet n’apparaît pas, saisissez l’adresse complète affichée chez l’hôte.
- **Suivre le patch en direct.** Choisissez le groupe à consulter. Le patch distant se met à jour dans une fenêtre en lecture seule, et le projet local reste ouvert. Fermez cette fenêtre ou cliquez sur **Quitter la session** pour vous déconnecter.

## English

- **Join a StageFlow LIVE session.** On another computer, select **Join a LIVE session…** in StageFlow, choose the project broadcast on the local network, and enter the host’s six-digit code. If the project is not listed, enter the full address shown on the host.
- **Follow the live patch.** Select the group to view. The remote patch updates in a read-only window, and your local project stays open. Close the window or click **Leave session** to disconnect.

Source : https://github.com/Mamat79/StageFlow/releases/tag/v2027.1.21

## v2027.1.20 · 2026-11-19 · unspecified · original

# StageFlow 2027.1.20

## Français

- **Patch commun à la demande.** La case **Commun** démarre décochée dans les nouveaux groupes et sur les nouvelles paires. Cochez-la pour utiliser le patch commun sur cette paire. Les groupes déjà enregistrés conservent leurs réglages.
- **Plans importés éditables.** Ouvrez **Plan de scène** depuis le groupe. La page de sa fiche technique s’affiche en fond. Tracez ou simplifiez le dessin, et sélectionnez les micros à placer. Vous pouvez déplacer et supprimer les repères sans modifier le patch.
- **Le même plan dans StageMark.** Ouvrez le même projet local `.stageflow` dans les deux applications. Les tracés et les repères du plan de groupe se mettent à jour dans les deux sens. Une modification concurrente est signalée. La fiche originale reste disponible en fond.

## English

- **Opt into the common patch.** New groups and newly added pairs start with **Common** unchecked. Check it to inherit the common patch for that pair. Existing groups keep their settings.
- **Editable imported stage plans.** Open **Stage plan** for the group. Use its rider page as a background. Trace or simplify the drawing and choose individual microphones to place. Move or remove markers while keeping the patch intact.
- **The same plan in StageMark.** Open the same local `.stageflow` project in both applications. The group's plan outlines and markers update both ways, and conflicting edits are reported. The original rider remains available as a background.

Source : https://github.com/Mamat79/StageFlow/releases/tag/v2027.1.20

## v2027.1.19 · 2026-11-18 · unspecified · original

# StageFlow 2027.1.19

## Français

- **Disposition modulable sur Windows.** Dans **Affichage → Disposition des panneaux**, placez les groupes, le patch et le panneau **Projet · Tableur** à gauche ou à droite. Vous pouvez les détacher et les rattacher, redimensionner les colonnes latérales et replier séparément **Projet** et **Tableur**. StageFlow mémorise la disposition. Le même menu permet de retrouver celle d’origine.
- **Panneau Projet · Tableur sur Mac.** Vous pouvez le redimensionner, l’ancrer à gauche ou à droite, le détacher et le rattacher. La disposition est mémorisée et peut être réinitialisée depuis **Affichage**.
- **Dépannage de la télécommande.** Sous le QR code, retrouvez les étapes pour vérifier le réseau local et les autorisations du navigateur sur Android, iPhone et iPad. L’édition documentaire 2027.8 les détaille dans les notices FR et EN.

## English

- **Flexible panel layout on Windows.** Use **View → Panel layout** to position Groups, Patch and **Project · Spreadsheet** on the left or right. You can undock and reattach panels, resize the side columns, and collapse **Project** and **Spreadsheet** separately. StageFlow remembers your layout. Use the same menu to restore the original layout.
- **Project · Spreadsheet on Mac.** Resize the panel, dock it on either side, or undock and reattach it. StageFlow remembers your layout. The **View** menu lets you reset it.
- **Remote control troubleshooting.** The help below the QR code walks you through checking the local network and browser permissions on Android, iPhone and iPad. Documentation edition 2027.8 covers the steps in the French and English user guides.

Source : https://github.com/Mamat79/StageFlow/releases/tag/v2027.1.19

## v2027.1.18 · 2026-11-17 · unspecified · original

# StageFlow 2027.1.18

## Français

- **Excel direct sous Windows.** Le panneau Tableur propose la synchronisation directe avec Microsoft Excel installé sur le PC, sans plugin supplémentaire. Les cellules validées sont échangées dans les deux sens sans fermer Excel ni reconstruire les feuilles à chaque saisie. Ce mode ne concerne pas Excel dans le navigateur. Décochez **Synchronisation directe** pour conserver la mise à jour manuelle à votre demande.
- **Conflits à revoir avant de poursuivre.** Un désaccord entre Excel et StageFlow, ou entre les feuilles d'édition du classeur, suspend le mode direct. Utilisez **Comparer et résoudre…** pour choisir les valeurs à conserver. Les changements de structure ou certaines mises en page demandent une mise à jour manuelle du classeur. Le direct reprend après validation. Enregistrez le projet et le fichier Excel pour conserver le travail sur disque.
- **Un seul bouton pour créer le classeur.** **Créer le classeur imprimable** remplace le doublon **Exporter Excel**. Le même classeur conserve ses cellules modifiables et ses pages destinées à l'impression.
- **Pause de toutes les alertes.** La synchronisation LIVE continue pendant la suspension. À la reprise, choisissez une seule alerte récapitulative des changements conservés, ou reprenez sans alerte de rattrapage. Le récapitulatif garde jusqu'à 200 changements et signale les éventuels détails supplémentaires omis.
- **Repérer les changements.** Dans StageFlow, le groupe, son onglet Patch et la cellule Source concernés clignotent jusqu'à l'acquittement local, y compris pour les groupes qui héritent d'un label commun. Le poste ou téléphone qui effectue la saisie ne reçoit pas sa propre alerte. Les autres destinataires gardent leur acquittement indépendant.
- **Préférences préservées.** Les préférences d'émission personnelle et de réception restent distinctes de la pause globale. Appliquer les préférences ne réactive pas les alertes suspendues. Les notes et le monitoring restent sans alerte.
- **Notices FR et EN mises à jour.** Le nouveau lot documentaire 2027.7 explique ces parcours. Sur macOS, les échanges Excel restent explicites par export puis import ou actualisation. La synchronisation directe décrite ci-dessus est réservée à Windows.

L'essai de 30 jours et les licences de la version précédente sont conservés. La licence permanente StageFlow coûte 79 € TTC. Le pack à 199 € TTC comprend StageFlow, StageDesk, StageMark et StageMon, au lieu de 276 € séparément, soit 77 € d’économie. Les autres tarifs TTC sont StageDesk 99 €, Dante Config Editor 79 €, StageMark 49 €, StageMon 49 € et Larsen Lupin 49 €.

## English

- **Direct Excel connection on Windows.** The Spreadsheet panel offers direct synchronization with Microsoft Excel installed on the PC, without an additional plugin. Committed cell edits update in both directions without closing Excel or rebuilding sheets after each edit. This mode does not apply to browser Excel. Clear **Direct synchronization** to keep manual updates on request.
- **Review conflicts before continuing.** Conflicting edits between Excel and StageFlow, or between workbook editing sheets, pause direct mode. Use **Compare and resolve…** to choose which values to keep. Structural changes and some layout changes require a manual workbook update. Direct mode resumes after validation. Save both the project and Excel file to keep your work on disk.
- **One action to create the workbook.** **Create printable workbook** replaces the duplicate **Export Excel** action. The same workbook retains its editable cells and print-ready sheets.
- **Pause all alerts.** LIVE synchronization continues while alerts are paused. When resuming, choose one summary alert of retained changes or resume without catch-up alerts. The summary retains up to 200 changes and reports any additional omitted details.
- **Find changed values.** In StageFlow, the affected group, Patch tab and Source cell pulse until locally acknowledged, including groups inheriting a common label. The computer or phone making an edit does not receive its own alert. Other recipients retain their independent acknowledgements.
- **Preserve preferences.** Personal emission and reception preferences remain separate from the global pause. Applying settings does not resume globally paused alerts. Notes and monitoring remain free of alerts.
- **Updated French and English manuals.** Documentation bundle 2027.7 explains these workflows. On macOS, Excel exchange remains explicit through export followed by import or refresh. The direct synchronization described above is available on Windows only.

The existing 30-day trial and licenses are preserved. The permanent StageFlow license costs €79 including VAT. The €199 bundle includes StageFlow, StageDesk, StageMark and StageMon, instead of €276 separately, saving €77. Other prices including VAT are StageDesk €99, Dante Config Editor €79, StageMark €49, StageMon €49 and Larsen Lupin €49.

Source : https://github.com/Mamat79/StageFlow/releases/tag/v2027.1.18

## v2027.1.17 · 2026-11-17 · unspecified · original

# StageFlow 2027.1.17

## Français

- StageFlow propose un essai complet de 30 jours. Le délai débute au premier démarrage de cette version. Une session déjà ouverte peut se poursuivre jusqu’à la fermeture du logiciel.
- La licence permanente StageFlow coûte 49 € TTC et couvre Windows et macOS. Le pack à 149 € TTC comprend les licences StageFlow, StageDesk, StageMark et StageMon.
- Pour activer StageFlow, collez le code reçu dans **Aide → Licence** en étant connecté à Internet. L’application fonctionne ensuite hors ligne.
- Vous pouvez acheter en invité et retrouver ensuite vos licences dans un compte SiLeMIO dont l’adresse e-mail vérifiée correspond à celle de la commande.

## English

- StageFlow includes a full 30-day trial, starting when you first open this release. An open session can continue until you close the app.
- The permanent StageFlow license costs €49 including VAT and supports Windows and macOS. The €149 bundle includes StageFlow, StageDesk, StageMark and StageMon licenses.
- To activate StageFlow, paste the code you receive into **Help → License** while connected to the internet. The app then works offline.
- You can buy as a guest and later retrieve your licenses in a SiLeMIO account with the same verified email address used for the order.

Source : https://github.com/Mamat79/StageFlow/releases/tag/v2027.1.17

## v2027.1.16 · 2026-11-15 · unspecified · original

# StageFlow 2027.1.16

## Français

Le lecteur repère les tableaux de patch dont la colonne est intitulée « Microphone/DI » et conserve les noms de micros qui s’étendent sur deux lignes. Les demandes d’in-ear réparties sur plusieurs lignes sont reprises en entier dans les notes du groupe, y compris les précisions comme « de secours ».

Les demandes explicites de retours restent dans les notes quand le plan de scène figure sur la même page. La recette Windows a traité trois PDF en un lot avec le modèle local et vérifié les groupes dans le projet enregistré.

Le démarrage depuis le DMG a été vérifié sur Apple Silicon. Le DMG Intel a passé les contrôles d’architecture et d’intégrité.

## English

The reader recognizes input tables with a “Microphone/DI” column and preserves microphone names that wrap onto a second line. In-ear requests spanning multiple lines are retained in the group notes, including details such as “for backup”.

Explicit monitor requests stay in the notes when the stage plot appears on the same page. Windows testing used the local model to process three PDFs in one batch and verified the groups in the saved project.

Startup from the Apple Silicon DMG was verified. The Intel DMG passed architecture and integrity checks.

Source : https://github.com/Mamat79/StageFlow/releases/tag/v2027.1.16

## v2027.1.15 · 2026-11-15 · unspecified · original

# StageFlow 2027.1.15

## Français

**Importer des fiches…** permet de préparer un lot de PDF et de classeurs XLSX, puis de lancer l’analyse. La fenêtre affiche le pourcentage du lot par étape et le fichier en cours. Dans l’aperçu, utilisez le même nom pour les fiches d’un même groupe. Validez un patch principal et, si disponible, un plan de scène. Les retours et notes complètent la fiche du groupe.

Le lecteur reconnaît les listes de canaux en espagnol et les tableaux avec colonnes Instrument et Micro. Les lignes clairement identifiées comme de l’accueil sont placées dans les notes.

Les fiches d’un même groupe sont réunies lorsque leurs noms diffèrent seulement par la casse ou les accents. Les demandes de retours sans numéro de circuit explicite restent dans les notes du groupe.

Recette Windows avec le modèle local sur trois PDF en un lot. Démarrage du DMG vérifié sur Apple Silicon et contrôles d’architecture et d’intégrité sur le DMG Intel.

## English

Use **Import technical riders…** to queue PDF and XLSX files before starting analysis. The window shows progress by completed step and identifies the current file. In the preview, give riders for the same act the same group name. Review one main patch and an optional stage plot. Monitor requests and notes complete the group.

The reader recognizes Spanish channel lists and tables with Instrument and Mic columns. Clearly identified hospitality rows go into the group notes.

Riders for the same act are merged when their names differ only in case or accents. Monitor requests without an explicit circuit number remain in the group notes.

Windows was tested with three PDFs in one batch using the local model. Startup from the Apple Silicon DMG and architecture and integrity checks for the Intel DMG passed.

Source : https://github.com/Mamat79/StageFlow/releases/tag/v2027.1.15

## v2027.1.14 · 2026-11-14 · unspecified · original

# StageFlow 2027.1.14

## Français

Sous Windows et macOS, **Importer des fiches…** et **Liste de matériel…** sont accessibles directement dans la barre du haut. Si le modèle local est absent ou désactivé, le bouton d’import ouvre sa configuration. Une fois le modèle prêt, il ouvre le sélecteur de fiches.

La liste de matériel reprend le patch et le monitoring. Modifiez les lignes, puis exportez en Word, ODT ou PDF.

Sur Mac, le démarrage depuis le DMG a été vérifié sur Apple Silicon. Le DMG Intel a passé le contrôle d’architecture et d’intégrité. L’ouverture complète de l’application sur un Mac Intel reste à vérifier.

## English

On Windows and macOS, **Import technical riders…** and **Equipment list…** are available directly in the main toolbar. If the local model is missing or disabled, the import button opens its settings. Once the model is ready, the button opens the file picker.

The equipment list uses the patch and monitor circuits. Edit the rows and export to Word, ODT or PDF.

On Mac, launching the app from the DMG was verified on Apple Silicon. The Intel DMG passed architecture and integrity checks. Launching the full application on an Intel Mac remains unverified.

Source : https://github.com/Mamat79/StageFlow/releases/tag/v2027.1.14

## v2027.1.14 · 2026-11-14 · unspecified · original

# StageFlow 2027.1.14

## Français

Sous Windows, **Importer des fiches…** et **Liste de matériel…** sont accessibles directement dans la barre du haut. Si le modèle local est absent ou désactivé, le bouton d’import ouvre sa configuration. Une fois le modèle prêt, il ouvre le sélecteur de fiches.

La liste de matériel reprend le patch et le monitoring. Modifiez les lignes, puis exportez en Word, ODT ou PDF.

## English

On Windows, **Import technical riders…** and **Equipment list…** are available directly in the main toolbar. If the local model is missing or disabled, the import button opens its settings. Once the model is ready, the button opens the file picker.

The equipment list uses the patch and monitor circuits. Edit the rows and export to Word, ODT or PDF.

Source : https://github.com/Mamat79/StageFlow/releases/tag/v2027.1.14

## v2027.1.13 · 2026-11-14 · unspecified · original

# StageFlow 2027.1.13

Disponible pour Windows x64 et macOS (Apple Silicon et Intel).

Available for Windows x64 and macOS (Apple Silicon and Intel).

## Français

**Import automatique des fiches techniques.** Sélectionnez plusieurs PDF ou classeurs XLSX. Vérifiez le patch principal, les retours, les notes et la page du plan dans l’aperçu avant de créer les groupes. Donnez le même nom aux fiches d’un même artiste pour les réunir. StageFlow propose d’agrandir le projet si un patch utilise une paire au-delà de sa capacité actuelle. Le repère **Import auto** reste visible dans la liste des groupes.

**Modèle local en option.** Dans le menu Fichier, choisissez le dossier où télécharger Qwen3 1.7B Q4_K_M (1,28 Go). L’analyse s’effectue sur votre ordinateur. Les réglages permettent de désactiver la fonction et de retirer le modèle téléchargé par StageFlow.

**Plans par groupe.** La page PDF choisie s’ouvre comme image de référence dans StageFlow et dans le panneau Patch de StageMark avec un projet local enregistré. Sur Windows, choisissez AutoCAD complet ou LT pour ouvrir le DXF exporté. Gardez le fichier PNG lié à côté du DXF.

**Liste de matériel.** La commande du menu Fichier reprend les références du patch et les quantités du monitoring. Ajustez le tableau, choisissez entre le besoin maximal par référence pour des passages successifs et le cumul pour des groupes équipés simultanément, puis exportez en Word, ODT ou PDF.

## English

**Automatic technical rider import.** Select several PDFs or XLSX workbooks. Review the main patch, monitor circuits, notes and stage plot page before adding groups. Give riders for the same artist the same group name to combine them. StageFlow offers to expand the project when an imported channel exceeds its current capacity. The **Auto import** label stays visible in the group list.

**Optional local model.** Use the File menu to choose where to download Qwen3 1.7B Q4_K_M (1.28 GB). Analysis runs on your computer. You can disable the feature and remove the model downloaded by StageFlow in its settings.

**Stage plots by group.** The selected PDF page opens as a reference image in StageFlow and in the StageMark Patch panel for a saved local StageFlow project. On Windows, choose AutoCAD or AutoCAD LT to open the exported DXF. Keep the linked PNG next to the DXF.

**Equipment list.** The File menu command collects patch references and monitor quantities. Edit the table, choose between peak per-model requirements for successive acts and combined quantities for simultaneous setups, then export to Word, ODT or PDF.

## Qualification macOS / macOS qualification

Apple Silicon : démarrage depuis le DMG monté, projet de test ouvert et fermeture normale. Les outils PDF, OCR et PNG ont été testés en arm64 et en x64 sous Rosetta. Le démarrage de l’application Intel complète sur un Mac Intel physique reste à vérifier. Les DMG sont signés ad hoc, sans notarisation Apple.

Apple Silicon: the mounted DMG launched, opened a test project and quit normally. PDF reading, OCR and PNG rendering ran natively on arm64 and under Rosetta on x64. Full application startup on a physical Intel Mac remains unverified. The DMGs are ad hoc signed and lack Apple notarization.

Source : https://github.com/Mamat79/StageFlow/releases/tag/v2027.1.13

## v2027.1.13 · 2026-11-14 · unspecified · original

# StageFlow 2027.1.13 · Windows

Cette livraison est disponible pour Windows x64. StageFlow 2027.1.12 reste disponible sur Mac pendant la recette.
This release is available for Windows x64. StageFlow 2027.1.12 remains available for Mac during qualification.

# StageFlow 2027.1.13

## Français

**Import automatique des fiches techniques.** Sélectionnez plusieurs PDF ou classeurs XLSX. Vérifiez le patch principal, les retours, les notes et la page du plan dans l’aperçu avant de créer les groupes. Donnez le même nom aux fiches d’un même artiste pour les réunir. StageFlow propose d’agrandir le projet si un patch utilise une paire au-delà de sa capacité actuelle. Le repère **Import auto** reste visible dans la liste des groupes.

**Modèle local en option.** Dans le menu Fichier, choisissez le dossier où télécharger Qwen3 1.7B Q4_K_M (1,28 Go). L’analyse s’effectue sur votre ordinateur. Les réglages permettent de désactiver la fonction et de retirer le modèle téléchargé par StageFlow.

**Plans par groupe.** La page PDF choisie s’ouvre comme image de référence dans StageFlow et dans le panneau Patch de StageMark avec un projet local enregistré. Sur Windows, choisissez AutoCAD complet ou LT pour ouvrir le DXF exporté. Gardez le fichier PNG lié à côté du DXF.

**Liste de matériel.** La commande du menu Fichier reprend les références du patch et les quantités du monitoring. Ajustez le tableau, choisissez entre le besoin maximal par référence pour des passages successifs et le cumul pour des groupes équipés simultanément, puis exportez en Word, ODT ou PDF.

## English

**Automatic technical rider import.** Select several PDFs or XLSX workbooks. Review the main patch, monitor circuits, notes and stage plot page before adding groups. Give riders for the same artist the same group name to combine them. StageFlow offers to expand the project when an imported channel exceeds its current capacity. The **Auto import** label stays visible in the group list.

**Optional local model.** Use the File menu to choose where to download Qwen3 1.7B Q4_K_M (1.28 GB). Analysis runs on your computer. You can disable the feature and remove the model downloaded by StageFlow in its settings.

**Stage plots by group.** The selected PDF page opens as a reference image in StageFlow and in the StageMark Patch panel for a saved local StageFlow project. On Windows, choose AutoCAD or AutoCAD LT to open the exported DXF. Keep the linked PNG next to the DXF.

**Equipment list.** The File menu command collects patch references and monitor quantities. Edit the table, choose between peak per-model requirements for successive acts and combined quantities for simultaneous setups, then export to Word, ODT or PDF.

Source : https://github.com/Mamat79/StageFlow/releases/tag/v2027.1.13

## v2027.1.12 · 2026-11-09 · unspecified · original

# StageFlow 2027.1.12

## Français

Le patch distingue mieux le groupe actif et la ligne sélectionnée. La colonne
**Origine** indique si les valeurs viennent du Commun, du groupe, ou des deux.
Une modification dans le groupe peut remplacer une valeur héritée tout en
laissant les autres champs liés au Commun.

**Enregistrer** est dans l’en-tête, où l’état de la session LIVE est visible.
Le panneau **Projet · Tableur** se replie pour libérer de la place dans la grille.
Les commandes du plan de scène et de la suite restent accessibles.

## English

The patch makes the active group and selected row easier to identify. The
**Origin** column shows whether the displayed values come from Common, the
group, or both. Editing an inherited value in a group leaves the other inherited
fields linked to Common.

**Save** is in the header, where the current LIVE session state is visible.
Collapse **Project · Spreadsheet** to give the patch grid more room. Stage plan
and suite controls remain accessible.

Source : https://github.com/Mamat79/StageFlow/releases/tag/v2027.1.12

## v2027.1.11 · 2026-10-26 · unspecified · original

# StageFlow 2027.1.11

## Français

L'interface Windows et Mac adopte des surfaces plus sobres et une hiérarchie
commune aux outils de la suite. Les thèmes clair et sombre, la langue choisie
et les raccourcis existants sont conservés.

Le patch garde sa liste de groupes à gauche et davantage d'espace au centre.
Le panneau Projet / Tableur peut être masqué et réaffiché sans perdre une
saisie. Enregistrer, le plan de scène et les contrôles externes sont directement
accessibles. Les commandes de fichier, de groupe et d'import/export restent
disponibles dans leurs menus et panneaux.

Une bande compacte présente les six intégrations réelles de la console.
Les détails, les choix de connexion et les actions supplémentaires restent
accessibles dans la console développée. Le mode fenêtre compacte est conservé.
Les états affichés proviennent toujours du projet et des connexions réels.

Cette évolution conserve le patch commun et ses valeurs héritées, les onglets
Monitoring et Notes, les 29 commandes externes et la distinction entre données
LIVE et notifications. La liaison Excel Windows reste une mise à jour volontaire
avec comparaison des différences. Le Mac garde ses fonctions natives d'import,
d'export et d'actualisation ; aucune liaison COM Windows n'est annoncée sur Mac.
Le rendu Mac conserve OpenGL avec repli logiciel.

Les guides PDF approuvés restent inchangés ; l'aide complémentaire des contrôles
externes documente les 29 commandes. Les essais logiciels ne remplacent pas une
recette de Stream Deck, d'audio ou de projection sur du matériel réel.

## English

The native Windows and Mac interfaces use quieter surfaces and a hierarchy
shared with the suite. Existing light/dark theme and language preferences and
keyboard shortcuts are retained.

The patch keeps its group list on the left and gains central working space.
The Project / Spreadsheet inspector can be folded and reopened without losing
an edit. Save, stage plans and external controls are directly accessible.
Existing file, group and import/export commands remain in their menus and panels.

A compact strip displays all six actual suite integrations. Expanded console
details retain connection choices and additional actions. The dedicated compact
window mode remains available. Status always comes from actual project and
connection state.

Common patch inheritance, Monitoring and Notes, all 29 external commands and
the distinction between LIVE data and notifications are preserved. Windows Excel
linking still uses explicit updates and a difference comparison. Mac retains
native import/export/refresh features; Windows COM linking is not advertised
on Mac. Mac rendering retains OpenGL with a software fallback.

The approved PDF guides remain unchanged; the external-controls supplement
documents all 29 commands. Software checks do not certify physical Stream Deck,
audio or projection hardware.


Qualification Windows : actual Setup extracted, installed and checked with preserved personal data; internal native WPF renders and isolated installed startup passed. macOS : ARM DMG startup/project/normal quit passed nonvisually; Intel cross-built/static only. Windows unsigned; Mac ad-hoc, no Developer ID/notarization. Physical audio, Stream Deck/MIDI, projection and cross-machine networking remain unqualified. See the two qualification documents and SHA256SUMS-2027.1.11-all-platforms.txt.

Source : https://github.com/Mamat79/StageFlow/releases/tag/v2027.1.11

## v2027.1.10 · 2026-10-25 · unspecified · original

# StageFlow 2027.1.10

## Français

Le pilotage Stream Deck dispose de 29 commandes pour StageFlow, StageMark et
StageMon. Cinq commandes ajoutent la pause des alertes LIVE, leur réactivation,
le basculement ON/OFF, la reprise avec envoi volontaire des changements en pause
et l'acquittement sur le poste StageFlow.

La pause suspend les notifications centrales ; les données LIVE continuent de
circuler. Reprendre seul ne rejoue rien. Reprendre + envoyer diffuse le premier
ancien nom → dernier nom par champ, une seule fois. Les retours à la valeur
initiale et les changements déjà republiés sont écartés. Les préférences locales
d'émission/réception restent respectées. Le tampon éphémère conserve les 200
derniers champs et signale un dépassement ; il s'efface avec la session.
Monitoring et notes restent sans alertes.

Le plugin Stream Deck 2026.3.1.0 corrige son accès au catalogue au démarrage et
attend l'acceptation de StageFlow avant d'afficher OK. Refus et absence de
confirmation affichent un avertissement, sans nouvelle tentative automatique.
Un ancien hôte doit être mis à jour avec le plugin correspondant.

Groupe suivant/précédent, sélection directe, BLACKOUT/AFFICHER de la projection
StageMark et commandes de patch/cues/audio StageMon sont conservés. StageMark
et StageMon doivent être connectés au projet LIVE courant. La configuration
se trouve dans **Outils → OSC · MIDI · Stream Deck**.

Affichage Mac : OpenGL avec repli logiciel lorsque l'accélération n'est pas
disponible. Le repli Metal utilisé auparavant a rencontré des erreurs de
compilation de shaders pendant la qualification sur Mac.

Les PDF approuvés du lot 2027.4 restent inchangés et décrivent les 24 commandes
antérieures. Les cinq nouvelles et une disposition de 15 touches sont expliquées
dans l'aide complémentaire des contrôles externes. Cette évolution ne vaut pas
validation d'un Stream Deck physique, de la projection ou de l'audio sur site.

## English

Stream Deck control provides 29 commands for StageFlow, StageMark and StageMon.
Five new commands pause/resume LIVE alerts, toggle them, resume and explicitly
send paused changes, and acknowledge alerts on the StageFlow host only.

Pausing notifications does not stop LIVE data. Resume alone never replays
history. Resume + send publishes each field's first old name → latest name
once, discarding reverted or subsequently published changes. Individual
emission/reception mute remains respected. The session-only buffer retains the
latest 200 fields, reports overflow and clears when the session ends.
Monitoring and notes still produce no label alerts.

Stream Deck plugin 2026.3.1.0 fixes catalogue loading at startup and waits for
StageFlow acceptance before showing OK. Refusals or missing confirmation show
a warning without automatic retries. Update StageFlow and its matching plugin
together. Next/previous group, direct selection, connected StageMark projection
BLACKOUT/SHOW and StageMon patch/cue/audio commands remain available under
**Tools → OSC · MIDI · Stream Deck**.

Mac rendering uses OpenGL with a software fallback when acceleration is
unavailable. The previous Metal fallback encountered shader compilation
errors during Mac qualification.

The approved 2027.4 PDFs remain unchanged and describe the previous 24 commands.
The supplementary external-controls help documents the five additions and a
15-key layout. This update does not certify physical Stream Deck hardware,
projection or onsite audio.

## Qualification et fichiers / Qualification and downloads

Windows x64 : installeur non signé / unsigned installer. macOS 14+ : Apple Silicon et Intel, signature d'intégrité ad-hoc, sans Developer ID ni notarisation / no Developer ID or notarization.

[Qualification Windows FR/EN](https://github.com/Mamat79/StageFlow/blob/v2027.1.10/QUALIFICATION-WINDOWS-2027.1.10.md) · [Qualification Mac FR/EN](https://github.com/Mamat79/StageFlow/blob/v2027.1.10/QUALIFICATION-MACOS-2027.1.10.md) · [Toutes les sommes SHA-256 / All checksums](https://github.com/Mamat79/StageFlow/releases/download/v2027.1.10/SHA256SUMS-2027.1.10-all-platforms.txt).

Plugins Stream Deck 2026.3.1.0 distincts pour Windows et Mac / separate matching Windows and Mac plugins. Les quatre PDF approuvés restent inchangés ; voir EXTERNAL-CONTROLS.md pour les 29 commandes / approved PDFs unchanged, see the addendum for 29 commands.

Source Windows : `32c4890` ; produit Mac : `d3bcbd3` ; recette Mac : `1a5ca52`. Aucun essai matériel physique Stream Deck/MIDI/audio/projection ni exécution Intel native revendiqué / no physical hardware or native Intel execution acceptance claimed.

Source : https://github.com/Mamat79/StageFlow/releases/tag/v2027.1.10

## v2027.1.10 · 2026-10-25 · unspecified · original

# StageFlow 2027.1.10

## Français

Le pilotage Stream Deck dispose de 29 commandes pour StageFlow, StageMark et
StageMon. Cinq commandes ajoutent la pause des alertes LIVE, leur réactivation,
le basculement ON/OFF, la reprise avec envoi volontaire des changements en pause
et l'acquittement sur le poste StageFlow.

La pause suspend les notifications centrales ; les données LIVE continuent de
circuler. Reprendre seul ne rejoue rien. Reprendre + envoyer diffuse le premier
ancien nom → dernier nom par champ, une seule fois. Les retours à la valeur
initiale et les changements déjà republiés sont écartés. Les préférences locales
d'émission/réception restent respectées. Le tampon éphémère conserve les 200
derniers champs et signale un dépassement ; il s'efface avec la session.
Monitoring et notes restent sans alertes.

Le plugin Stream Deck 2026.3.1.0 corrige son accès au catalogue au démarrage et
attend l'acceptation de StageFlow avant d'afficher OK. Refus et absence de
confirmation affichent un avertissement, sans nouvelle tentative automatique.
Un ancien hôte doit être mis à jour avec le plugin correspondant.

Groupe suivant/précédent, sélection directe, BLACKOUT/AFFICHER de la projection
StageMark et commandes de patch/cues/audio StageMon sont conservés. StageMark
et StageMon doivent être connectés au projet LIVE courant. La configuration
se trouve dans **Outils → OSC · MIDI · Stream Deck**.

Affichage Mac : OpenGL avec repli logiciel lorsque l'accélération n'est pas
disponible. Le repli Metal utilisé auparavant a rencontré des erreurs de
compilation de shaders pendant la qualification sur Mac.

Les PDF approuvés du lot 2027.4 restent inchangés et décrivent les 24 commandes
antérieures. Les cinq nouvelles et une disposition de 15 touches sont expliquées
dans l'aide complémentaire des contrôles externes. Cette évolution ne vaut pas
validation d'un Stream Deck physique, de la projection ou de l'audio sur site.

## English

Stream Deck control provides 29 commands for StageFlow, StageMark and StageMon.
Five new commands pause/resume LIVE alerts, toggle them, resume and explicitly
send paused changes, and acknowledge alerts on the StageFlow host only.

Pausing notifications does not stop LIVE data. Resume alone never replays
history. Resume + send publishes each field's first old name → latest name
once, discarding reverted or subsequently published changes. Individual
emission/reception mute remains respected. The session-only buffer retains the
latest 200 fields, reports overflow and clears when the session ends.
Monitoring and notes still produce no label alerts.

Stream Deck plugin 2026.3.1.0 fixes catalogue loading at startup and waits for
StageFlow acceptance before showing OK. Refusals or missing confirmation show
a warning without automatic retries. Update StageFlow and its matching plugin
together. Next/previous group, direct selection, connected StageMark projection
BLACKOUT/SHOW and StageMon patch/cue/audio commands remain available under
**Tools → OSC · MIDI · Stream Deck**.

Mac rendering uses OpenGL with a software fallback when acceleration is
unavailable. The previous Metal fallback encountered shader compilation
errors during Mac qualification.

The approved 2027.4 PDFs remain unchanged and describe the previous 24 commands.
The supplementary external-controls help documents the five additions and a
15-key layout. This update does not certify physical Stream Deck hardware,
projection or onsite audio.

## Qualification et fichiers / Qualification and downloads

Windows x64 : installeur non signé / unsigned installer. macOS 14+ : Apple Silicon et Intel, signature d'intégrité ad-hoc, sans Developer ID ni notarisation / no Developer ID or notarization.

[Qualification Windows FR/EN](https://github.com/Mamat79/StageFlow/blob/v2027.1.10/QUALIFICATION-WINDOWS-2027.1.10.md) · [Qualification Mac FR/EN](https://github.com/Mamat79/StageFlow/blob/v2027.1.10/QUALIFICATION-MACOS-2027.1.10.md) · [Toutes les sommes SHA-256 / All checksums](https://github.com/Mamat79/StageFlow/releases/download/v2027.1.10/SHA256SUMS-2027.1.10-all-platforms.txt).

Plugins Stream Deck 2026.3.1.0 distincts pour Windows et Mac / separate matching Windows and Mac plugins. Les quatre PDF approuvés restent inchangés ; voir EXTERNAL-CONTROLS.md pour les 29 commandes / approved PDFs unchanged, see the addendum for 29 commands.

Source Windows : `32c4890` ; produit Mac : `d3bcbd3` ; recette Mac : `1a5ca52`. Aucun essai matériel physique Stream Deck/MIDI/audio/projection ni exécution Intel native revendiqué / no physical hardware or native Intel execution acceptance claimed.

Source : https://github.com/Mamat79/StageFlow/releases/tag/v2027.1.10

## v2027.1.9 · 2026-10-17 · unspecified · original

StageFlow 2027.1.9 — Windows et macOS

# StageFlow 2027.1.9 — Windows et macOS

## Français

Windows provient de `c855b1820281592c27feb19e4553a6c1fa6945ca`. Les quatre fichiers macOS déjà publiés restent strictement inchangés et proviennent de `bbd980c0c7f858ed53fb3c04bc3f378308cace50`. Le correctif de fermeture concerne Windows ; aucun nouveau paquet Mac n'a été reconstruit pour ce correctif.

### Windows

La fermeture finale est reportée après l'événement de fermeture WPF. Cela évite de devoir demander deux fois de quitter lorsque les opérations de nettoyage hors ligne se terminent immédiatement.

- Version installée : `2027.1.9+c855b1820281592c27feb19e4553a6c1fa6945ca`, fichiers Windows 2027.1.9.0, x64 autonome.
- Installeur `StageFlow-Setup.exe` : 63554632 octets, SHA-256 `9fb61cc666bbd7af9d6bda1ff6565e0292775d66c825261d015c66dce0b8a0b4`. Installeur non signé Authenticode.
- Recette officielle exécutée sur Windows ; guides approuvés vérifiés. L'extraction de cet installeur retrouve exactement les 631 fichiers applicatifs et les 5 fichiers du connecteur AutoCAD construits.
- 28 essais ciblés réussis chez le propriétaire des sources (3 WPF et 25 sauvegarde/workspace/arrêt/contrats) ; ils ne sont pas comptés comme de nouveaux essais rejoués par l'atelier.
- Dans la véritable application extraite de cet installeur : projet synthétique V1 de 42 paires et deux groupes copié explicitement vers V2, modification enregistrée puis retrouvée à la réouverture. Les 12 fichiers de départ sont intacts. Chaque instance quitte dès sa première demande normale de fermeture, sans arrêt forcé.
- Installation personnelle standard 2027.1.8 vers 2027.1.9 réussie, même identifiant et emplacement, après deux sauvegardes sur disques physiques distincts et répétition de restauration isolée : 709 fichiers / 232098739 octets dans chaque copie, droits, registre et 2220 dates contrôlés. Le connecteur déjà installé est mis à jour ; AutoCAD était fermé.
- Les 631 fichiers applicatifs et les 5 fichiers du connecteur installés sont conformes. Les 57 fichiers existants du profil, des sauvegardes Excel et du projet personnel sont identiques. Le démarrage ajoute seulement un journal de diagnostic. La véritable application installée démarre en français/thème sombre et quitte dès sa première demande, sans profil de test.
- Exactement un raccourci Bureau `StageFlow v2027`, vers le bon exécutable.

Limites : nettoyage immédiat hors ligne qualifié ; pas de nouvelle recette Excel actif, des dialogues Enregistrer/Annuler, de toute la matrice langues/thèmes/DPI ni du matériel réseau, MIDI, Stream Deck ou AutoCAD. Les notices sont les quatre PDF approuvés, vérifiés octet pour octet ; pas de nouvelle recette visuelle PDF. La restauration a été exercée dans un dossier isolé, pas en remplaçant ensuite le profil personnel par une ancienne version.

V1 reste le parcours par défaut. V2 nécessite une nouvelle copie locale explicite ; aucune migration automatique sur place. V2 réseau/LIVE/AutoCAD n'est pas pris en charge dans cette tranche. Gardez l'original V1 pour les applications anciennes. Les limites déjà publiées concernant les échecs en milieu de copie et les destinations injectées tardivement restent ouvertes.

### macOS — paquets existants conservés

macOS 14 minimum selon les paquets autonomes .NET/ASP.NET 10.0.13. Le producteur Mac rapporte 508 tests Mac réussis et un lancement ARM depuis DMG monté en lecture seule, sans recette visuelle ; Intel est compilé et inspecté, sans exécution native Intel. Signature ad hoc, sans Developer ID ni notarisation. Démontage propre du DMG non établi indépendamment. Ces résultats ne sont pas de nouveaux contrôles Windows. Les quatre fichiers Mac et leurs sommes restent inchangés.

## English

Windows is built from `c855b1820281592c27feb19e4553a6c1fa6945ca`. The existing four macOS assets remain byte-for-byte unchanged, built from `bbd980c0c7f858ed53fb3c04bc3f378308cace50`. This deferred-final-close fix is Windows-specific; no Mac package was rebuilt for it.

The actual Windows Setup was extracted and its 631 application files plus 5 AutoCAD connector files matched the build. A real native synthetic 42-pair/two-group V1 project was explicitly copied to V2, edited, saved and reopened with the edit preserved; all 12 original files remain unchanged. Both native instances exited after their first normal close request. The source owner's 28 targeted passing tests were not rerun or counted again here.

The standard personal upgrade from 2027.1.8 to 2027.1.9 completed successfully with the same application ID and path. Two backups on distinct physical disks and one isolated restore copy each verified 709 files / 232098739 bytes, including permissions, registry and 2220 timestamps. The installed application and existing optional AutoCAD connector matched the verified payload. All 57 existing profile, Excel-backup and personal-project files were preserved; starting the app only added a diagnostic log. The actual installed app started without test-profile overrides and exited on its first close request. One correctly targeted StageFlow v2027 desktop shortcut was verified. Setup is unsigned; its 63554632 bytes have SHA-256 `9fb61cc666bbd7af9d6bda1ff6565e0292775d66c825261d015c66dce0b8a0b4`.

Acceptance covers the immediate offline cleanup path and the observed French/dark interface. Active Excel cleanup, interactive Save/Cancel, the complete language/theme/DPI matrix and physical network/MIDI/Stream Deck/AutoCAD were not newly qualified. The four approved PDFs were checked byte-for-byte, with no new PDF visual review. Restore rehearsal was isolated; no personal downgrade was performed.

V1 remains the default. V2 requires an explicit new local copy, without automatic in-place migration; V2 LAN/LIVE/AutoCAD exchange is not supported in this tranche. Retain V1 originals for older apps. Previously stated mid-copy failure and late destination-injection limitations remain open.

Existing macOS packages declare macOS 14 minimum, self-contained .NET/ASP.NET 10.0.13. The Mac producer reported 508 passing Mac tests and an ARM launch from a read-only mounted DMG without visual acceptance. Intel was cross-built and inspected, not run on native Intel. Ad-hoc integrity signing only; no Developer ID or notarization. Clean DMG unmount was not independently established. These are separate producer results, not new Windows tests.


## Downloads / Téléchargements

- [StageFlow-Setup.exe](https://github.com/Mamat79/StageFlow/releases/download/v2027.1.9/StageFlow-Setup.exe)
- [StageFlow-Setup.exe.sha256](https://github.com/Mamat79/StageFlow/releases/download/v2027.1.9/StageFlow-Setup.exe.sha256)
- [Guide-Suite-SiLeMIO-FR.pdf](https://github.com/Mamat79/StageFlow/releases/download/v2027.1.9/Guide-Suite-SiLeMIO-FR.pdf)
- [SiLeMIO-Suite-Guide-EN.pdf](https://github.com/Mamat79/StageFlow/releases/download/v2027.1.9/SiLeMIO-Suite-Guide-EN.pdf)
- [StageFlow-Notice-FR.pdf](https://github.com/Mamat79/StageFlow/releases/download/v2027.1.9/StageFlow-Notice-FR.pdf)
- [StageFlow-User-Guide-EN.pdf](https://github.com/Mamat79/StageFlow/releases/download/v2027.1.9/StageFlow-User-Guide-EN.pdf)
- [SiLeMIO-StageFlow.streamDeckPlugin](https://github.com/Mamat79/StageFlow/releases/download/v2027.1.9/SiLeMIO-StageFlow.streamDeckPlugin)
- [suite-guides-manifest.json](https://github.com/Mamat79/StageFlow/releases/download/v2027.1.9/suite-guides-manifest.json)
- [QUALIFICATION-WINDOWS-2027.1.9.md](https://github.com/Mamat79/StageFlow/releases/download/v2027.1.9/QUALIFICATION-WINDOWS-2027.1.9.md)
- [SHA256SUMS-2027.1.9-Windows.txt](https://github.com/Mamat79/StageFlow/releases/download/v2027.1.9/SHA256SUMS-2027.1.9-Windows.txt)

Source : https://github.com/Mamat79/StageFlow/releases/tag/v2027.1.9

## v2027.1.8 · 2026-10-12 · unspecified · original

# StageFlow 2027.1.8 — Tableur et mise à jour volontaire

## Français

La liaison avec Excel de bureau Windows détecte les changements sans les transmettre à chaque saisie. Dans le panneau **Tableur**, l’état précise si Excel ou StageFlow attend une mise à jour. **Mettre à jour…** affiche un comparatif puis applique les changements ensemble après validation.

- Les modifications indépendantes sont réunies automatiquement. Chaque conflit permet de conserver séparément la valeur StageFlow ou Excel. Annuler garde les deux versions en attente.
- Les sources, micros et commentaires communs se modifient directement dans **Commun**, ainsi que les sources et micros de groupe dans leurs colonnes existantes. Sa présentation est conservée. Les différences entre Commun et Édition Patch peuvent aussi être choisies dans le comparatif.
- Une saisie ou un changement fait pendant la comparaison empêche l’application d’une décision devenue obsolète.
- Une copie du classeur précède chaque transfert. Un échec conserve la base précédente, indique la mise à jour non terminée et permet une nouvelle comparaison.
- **Tableur** rassemble le classeur lié, son affichage dans Excel, le classeur imprimable et le PDF. Les exports utilisent les données actuelles de StageFlow et signalent les modifications Excel détectées qui attendent leur import.

Le patch complet au recto et Monitoring/Notes au verso restent disponibles. L’actualisation des fiches peut prendre quelques secondes, mais elle est déclenchée à votre demande. Enregistrez le projet et le classeur selon votre utilisation habituelle ; la synchronisation ne remplace pas l’enregistrement. La connexion n’est jamais reprise automatiquement au démarrage.

La liaison nécessite Microsoft Excel de bureau sous Windows. Elle ne fournit pas de complément Office et ne relie pas Excel pour le web ou Excel pour Mac. Les fonctions existantes de projet, Monitoring, Notes, export XLSX et impression sur macOS sont conservées.

## English

The Windows desktop Excel link detects changes without sending data on every edit. The **Spreadsheet** panel identifies whether Excel or StageFlow needs updating. **Update…** opens a comparison and applies the changes together after confirmation.

- Independent edits merge automatically. Choose StageFlow or Excel separately for every conflict. Cancel keeps both versions pending.
- Edit sources, microphones and common comments directly on **Commun**, including group-specific source and microphone columns, with its existing appearance. The comparison also resolves different edits in Commun and Edition Patch.
- A change made during review prevents stale decisions from being applied.
- A complete workbook copy precedes each transfer. An error keeps the previous baseline, reports an unfinished update and allows a fresh comparison.
- **Spreadsheet** groups the linked workbook, Show Excel, printable workbook and PDF. Exports use current StageFlow data and warn about detected Excel edits awaiting import.

The complete patch on the front and Monitoring/Notes on the reverse remain available. Sheet refresh can take a few seconds and happens only when requested. Save the project and workbook as usual; synchronization does not replace saving. The link never reconnects automatically at startup.

Linking requires Windows desktop Microsoft Excel. This release does not install an Office add-in or link Excel for the web or Mac. Existing macOS project, Monitoring, Notes, XLSX export and printing features are preserved.


## Livraison / Delivery

Windows 2027.1.8 conservé / retained ; ajout macOS 2027.1.8 qualifié séparément / separately qualified macOS addition. 41 nouveaux contrôles sur DLL livrées / 41 new checks on delivered DLLs. Actual Setup contents and four PDF pages verified.

[Contrôles et limites / checks and limits](https://github.com/Mamat79/StageFlow/releases/download/v2027.1.8/QUALIFICATION-WINDOWS-2027.1.8.md).


[Windows Setup](https://github.com/Mamat79/StageFlow/releases/download/v2027.1.8/StageFlow-Setup.exe) · [Mac Apple Silicon 2027.1.8](https://github.com/Mamat79/StageFlow/releases/download/v2027.1.8/StageFlow-2027.1.8-macos-arm64.dmg) · [Mac Intel 2027.1.8](https://github.com/Mamat79/StageFlow/releases/download/v2027.1.8/StageFlow-2027.1.8-macos-x64.dmg)


---

## macOS 2027.1.8 / Mac 2027.1.8

Correction de la concurrence entre sauvegarde LIVE automatique et sauvegarde explicite. Windows reste sur son paquet déjà livré ; ses 41 contrôles Excel/WPF sont distincts des contrôles Mac.

Mac source: `c8e31774d9c6a9551012fd23d680271634717a4e`; Windows source: `c94b10d5c48531353566e9b59ea00d110321f799`. Desktop Excel linking is Windows-only.

**Qualification Mac :** 42 tests Mac et 424 tests au total ont réussi sur le runner Apple Silicon. Le véritable DMG ARM a été monté et son application démarrée avec un projet, sans recette visuelle. Les deux paquets autonomes .NET 10 exigent macOS 14 ou ultérieur ; leurs architectures et les quatre guides approuvés ont été vérifiés. Le paquet Intel a été construit sur Apple Silicon et inspecté, sans exécution sur un Mac Intel. Signatures d’intégrité ad-hoc vérifiées, sans Developer ID ni notarisation Apple. Pas de recette complète des clics/clavier, du matériel MIDI/Stream Deck ou du réseau physique. La liaison Excel de bureau reste réservée à Windows.

**Mac qualification:** 42 Mac tests and 424 tests overall passed on the Apple Silicon runner. The actual ARM DMG was mounted and its application started with a project; this was a nonvisual launch. Both self-contained .NET 10 packages require macOS 14 or later; architectures and the four approved guides were verified. The Intel package was built on Apple Silicon and structurally inspected, without execution on a native Intel Mac. Ad-hoc integrity signatures were verified; no Apple Developer ID signing or notarization. Full mouse/keyboard, physical MIDI/Stream Deck and physical network acceptance were not performed. Desktop Excel linking remains Windows-only.


**SHA-256 des DMG / DMG checksums**

```text
226f352aa94e2311b1b6404f411a24c6f0a6aefc5e2edeb37fe394ec7f37d82f  StageFlow-2027.1.8-macos-arm64.dmg
cca23c26b6467b716af739b7312ace29e8909480fe9f4922b343ef6125902955  StageFlow-2027.1.8-macos-x64.dmg
```

Source : https://github.com/Mamat79/StageFlow/releases/tag/v2027.1.8

## v2027.1.7 · 2026-10-11 · unspecified · original

# StageFlow 2027.1.7

## Français

- Sur Windows, le classeur lié permet de modifier directement les sources, microphones et commentaires communs dans Commun, ainsi que les sources et microphones de chaque groupe, en conservant sa présentation. Les modifications sont synchronisées dans les deux sens avec StageFlow. Les numéros de paires et les titres restent protégés.
- L'impression avec une page de patch par groupe place le patch complet au recto, puis Monitoring et Notes au verso. Les longues notes continuent sur des pages supplémentaires ; chaque groupe conserve un nombre pair de pages. Les en-têtes doublés ou superposés sont supprimés. Vérifiez la lisibilité et choisissez un papier plus grand si nécessaire.
- Les formules personnelles et les modifications concurrentes sont préservées. Des valeurs différentes saisies simultanément dans Commun et Edition Patch suspendent la liaison et demandent une résolution.
- Les vues des anciens classeurs liés sont actualisées lors de leur reprise. Les données supplémentaires sur les feuilles d'édition sont conservées.
- La synchronisation Office reste réservée à Excel de bureau sur Windows. Sur macOS, les onglets Monitoring/Notes et les exports XLSX sont disponibles ; aucune liaison native Excel n'est annoncée.

## English

- On Windows, edit common sources, microphones and comments, plus each group's sources and microphones, directly in the linked Commun sheet without changing its appearance. Changes synchronize both ways with StageFlow. Pair numbers and headings remain protected.
- With one patch page per group, printing keeps the complete patch on the front and starts Monitoring and Notes on the back. Long notes continue on additional pages; every group retains an even page count. Duplicate or overlapping printer headers are removed. Check readability and choose larger paper when needed.
- Personal formulas and concurrent edits are preserved. Different new values entered in Commun and Edition Patch for the same field pause the link for resolution.
- Existing linked workbook views refresh when the link resumes. Additional data on editing sheets is retained.
- Native Office synchronization remains limited to Windows desktop Excel. macOS provides Monitoring/Notes tabs and XLSX export; no native Excel link is claimed.


## Livraison / Delivery

Windows 2027.1.7 ; macOS reste/remains 2027.1.5. 31 nouveaux contrôles Office sur DLL livrées /31 new Office checks on delivered DLLs; actual standard Setup contents and four PDF pages verified.

[Contrôles et limites / checks and limits](https://github.com/Mamat79/StageFlow/releases/download/v2027.1.7/QUALIFICATION-WINDOWS-2027.1.7.md).


[Windows Setup](https://github.com/Mamat79/StageFlow/releases/download/v2027.1.7/StageFlow-Setup.exe) · [Mac 2027.1.5](https://github.com/Mamat79/StageFlow/releases/tag/v2027.1.5)

Source : https://github.com/Mamat79/StageFlow/releases/tag/v2027.1.7

## v2027.1.6 · 2026-10-11 · unspecified · original

# StageFlow 2027.1.6

## Français

- Corrige la suspension de la liaison Excel après une modification du patch dans les projets comportant plusieurs groupes. La pagination recto verso concerne uniquement les fiches de groupes ; la feuille récapitulative Commun n'est plus soumise à ce contrôle.
- Une erreur pendant la reconstruction d'une vue Excel restaure son contenu précédent et rétablit sa protection. Une vue volontairement déverrouillée reste préservée et bloque la synchronisation avant l'écriture des tables.
- Les erreurs de synchronisation sont consignées dans le journal de diagnostic pour conserver la première cause.
- La liaison Excel de bureau reste propre à Windows. Sur macOS, cette version conserve les onglets Monitoring/Notes et les exports XLSX, sans annoncer de liaison Office native.

## English

- Fixes Excel synchronization stopping after patch edits in projects with several groups. Duplex pagination applies only to group print sheets; the Commun overview is excluded from this check.
- An interrupted worksheet refresh restores its previous content and protection. Deliberately unlocked print sheets are preserved and stop synchronization before editing the data tables.
- Synchronization errors are written to the diagnostic log so that the original cause remains available.
- Desktop Excel synchronization remains Windows-only. macOS retains Monitoring/Notes tabs and XLSX exports; no native Office link is claimed.


## Livraison / Delivery

Windows 2027.1.6 ; macOS remains 2027.1.5 in its existing release. Native Excel integration is Windows-only.

21 nouveaux contrôles Office sur DLL livrées /21 new real Office checks on delivered DLLs. Standard Setup unpacked byte-for-byte; installation/upgrade/shortcuts/rollback and native StageFlow UI/keyboard/DPI not exercised.

[Contrôles et limites / checks and limits](https://github.com/Mamat79/StageFlow/releases/download/v2027.1.6/QUALIFICATION-WINDOWS-2027.1.6.md).


[Windows Setup](https://github.com/Mamat79/StageFlow/releases/download/v2027.1.6/StageFlow-Setup.exe) · [Mac2027.1.5](https://github.com/Mamat79/StageFlow/releases/tag/v2027.1.5)

Source : https://github.com/Mamat79/StageFlow/releases/tag/v2027.1.6

## v2027.1.5 · 2026-10-11 · unspecified · original

StageFlow **2027.1.5 for Windows** adds optional Monitoring and Notes tabs for each group, wedge/IEM circuits, printable group sheets and a voluntary two-way link with installed Windows desktop Excel. / **StageFlow 2027.1.5 pour Windows** ajoute Monitoring et Notes par groupe, circuits wedges/IEM, fiches imprimables et liaison volontaire avec Excel de bureau Windows.

The exact private source is `96b1f8e2eaa8b5876d25218410ca84769ee14491`. The installer is the same package verified for an upgrade from 2027.1.3, preserving existing settings. SHA-256: `4beb5ec6368af6ae5e8594903cf59ce74c569570d9f6216fbc09df287aa0cedb`.

**Checks:** 595 .NET tests, 41 JavaScript tests, 16 Microsoft Excel 365 scenarios; standard installer and exact installed payload, PDF pagination and internal application rendering verified. **Qualification limits:** native Windows window capture and keyboard behavior remain inconclusive; DPI matrix, real AutoCAD host, hardware and rollback were not exercised. See the attached bilingual qualification document. The Windows installer and application are unsigned.

**Contrôles :** tests automatisés, recette Excel 365, installeur standard, fichiers installés, pagination PDF et rendu interne vérifiés. **Limites :** capture native et clavier non qualifiés ; DPI, AutoCAD réel, matériel et retour arrière non exercés. Les captures blanches/noires ne permettent pas d'établir la cause. Lire la qualification bilingue jointe.

**macOS 2027.1.5:** Apple Silicon and Intel DMGs are attached, minimum macOS 14.0, bundled runtime .NET 10.0.12. 413 tests passed. ARM64 was launched nonvisually from a mounted DMG; Intel was cross-built and structurally checked without physical Intel execution. Native desktop/keyboard acceptance remains incomplete. Ad-hoc signing only, no Apple Developer ID or notarization. See QUALIFICATION-MACOS-2027.1.5.md. / Les DMG Mac 2027.1.5 sont joints avec ces mêmes limites, distinctes des contrôles Windows. Aucune liaison native Excel Mac n'est annoncée.

StageFlow and the optional AutoCAD connector are free. Keep a backup of projects before updating. Do not uninstall first: the Windows installer updates the application while retaining the personal profile. Guides, new-feature instructions, plugin, optional connector archive and checksums are attached.

Source : https://github.com/Mamat79/StageFlow/releases/tag/v2027.1.5

## v2027.1.3 · 2026-10-02 · unspecified · original

# StageFlow 2027.1.3: audit supplement / complement d'audit

## FR

Sauvegardes Windows protegees par document et version d'edition ; les edits arrives pendant l'ecriture restent non enregistres et sont resynchronises en LIVE. Les alertes, preferences et disponibilites des modules ne creent plus de fausse revision mobile du patch.

En cas de conflit, Recharger propose **Conserver une copie puis recharger**, **Recharger sans copie** ou **Annuler**. La copie utilise un nouvel emplacement libre, conserve le patch local et les ressources/domaines de la suite, sans modifier le projet partage ni adopter la copie. Si la copie est annulee ou echoue, aucun rechargement n'a lieu. Le rechargement explicite arrete les transports : reconnectez volontairement. Un projet source invalide ou une destination occupee peut empecher la copie ; les edits locaux restent presents.

Aide > Diagnostic propose un apercu puis un export JSON volontaire sur Windows et Mac. Aucune transmission automatique, aucun jeton, code de raccord/licence, cle privee, chemin de show, contenu du patch ou journal brut. Audio et projection externes sont declares non observes, pas supposes actifs. A propos Mac affiche la version source 2027.1.3, date de build, OS/architecture, silemio.com et les acces aux notices. Guide ouvre la notice StageFlow ; Guide de la suite reste distinct.

StageFlow reste gratuit, hors ligne et optionnel. Aucun nouveau connecteur materiel, participant StageFlow ou contrat de licence. Les PDF approuves restent inchanges. Ce complement est une source de livraison candidate, pas une preuve de publication, installation ou recette Mac physique.

## EN

Windows saves are protected by document identity and edit generation; edits arriving during I/O stay dirty and reschedule in LIVE. Alerts, preferences and module availability no longer create false mobile patch revisions.

On conflict, Reload offers **Save copy then reload**, **Reload without copy** or **Cancel**. The copy uses a new unused location, preserves the local patch and suite resources/domains, and neither changes the shared project nor adopts the copy. Cancelling or failing the copy never reloads. Explicit reload stops transports; reconnect voluntarily. An invalid source project or occupied destination may prevent copying; local edits remain available.

Help > Diagnostics previews a voluntary JSON export on Windows and Mac. No automatic transmission, tokens, pairing/license codes, private keys, show paths, patch content or raw logs. External audio and projection are honestly reported as unobserved. Mac About shows source version 2027.1.3, build date, OS/architecture, silemio.com and manual access. Guide opens the StageFlow product manual; the suite guide remains separate.

StageFlow stays free, offline and optional. No new hardware connector, StageFlow participant or license contract. Approved PDFs are unchanged. This candidate supplement does not prove publication, installation or physical Mac qualification.


## Candidate qualification / Qualification du candidat

Windows save regression QA: **4 PASS** using the actual product save path and real domain locks: first Save As; edits during delayed I/O with dirty state and automatic follow-up save; document replacement during pending I/O; dirty patch plus metadata without a false conflict, with sanitized diagnostics. No visible or native window was created. Build: 0 warnings, 0 errors. Product source, baseline QA, frozen PDFs and shared index remained unchanged.

macOS CI: **399 PASS, 0 failed, 0 skipped**, no filter (Mac 39, Desktop Core 142, Core 125, Remote 93). Native arm64 startup and non-visual proof passed from the actual mounted DMG. arm64 and x64 DMGs and basename-only SHA-256 sidecars are attached. Intel native execution, visual/physical qualification, Developer ID signing and notarization are not claimed. Windows installer remains unsigned. Native/cross-app acceptance remains a separate publication gate. This release stays a draft, not Latest.

Recette des sauvegardes Windows : **4 PASS**, chemin produit reel et verrous de domaine reels : premier Enregistrer sous ; edition pendant une ecriture retardee, maintien des modifications non enregistrees et sauvegarde suivante automatique ; remplacement de document pendant une ecriture ; metadonnees sur patch modifie sans faux conflit, diagnostic assaini. Aucune fenetre visible ou native creee. Compilation : 0 avertissement, 0 erreur. Sources produit, QA baseline, PDF figes et index partage preserves.

CI macOS : **399 PASS, 0 echec, 0 ignore**, sans filtre (Mac 39, Desktop Core 142, Core 125, Remote 93). Demarrage natif arm64 et preuve non visuelle reussis depuis le vrai DMG monte. DMG arm64/x64 et SHA-256 avec noms de fichiers seuls joints. Aucune revendication de recette native Intel, visuelle/physique, signature Developer ID ou notarisation. Installateur Windows non signe. Recette native/interapplication distincte avant publication. Livraison maintenue en brouillon, sans changement de Latest.

Source : https://github.com/Mamat79/StageFlow/releases/tag/v2027.1.3

## v2027.1.2 · 2026-09-28 · unspecified · original

# StageFlow v2027.1.2 - Windows and macOS

## Français

- Sur téléphone et tablette, les onglets StageMark et StageMon de la télécommande StageFlow affichent les véritables télécommandes des applications sans quitter la page de la suite lorsqu'elles sont sur le même poste.
- L'accès direct propre à chaque logiciel et ses autorisations restent inchangés.
- Pour un logiciel hébergé sur un autre poste du réseau, l'ouverture en page entière reste nécessaire afin de préserver une authentification fiable.

## English

- On phones and tablets, the StageMark and StageMon tabs in the StageFlow remote show the applications' real remote controls without leaving the suite page when hosted on the same computer.
- Each application's direct remote access and permissions remain unchanged.
- For an application hosted on another network computer, full-page navigation remains necessary for reliable authentication.

## Français - Évolutions UX du lot UX20261001

- Les menus utilisent une casse naturelle. Leur ascenseur apparaît lorsque le contenu dépasse la place disponible. Les préférences regroupent les applications visibles, l'apparence, la langue, la connexion StageFlow, les alertes et l'accès aux contrôles de télécommande.
- Appliquer enregistre les préférences sans redémarrage. Annuler abandonne les modifications de la fenêtre ; Restaurer prépare les valeurs par défaut, à confirmer avec Appliquer.
- Projets récents affiche le nom, le type et l'emplacement des projets. Un projet manquant peut être retrouvé. Retirer une entrée ou effacer la liste ne supprime aucun fichier de projet.
- Enregistrer sous crée un nouvel emplacement et copie les domaines et ressources de la suite avec les modifications du patch en cours. Un emplacement déjà occupé est refusé. Les verrous et sessions LIVE ne sont pas copiés.
- Dupliquer un groupe crée de nouveaux identifiants et des valeurs propres indépendantes, en conservant l'héritage de Commun. Les plans, placements et cues restent associés aux identifiants originaux ; ils ne sont pas dupliqués ou redirigés implicitement.
- L'émission des alertes dépend de leur origine ; leur réception et leur acquittement sont propres à chaque destinataire. Une édition directe n'alerte pas son propre desktop. Une édition mobile peut alerter le desktop contrôlé lorsque les réglages d'émission et de réception le permettent.
- Couper les alertes ne coupe pas la synchronisation des documents. Leur réactivation et l'arrivée dans une session ne rejouent pas les alertes ignorées ou historiques. Le protocole reste en version 1.0 avec des ajouts optionnels.

Limites : la validation locale documentée utilise des tests automatisés, des connexions HTTP/WebSocket sur la boucle locale et des rendus WPF/Avalonia hors écran. Elle ne constitue pas une recette sur Mac ou iPad physique, sur un réseau à deux ordinateurs, avec du matériel audio/MIDI ou avec les autres applications de la suite installées. Aucune recette native Intel, signature Developer ID ou notarisation Apple n'est revendiquée. Les guides PDF existants sont conservés sans régénération. La version reste 2027.1.2.

## English - UX changes in lot UX20261001

- Menus use natural case. A scrollbar appears when their contents exceed the available space. Settings group visible applications, appearance, language, StageFlow connection, alerts and access to remote controls.
- Apply saves settings without restarting. Cancel discards changes made in the window; Reset prepares defaults that still require Apply.
- Recent projects shows project names, types and locations. Missing projects can be located again. Removing an entry or clearing the list deletes no project files.
- Save as creates a new location and copies suite domains and assets together with the current patch edits. Occupied destinations are rejected. LIVE locks and sessions are not copied.
- Duplicate group creates fresh identifiers and independent owned values while preserving inheritance from Common. Plans, placements and cues retain their original identifiers; they are not implicitly duplicated or redirected.
- Alert emission belongs to each origin; reception and acknowledgement belong to each recipient. A direct edit does not alert its own desktop. A mobile edit can alert the controlled desktop when emission and reception settings allow it.
- Muting alerts does not stop document synchronization. Re-enabling alerts or joining a session does not replay ignored or historical alerts. The protocol stays at version 1.0 with optional additions.

Limits: the documented local validation uses automated tests, loopback HTTP/WebSocket connections and offscreen WPF/Avalonia rendering. It does not certify physical Mac or iPad operation, a two-computer network, audio/MIDI hardware or other installed suite applications. No native Intel acceptance, Apple Developer ID signing or notarization is claimed. Existing PDF guides are retained without regeneration. The version remains 2027.1.2.

## Livraison du 1 octobre 2026 / Delivery on 1 October 2026

FR : le lot UX20261001 conserve la version 2027.1.2. L'installateur Windows est le fichier deja livre et installe, sans reconstruction. Les paquets macOS arm64 et x64 proviennent du build Codemagic 6abe329bc18f6079b793a75c, source 0dc59d52312476fdcc8165797e7abd635e7816d9, sans tag de build. Le lancement natif arm64 du DMG a passe les controles de demarrage et d'ouverture du projet QA, sans ecran accessible. Le seul fichier de profil QA cree est le raccourci des projets recents ; les profils utilisateur et suite surveilles sont restes inchanges sous confinement sandbox. Trois fichiers d'entree et quatre guides PDF ont ete verifies. Les sommes publiques des DMG utilisent leur nom de fichier seul. Les guides PDF approuves et le plugin Stream Deck sont conserves. Aucune recette visuelle ou physique, execution native Intel, signature Apple Developer ID ou notarisation n'est revendiquee.

EN: lot UX20261001 keeps version 2027.1.2. The Windows installer is the same file already delivered and installed, without rebuilding. The macOS arm64 and x64 packages come from Codemagic build 6abe329bc18f6079b793a75c, source 0dc59d52312476fdcc8165797e7abd635e7816d9, without a build tag. The native arm64 DMG passed startup and QA-project opening checks without an accessible display. The only QA profile file created is the recent-project shortcut; monitored real user and suite profiles remained unchanged under sandbox confinement. Three input files and four PDF guides were verified. Public DMG checksums use basenames only. Approved PDF guides and the Stream Deck plugin are retained. No visual or physical acceptance, native Intel execution, Apple Developer ID signing or notarization is claimed.

Source : https://github.com/Mamat79/StageFlow/releases/tag/v2027.1.2

## v2027.1.1 · 2026-09-24 · unspecified · original

# StageFlow v2027.1.1 - Windows and macOS

## Français

- La télécommande adopte immédiatement la révision confirmée par StageFlow après chaque modification du patch.
- Plusieurs changements successifs depuis un téléphone ou une tablette ne déclenchent plus de faux conflit.
- En cas de véritable modification concurrente, le texte saisi est conservé et la télécommande propose une actualisation explicite du patch.

## English

- The remote controller now adopts the revision confirmed by StageFlow after each patch edit.
- Consecutive edits from a phone or tablet no longer raise a false conflict.
- On a genuine concurrent edit, entered text is preserved and the remote offers an explicit patch refresh.

Source : https://github.com/Mamat79/StageFlow/releases/tag/v2027.1.1

## v2027.1.0 · 2026-09-19 · unspecified · original

# StageFlow v2027.1.0 — Windows et macOS

StageFlow reste gratuit, facultatif et autonome. Cette version consolide le
travail LIVE sur plusieurs postes, corrige deux causes réelles de fermeture ou
de blocage sous Windows et livre le même numéro sur Windows et macOS.

## Ce qui change

- La sélection du groupe actif peut être partagée avec StageMark et StageMon
  dans une Session StageFlow LIVE authentifiée. Elle reste transitoire : elle
  ne modifie pas le projet et disparaît à la déconnexion.
- La fermeture Windows ne relance plus une seconde fermeture interdite pendant
  le nettoyage LIVE.
- Une lecture momentanément impossible de la présence des autres logiciels ne
  bloque plus l'interface et ne simule pas leur départ.
- Les erreurs inattendues peuvent être relues depuis **Aide > Ouvrir les
  diagnostics**. Les journaux sont locaux, limités en taille et expurgés des
  secrets de connexion.
- Le bandeau conserve les commandes Connexion, alertes, thème, langue, Guide et
  Aide alignées à droite.
- La fenêtre du nombre de paires reste lisible aux petites tailles et les
  résumés utilisent correctement le singulier et le pluriel.
- L'import et l'export Excel expliquent clairement la différence entre le
  classeur StageFlow réimportable et le classeur imprimable.
- Le plugin Stream Deck, les commandes OSC et MIDI, le connecteur AutoCAD
  Windows et les guides français/anglais restent inclus.

## Compatibilité et limites

Le format `.stageflow` reste inchangé et extensible. Chaque logiciel conserve
ses propres données et préserve les domaines qu'il ne possède pas. Rejoindre
une session LIVE ne lance jamais l'audio, la projection ou une action Dante.

Le paquet macOS est construit et testé nativement sur Apple Silicon par le
pipeline Codemagic ; le paquet Intel est cross-compilé et son architecture est
contrôlée, sans prétendre à un test natif sur un Mac Intel. Le connecteur
AutoCAD reste réservé à AutoCAD 2026 sous Windows. Aucun test de matériel MIDI,
Stream Deck, audio ou projection physique n'est revendiqué.

---

# StageFlow v2027.1.0 — Windows and macOS

StageFlow remains free, optional and standalone. This release strengthens
multi-workstation LIVE operation, fixes two observed Windows close/freeze
causes, and ships the same version number on Windows and macOS.

## Changes

- The selected group can be shared with StageMark and StageMon inside an
  authenticated StageFlow LIVE session. Selection is transient: it does not
  modify the project and disappears when disconnected.
- Windows shutdown no longer requests a forbidden second close while LIVE
  cleanup is already in progress.
- A transient failure while reading other applications' presence no longer
  blocks the interface or reports a false departure.
- Unexpected failures can be reviewed from **Help > Open diagnostics**. Logs
  stay local, are size-bounded, and redact connection secrets.
- Connection, alerts, theme, language, Guide and Help remain aligned at the
  right edge of the header.
- The pair-count dialog remains readable at small sizes and summaries use the
  correct singular or plural form.
- Excel import and export now distinguish the re-importable StageFlow workbook
  from the print-ready workbook more clearly.
- The Stream Deck plugin, OSC and MIDI commands, Windows AutoCAD connector,
  and French/English guides remain included.

## Compatibility and limits

The `.stageflow` format remains unchanged and extensible. Each application
keeps ownership of its own data and preserves domains it does not own. Joining
a LIVE session never starts audio, projection, or Dante operations.

The macOS package is built and tested natively on Apple Silicon by Codemagic;
the Intel package is cross-compiled and architecture-checked, without claiming
native Intel-Mac testing. The AutoCAD connector remains limited to AutoCAD 2026
on Windows. No physical MIDI, Stream Deck, audio, or projection hardware
acceptance is claimed.

Source : https://github.com/Mamat79/StageFlow/releases/tag/v2027.1.0

## v2027.0.5 · 2026-09-07 · unspecified · original

# StageFlow v2027.0.5 - Windows

StageFlow reste gratuit, facultatif et autonome. Cette corrective améliore la
lisibilité de l'interface principale et du connecteur AutoCAD.

## Ce qui change

- Le bandeau Connexion, alertes, thème, langue, Guide et Aide est explicitement
  ancré à droite, quelle que soit la longueur du nom du show.
- La palette AutoCAD affiche réellement la liste des paires au lieu de la
  réduire à une ligne, même lorsqu'elle est étroite.
- La liste AutoCAD indique le numéro, le label ou la source, le micro, le groupe
  et l'état de chaque paire. La recherche et les filtres restent accessibles.
- Une paire peut être sélectionnée puis placée ; un double-clic déclenche la
  même commande de placement. Le point de pose reste toujours explicite.
- Les commandes de liaison, origine, calque, ensemble, exclusion et export
  restent visibles dans une palette courte.

## Compatibilité

Le format `.stageflow` et les domaines des autres logiciels ne changent pas.
Le connecteur reste facultatif et destiné à AutoCAD 2026 sous Windows. Cette
livraison Windows ne modifie pas le paquet macOS 2027.0.4.

---

# StageFlow v2027.0.5 - Windows

StageFlow remains free, optional and standalone. This corrective release makes
the main interface and the AutoCAD connector easier to read.

## Changes

- Connection, alerts, theme, language, Guide and Help are explicitly anchored
  to the right, regardless of the show name length.
- The AutoCAD palette now displays the actual pair list instead of collapsing
  it to a single line, including in a narrow docked palette.
- The list shows pair number, label or source, microphone, group and state.
  Search and filters remain available.
- Select a pair and use Place, or double-click it, to start the same placement
  command. The insertion point always remains an explicit user action.
- Link, origin, layer, named set, exclusion and export commands remain visible
  in a short palette.

## Compatibility

The `.stageflow` format and other applications' domains are unchanged. The
optional connector remains intended for AutoCAD 2026 on Windows. This Windows
release does not modify the macOS 2027.0.4 package.

Source : https://github.com/Mamat79/StageFlow/releases/tag/v2027.0.5

## v2027.0.4 · 2026-09-07 · unspecified · original

# StageFlow v2027.0.4 - Windows

StageFlow reste gratuit, facultatif et pleinement autonome. Cette corrective
Windows consolide la présentation de la suite et les échanges avec AutoCAD.

## Ce qui change

- Le bandeau conserve l'identité StageFlow à gauche et aligne Connexion,
  alertes, thème, langue, Guide et Aide à droite, y compris quand la fenêtre
  change de largeur.
- Les dialogues et contrôles utilisent des couleurs et polices lisibles dans
  les thèmes Clair et Sombre.
- Les alertes de labels et les projets commencés dans StageDesk ou StageMon
  conservent leur état et les domaines propres à chaque logiciel.
- L'impression Excel propose les formats disponibles et une pagination adaptée
  aux patchs denses, tout en conservant les métadonnées visibles au réimport.
- Le connecteur AutoCAD protège désormais son remplacement lorsqu'AutoCAD est
  ouvert. Le flux LIVE transmet l'alerte, puis l'actualisation explicite charge
  le nouveau label sans placement automatique.
- Le plugin Stream Deck, les notices françaises et anglaises et le guide commun
  sont inclus dans l'installateur.

## Compatibilité et sécurité

Le format `.stageflow` reste évolutif : chaque logiciel écrit uniquement son
domaine et préserve les données qu'il ne possède pas. Une connexion LIVE ne
démarre jamais l'audio, la projection ou une action Dante. Le connecteur AutoCAD
reste facultatif et réservé à AutoCAD 2026 sous Windows.

Fermez StageFlow et AutoCAD après avoir enregistré avant de lancer
l'installation. Cette livraison ne modifie pas les paquets macOS 2027.0.3.

---

# StageFlow v2027.0.4 - Windows

StageFlow remains free, optional and fully standalone. This Windows corrective
consolidates the suite presentation and AutoCAD interoperability.

## Changes

- The header keeps the StageFlow identity on the left and aligns Connection,
  alerts, theme, language, Guide and Help on the right at supported widths.
- Dialogs and controls remain readable in Light and Dark themes.
- Label alerts and projects originating in StageDesk or StageMon preserve each
  application's state and owned domains.
- Excel printing supports available paper sizes and practical pagination for
  dense patches while retaining visible metadata on reimport.
- The AutoCAD connector now protects replacement while AutoCAD is running.
  LIVE sends the label alert, then explicit refresh loads the new label without
  placing anything automatically.
- The Stream Deck plugin, French and English manuals and shared suite guide are
  included with the installer.

## Compatibility and safety

The `.stageflow` format remains extensible: each application writes only its
owned domain and preserves unknown data. A LIVE connection never starts audio,
projection or a Dante action. The optional AutoCAD connector remains limited to
AutoCAD 2026 on Windows.

Save and close StageFlow and AutoCAD before running the installer. This release
does not modify the macOS 2027.0.3 packages.

Source : https://github.com/Mamat79/StageFlow/releases/tag/v2027.0.4

## v2027.0.3 · 2026-09-07 · unspecified · original

Nouvelle livraison macOS fabriquée sur Mac mini M2 par Codemagic.

- Apple Silicon et Intel (deux DMG distincts)
- lot de guides SiLeMI/O 2027.3 vérifié par empreintes
- empreintes SHA-256 publiées avec chaque DMG
- pipeline et version Windows inchangés
- paquet non signé Developer ID et non notarisé à ce stade
- validation native Apple Silicon ; architecture Intel vérifiée par cross-compilation

Les quatre assets ont été ajoutés par le build Codemagic tagué, puis les deux DMG ont été retéléchargés et vérifiés contre leurs empreintes SHA-256 avant publication. Cette release macOS est publiée en non-Latest afin de conserver la release Windows comme voie de mise à jour actuelle.

Source : https://github.com/Mamat79/StageFlow/releases/tag/v2027.0.3

## v2027.0.2 · 2026-09-06 · unspecified · original

# StageFlow v2027.0.2 - Windows

StageFlow reste gratuit, facultatif et utilisable seul. Cette corrective Windows
améliore les longues sessions de télécommande et la lisibilité de la suite.

## Alertes, projets et impression - fabrication du 7 septembre 2026

- Les commandes Connexion, alertes, thème, langue, Guide et Aide sont alignées
  à droite du bandeau ; l'identité StageFlow reste à gauche.
- Chaque nouveau LIVE active les alertes de labels. La pause volontaire et
  les acquittements restent indépendants de la synchronisation du patch.
- Le LIVE local dispose aussi d'un canal d'alertes pour les autres logiciels.
  Les commandes ciblées contrôlent la session et la disponibilité avant et
  après l'envoi ; une ancienne commande n'est pas rejouée à la reconnexion.
- Les projets commencés dans StageDesk ou StageMon conservent leurs labels,
  entrées physiques, identifiants, groupes indépendants et domaines propres.
  Enregistrer sous copie les données persistantes et refuse les conflits.
- Impression propose A4, A3 et les autres formats disponibles, sur une ou
  plusieurs pages. Les titres sont répétés ; un patch dense reste plus lisible
  en multipage. L'aperçu et l'export PDF se font dans Excel.
- Les noms et horaires saisis dans Commun se retrouvent dans les pages
  imprimées et au réimport, sans modifier la feuille technique cachée.
- Guide ouvre la nouvelle notice StageFlow FR/EN ; le guide commun 2027.3
  reste accessible dans Aide. Les paquets Mac existants ne changent pas.

## Centre de connexion et télécommandes

- **Connexion StageFlow** garde son nom dans le bandeau, avec l’état et les
  compteurs visibles séparément. Le centre propose **StageFlow LIVE** et
  **Télécommande StageFlow**, avec le QR directement dans la page.
- **Retour au projet** ferme le centre sans arrêter la session. Les commandes
  restent accessibles dans une petite fenêtre et dans les deux langues/thèmes.
- Sur téléphone ou tablette, une carte StageMark ou StageMon indisponible
  explique pourquoi et quoi vérifier. Lire cette explication ne demande aucun
  accès et n’active aucun service.
- L’ouverture du contrôleur conserve les droits de l’application choisie.
  Un changement de poste cible ou de session retire l’ancien contrôleur. Une
  perte de connexion à StageFlow le retire également et affiche la cause.
- La liaison utilise la télécommande native de StageMark ou StageMon : elle
  ne démarre ni l’audio ni la projection. Les accès autonomes restent possibles.
- Le guide commun français/anglais explique ces parcours et distingue les
  versions Windows actuelles des paquets Mac conservés.

Si vous aviez déjà installé 2027.0.2, téléchargez de nouveau l’installateur de
cette release et réinstallez-le après avoir enregistré et fermé StageFlow.
Le numéro étant identique, la mise à jour numérique ne propose pas forcément
cette nouvelle fabrication. Les fichiers SHA-256 permettent de l’identifier.

## Correctif de stabilité du 6 septembre 2026

Cette nouvelle fabrication conserve le numéro **2027.0.2**. Elle empêche une
fermeture de StageFlow lors de l’affichage ou de l’actualisation des participants
dans **Connexion StageFlow**, notamment quand StageMark puis StageMon rejoignent
la session. L’ancienne fenêtre LIVE réseau bénéficie de la même correction.

Le bouton d’ouverture s’appelle désormais **Ouvrir un projet StageFlow…**.
Les notions de projet local et de session LIVE restent distinctes dans le
contexte du projet et l’aide.

L’installateur demande d’enregistrer puis de fermer StageFlow avant de remplacer
les fichiers. Il ne ferme pas automatiquement une application ouverte.
Le format de projet, le réseau et les autorisations des télécommandes ne changent
pas. Les paquets macOS v2027.0.1 sont inchangés.

## Ce qui change

- La télécommande continue après 4 096 commandes, sans redémarrer StageFlow ni
  recréer le QR. Les anciennes requêtes ne sont jamais rejouées automatiquement.
- Le bandeau s’adapte à la largeur de la fenêtre. Il affiche l’état de connexion,
  les alertes, le thème courant Clair/Sombre, FR/EN, la notice StageFlow et
  l’Aide propre à StageFlow. Les commandes communes suivent les repères de la suite.
- Connexion StageFlow regroupe le nom complet du projet, le fonctionnement local,
  l’hôte, les postes connectés, leurs commandes annoncées et l’accès QR. Les
  détails techniques restent consultables sans encombrer le parcours principal.
- Les alertes distinguent l’émission de toute la session et l’acquittement local.
  Pendant une préparation en lot, la suspension reste visible, avec le nombre
  de modifications locales. La reprise est volontaire et ne rejoue pas la pause.
- Quand le LIVE est arrêté, en attente d’enregistrement ou interrompu, le centre
  l’indique aussi dans la zone des alertes. L’aide reprend le nom exact du bouton
  Connexion StageFlow.
- Le Guide commun FR/EN édition 2027.2 corrige les versions par plateforme,
  notamment Dante Config Editor Windows. Son tableau est une référence datée ;
  chaque release reste la source de la version la plus récente.

## Utilisation

Ouvrez le projet puis **Connexion StageFlow** pour choisir le partage réseau ou
la télécommande. Le projet local, le LIVE réseau et le QR sont des états distincts.
Activer les alertes ne démarre plus implicitement le LIVE : activez-le d’abord
volontairement. **Alertes** suspend l’émission ; **Reprendre l’émission** la remet
en route. **Tout acquitter sur ce poste** ne coupe pas les alertes futures et
n’affecte pas les autres destinataires.

Aucune connexion ni reprise d’alertes ne démarre l’audio ou ne lève un blackout.
Le format de projet, les autorisations, les révisions et les sécurités métier
restent inchangés. Une ancienne page mobile peut être rechargée pour obtenir
le client à jour, sans redémarrer le serveur.

## Plateformes et limites

Cette corrective est Windows uniquement. Les paquets macOS Intel et Apple
Silicon v2027.0.1 restent disponibles dans leur release d’origine, avec leur
vrai numéro. Les essais logiciels ne constituent pas une recette matérielle
sur téléphone, réseau de show, projecteur ou interface audio.

---

# StageFlow v2027.0.2 - Windows

StageFlow remains free, optional and fully standalone.

## Connection centre and remote controls

- **StageFlow connection** keeps its name in the header, with separate status
  and counts. The centre offers **StageFlow LIVE** and **StageFlow remote
  control**, including the QR directly on the page.
- **Back to project** closes the centre without stopping the session. Controls
  remain accessible in narrow windows, both languages and both themes.
- Unavailable StageMark and StageMon mobile cards explain the reason and the
  next useful action. Reading this explanation requests no access and starts
  no service.
- Opening a controller preserves the selected application's permissions.
  Changing the target workstation or session removes the previous controller.
  Losing the StageFlow connection also removes it and explains the situation.
- Handoff uses the real StageMark or StageMon remote. It starts neither audio
  nor projection; standalone remote access remains available.
- The shared French/English guide explains these workflows and distinguishes
  current Windows versions from retained Mac packages.

If you already installed 2027.0.2, download this release's installer again and
reinstall after saving your work and closing StageFlow. Because the version
number is unchanged, the numeric updater may not offer this new build. The
SHA-256 files identify it precisely.

## Stability fix — 6 September 2026

This new build keeps version **2027.0.2**. It prevents StageFlow from closing
while displaying or refreshing participants in **StageFlow connection**,
including when StageMark and then StageMon join the session. The legacy network
LIVE window receives the same fix.

The opening button is now labelled **Open a StageFlow project…**. Local projects
and LIVE sessions remain distinct in project context and Help.

The installer asks you to save your work and close StageFlow before replacing
files. It does not automatically close a running application. Project format,
networking and remote-control permissions are unchanged. Existing macOS
v2027.0.1 packages are unchanged.

## Other improvements in 2027.0.2

- Remote sessions continue beyond 4,096 commands without restarting the
  application or its QR gateway. Old requests are not automatically replayed.
- The responsive suite header provides connection state, alerts, the current
  Light/Dark theme, FR/EN, the StageFlow user guide and StageFlow-specific Help.
  Header controls are right-aligned while the StageFlow identity remains on the left.
- StageFlow connection separates the local project, network host and connected
  applications from mobile QR control, with advertised controls and expandable
  technical details.
- Session-wide alert emission is clearly separate from local acknowledgement.
  Paused emission remains visible, with a local change count. Resume is explicit
  and does not replay edits from the pause. Enable LIVE explicitly before alerts.
- The alert area also reports when LIVE is off, waiting for a saved project or
  interrupted. Help uses the exact StageFlow connection button name.
- Shared guides edition 2027.2 correct the dated per-platform release matrix,
  including Dante Config Editor for Windows.

Connection and alert resumption never start audio or lift blackout. Project
format, permissions, revisions and application safety controls are preserved.
Reload an old mobile page to obtain the updated client; no QR restart is needed.

This corrective is Windows-only. Existing macOS Intel and Apple Silicon
v2027.0.1 packages keep their original version and release. Software tests are
not physical phone, show-network, projector or audio-interface acceptance.

Source : https://github.com/Mamat79/StageFlow/releases/tag/v2027.0.2

## v2027.0.1 · 2026-09-05 · unspecified · original

# StageFlow v2027.0.1 — Windows et macOS

StageFlow reste gratuit, facultatif et utilisable seul. Cette corrective
consolide la coordination de la suite sans changer le nom public
`StageFlow v2027`.

## Correctifs

- Une application reliée à une Session StageFlow LIVE par le réseau est
  reconnue sans inventer de chemin de projet local.
- Les identités de projet et de session restent obligatoires et sont vérifiées
  avant d'afficher un logiciel comme connecté ou d'accepter une commande.
- Une présence locale conserve un vrai chemin absolu ; une présence réseau
  ambiguë ou incohérente est refusée au lieu d'afficher un faux succès.
- Les dates RFC 3339 avec `Z` ou avec un décalage numérique explicite sont
  acceptées par les contrats communs, afin de conserver la compatibilité entre
  les logiciels de la suite.
- Les guides communs FR/EN édition 2027.1 sont embarqués sans modification.

## Compatibilité pendant la mise à jour

Les applications restent autonomes. Pendant un mélange temporaire de versions,
une commande non comprise ou une présence trop ancienne apparaît comme
indisponible ou incompatible ; elle n'est jamais présentée comme connectée ou
réussie à tort.

## Plateformes

- Windows 11 x64 : installateur autonome et connecteur AutoCAD 2026 facultatif.
- macOS 14 ou plus récent : images disque séparées Apple Silicon et Intel.
- Les paquets Mac sont vérifiés nativement mais ne sont pas notarisés par Apple.
  Il ne faut pas désactiver globalement les protections de macOS.
- AutoCAD reste disponible uniquement sous Windows.

Les interfaces audio, la projection, MIDI, OSC, Stream Deck et AutoCAD doivent
être validés avec le matériel et l'installation réels avant exploitation.

---

# StageFlow v2027.0.1 — Windows and macOS

StageFlow remains free, optional and fully usable on its own. This maintenance
release consolidates suite coordination while keeping the public product name
`StageFlow v2027`.

## Fixes

- An application joined to a StageFlow LIVE session over the network is now
  recognized without inventing a local project path.
- Project and session identities remain mandatory and are checked before a
  client is shown as connected or a command is accepted.
- A local presence keeps a real absolute path; an ambiguous or inconsistent
  network presence is rejected instead of reporting false success.
- Common contracts accept RFC 3339 timestamps with either `Z` or an explicit
  numeric offset, preserving interoperability across the suite.
- The final 2027.1 French and English suite guides are bundled unchanged.

## Compatibility while updating

Every application remains autonomous. During a temporary mix of versions, an
unsupported command or older presence is shown as unavailable or incompatible;
it is never reported as connected or successful when it is not.

## Platforms

- Windows 11 x64: self-contained installer and optional AutoCAD 2026 connector.
- macOS 14 or later: separate Apple Silicon and Intel disk images.
- Mac packages are natively verified but are not Apple-notarized. Do not disable
  macOS protections globally.
- AutoCAD remains Windows-only.

Audio interfaces, projection, MIDI, OSC, Stream Deck and AutoCAD require
acceptance with the actual hardware and installation before production use.

SiLeMIO / By Mamat----[]---

Source : https://github.com/Mamat79/StageFlow/releases/tag/v2027.0.1

## v2027.0 · 2026-09-04 · unspecified · original

# StageFlow v2027 · macOS

StageFlow arrive sur Mac : préparez les patchs, les groupes, les classeurs
Excel imprimables et les plans, puis coordonnez les outils dont votre show a
besoin. StageFlow est gratuit ; chaque logiciel de la suite reste autonome.

## Télécharger

- [Mac Apple Silicon — puces M](https://github.com/Mamat79/StageFlow/releases/download/v2027.0/StageFlow-2027.0-macos-arm64.dmg)
- [Mac Intel](https://github.com/Mamat79/StageFlow/releases/download/v2027.0/StageFlow-2027.0-macos-x64.dmg)
- [Windows x64 — inchangé](https://github.com/Mamat79/StageFlow/releases/download/v2027.0/StageFlow-Setup.exe)
- [Prise en main Mac FR/EN](https://github.com/Mamat79/StageFlow/releases/download/v2027.0/StageFlow-macOS.html)

macOS 14 ou ultérieur est requis. Ouvrez le DMG adapté et glissez StageFlow.app
dans Applications, après avoir enregistré et quitté une éventuelle ancienne
version. Les projets et réglages ne sont pas remplacés par cette opération.

## Dans cette édition Mac

- Patch commun et groupes, 1 à 800 paires, jusqu'à 50 groupes, saisie type
  tableur, copier-coller et prolongement des listes.
- Import/export Excel et une page A4 paysage par groupe ; plan de scène natif.
- Projet StageFlow local, copie de transport et Session StageFlow LIVE
  volontaire entre postes Windows et Mac du même réseau local.
- Console des logiciels, mode compact, interface adaptée aux petites fenêtres,
  états LIVE et compteurs clairement visibles.
- Télécommande QR pour téléphones/tablettes, alertes de labels et commandes
  OSC, CoreMIDI et Stream Deck facultatives. Plugin Mac inclus.
- Interface FR/EN, thèmes clair/sombre et supplément de prise en main Mac.

Les commandes des autres logiciels dépendent de leur connexion et de leurs
capacités réelles. Ouvrir un logiciel ne signifie pas qu'il est synchronisé :
la connexion LIVE reste volontaire. Le connecteur AutoCAD reste Windows-only.

## Sécurité et vérifications

Les deux installateurs ont été construits, montés et démarrés sur leur
architecture Mac, avec vérification des tests logiciels et des captures.
La signature est **ad-hoc**, sans Developer ID ni notarisation Apple. Vérifiez
la source officielle si macOS bloque l'ouverture et ne désactivez jamais ses
protections globales. Le MIDI matériel, le Stream Deck physique, l'audio et la
projection restent à vérifier sur votre installation avant exploitation.

Les installateurs Windows, leurs liens et leurs empreintes restent inchangés.
Les premiers documents joints à cette release décrivent la livraison Windows ;
ce complément et le manifeste Mac décrivent l'ajout macOS.

---

# StageFlow v2027 · macOS

Prepare patches, groups, printable Excel workbooks and stage plans on your Mac,
then coordinate the tools your show needs. StageFlow is free and every suite
application remains usable on its own.

Choose the Apple Silicon or Intel download above. **macOS 14 or later** is
required. Open the DMG and drag StageFlow.app into Applications; save and quit
any previous version first. Your projects and settings are not replaced.

This edition includes spreadsheet-style patch editing, local StageFlow
projects, portable copies, voluntary Windows/Mac LAN LIVE sessions, a compact
suite console, QR mobile controls, label alerts and optional OSC/CoreMIDI/
Stream Deck controls. The Mac plugin and FR/EN getting-started guide are included.
The console folds on small displays to keep the patch usable.

Both architecture-specific installers were built, mounted and started on
native Mac runners, with software tests and screenshot review. They are
**ad-hoc integrity-signed**, not Developer ID signed or Apple-notarized. Use
only the opening procedure permitted by macOS after checking the official
source; never disable system-wide protection. Physical MIDI, Stream Deck,
audio and projection need acceptance on your own hardware. The AutoCAD
connector remains Windows-only; remote commands require real LIVE capabilities.

Windows installers, links and hashes are unchanged. Earlier assets in this
release describe the Windows delivery; this supplement and the Mac manifest
describe the macOS addition.

SiLeMIO / By Mamat----[]---

Source : https://github.com/Mamat79/StageFlow/releases/tag/v2027.0

## v2026.3 · 2026-09-01 · unspecified · original

# StageFlow 2026.3

## Français

StageFlow 2026.3 renforce son rôle de console centrale de la suite SiLeMIO,
tout en laissant chaque logiciel entièrement autonome.

### Contrôles externes

- nouvel écran **Outils → OSC · MIDI · Stream Deck** ;
- textes et réglages désormais lisibles dans les thèmes sombre et clair ;
- réception OSC locale active par défaut, choix explicite de l’interface réseau,
  du port et des retours d’état ;
- tableau bilingue des commandes et adresses OSC personnalisables ;
- apprentissage MIDI : actionnez un bouton pour l’associer à une commande ;
- retours MIDI facultatifs vers les contrôleurs compatibles ;
- plugin Stream Deck fourni avec l’installation et configurable depuis
  l’inspecteur de propriétés Stream Deck ;
- une même liste d’identifiants commande StageFlow, StageMark et StageMon sur le
  projet LIVE courant.

### Exploitation LIVE

- console de suite réductible dans un coin de l’écran ;
- découverte et synchronisation des logiciels répartis sur plusieurs postes du
  même réseau local ;
- état clair des applications installées, ouvertes et connectées ;
- passerelle QR adaptée aux téléphones et tablettes ;
- alertes LIVE limitées volontairement aux changements de labels ;
- acquittement des alertes propre à chaque contrôleur, avec remise à zéro
  générale depuis StageFlow ;
- arrêt du LIVE et fermeture de StageFlow fiabilisés afin que la fenêtre ne se
  fige plus pendant l'arrêt des services réseau.

### Cohérence de la suite

- nom public **StageDesk** appliqué dans StageFlow et dans les guides ;
- console ordonnée : StageFlow, StageDesk, StageMark, StageMon, Dante Config
  Editor, AutoCAD ;
- terme **show** utilisé dans les deux langues pour le nom du projet.

### Projet et compatibilité

- transport sûr des domaines et fichiers binaires appartenant aux autres
  logiciels de la suite ;
- conservation des domaines futurs inconnus pour permettre l’ajout de nouveaux
  outils sans rendre les anciens incompatibles ;
- paquet `.stageflowpack` pour échanger ou archiver un projet comme un seul
  fichier ;
- dépôt public simplifié : `github.com/Mamat79/StageFlow`.

## English

StageFlow 2026.3 adds one external-control centre for OSC, MIDI learn and the
included Stream Deck plugin. A stable shared command list can control StageFlow,
StageMark and StageMon while they are connected to the same LIVE project.

The suite console can now collapse into a compact control strip. Network LIVE
supports applications distributed across several computers on the same local
network, the QR portal adapts to phones and tablets, and LIVE alerts are
deliberately limited to label changes. Future unknown project domains and
binary assets remain preserved, and `.stageflowpack` can carry a project as one
portable file. LIVE shutdown and application closing no longer block the user
interface while network services stop.

Every application remains usable on its own, with LIVE and all external
control features disabled whenever they are not needed.

External-control text now remains readable in both themes. StageDesk uses its
current public name throughout StageFlow, the suite console follows the order
StageFlow, StageDesk, StageMark, StageMon, Dante Config Editor, AutoCAD, and
both languages use **show** for the project name.

Source : https://github.com/Mamat79/StageFlow/releases/tag/v2026.3

## v2026.2 · 2026-08-31 · unspecified · original

# StageFlow 2026.2

StageFlow est l'atelier gratuit de patch, de groupes et de plan de scène de la
suite SiLeMIO. Il fonctionne seul, hors ligne, ou comme console centrale d'un
projet partagé avec Save My Time, Dante Config Editor, StageMark, StageMon et
AutoCAD.

## Nouveautés principales

- patch libre de 1 à 800 paires et de 1 à 50 groupes, avec choix rapides par
  blocs de 20 ;
- paires communes visibles dans les groupes, avec choix individuel par paire
  et par groupe, puis actions **Tout afficher** et **Tout masquer** ;
- saisie façon tableur : copier-coller, recopie intelligente, Entrée vers le
  bas et Tab vers la cellule suivante ;
- classeur Excel V3 réimportable et une feuille A4 paysage par groupe ;
- plan de scène intégré et connecteur AutoCAD 2026 optionnel ;
- Mode LIVE activable pour synchroniser les applications compatibles ;
- console centrale indiquant quels logiciels sont installés, ouverts et liés
  au projet ;
- portail mobile par QR code réunissant StageFlow et les télécommandes réelles
  de StageMark et StageMon ;
- interface française et anglaise, thèmes clair et sombre, aide intégrée.

Chaque logiciel garde son autonomie. Couper le Mode LIVE rend immédiatement la
main à l'enregistrement et au rechargement manuels.

Cette publication Windows contient `StageFlow-Setup.exe` et son contrôle
SHA-256. StageFlow reste gratuit et facultatif.

Source : https://github.com/Mamat79/StageFlow/releases/tag/v2026.2

## v2026.1.1 · 2026-08-31 · unspecified · original

StageFlow est l’outil gratuit de la suite SiLeMIO pour préparer un patch, organiser les groupes, imprimer une page A4 par groupe et dessiner un plan de scène. Il fonctionne seul, hors ligne, et peut aussi partager le même projet avec les autres applications compatibles.

Nouveautés 2026.1.1 :
- saisie accélérée : Entrée descend et Tab ouvre la cellule suivante, prête à saisir ;
- collage Excel fiabilisé dans la grille ;
- libellé « Balances » en français et « Sound check » en anglais ;
- aide intégrée mise à jour.

Téléchargez `SiLeMIO-StageFlow-Setup.exe`. L’installateur Windows propose aussi le raccourci Bureau et le connecteur AutoCAD.

---

StageFlow is the free SiLeMIO tool for building patches, organizing groups, printing one A4 page per group and drawing stage plans. It works standalone and offline, while remaining ready to share the same project with compatible applications.

Source : https://github.com/Mamat79/StageFlow/releases/tag/v2026.1.1

## v2026.1 · 2026-08-31 · unspecified · original

## Français

StageFlow adopte la numérotation de la suite avec cette version **2026.1**.

- Les valeurs du patch commun apparaissent directement dans les groupes individuels.
- Chaque paire commune peut être affichée ou masquée séparément dans chaque groupe.
- **Tout afficher** et **Tout masquer** règlent toutes les paires d’un groupe en un clic.
- Une valeur propre au groupe reste conservée et visible même si le commun est masqué.
- Les pages Excel/A4 respectent exactement les choix faits pour chaque groupe.
- Les choix rapides du nombre de paires avancent par blocs de 20, avec saisie libre de 1 à 800.
- Un menu classique et une aide intégrée accessible avec **F1** expliquent le fonctionnement.

StageFlow reste gratuit, bilingue et utilisable seul, hors ligne. L’installateur Windows comprend aussi le connecteur AutoCAD 2026 optionnel.

## English

StageFlow now follows the suite versioning scheme with release **2026.1**.

- Common patch values are visible directly inside individual groups.
- Every common pair can be shown or hidden independently for every group.
- **Show all** and **Hide all** update a complete group in one click.
- Group-specific values remain visible and preserved when the common value is hidden.
- Excel/A4 group pages follow the same per-pair choices.
- Pair-count shortcuts use increments of 20 while still accepting any custom value from 1 to 800.
- A standard menu and built-in **F1** help guide users through the workflow.

StageFlow remains free, bilingual, standalone and offline-friendly. The Windows installer also includes the optional AutoCAD 2026 connector.

SHA-256: `A9249BAE10E872CB144426AD978A328CD66D4C9FC8955B6B8D8000DF215215F7`

Source : https://github.com/Mamat79/StageFlow/releases/tag/v2026.1

## v0.1.1 · 2026-08-31 · unspecified · original

## FR

Correctif de compatibilité des projets `.stageflow` partagés :

- accepte les horodatages RFC 3339 avec `Z` ou un décalage numérique tel que `+00:00` ;
- accepte sans normalisation l’horodatage exact produit par SMT ;
- harmonise les schémas Project, Patch, CAD, domaines de suite et provenance ;
- conserve le format de projet StageFlow V1 et l’autonomie de chaque application.

L’installateur Windows inclut StageFlow Desktop et le connecteur AutoCAD 2026 optionnel. StageFlow reste gratuit et fonctionne hors ligne.

## EN

Compatibility fix for shared `.stageflow` projects:

- accepts RFC 3339 timestamps using either `Z` or a numeric offset such as `+00:00`;
- accepts SMT timestamps without normalization;
- aligns Project, Patch, CAD, suite-domain and provenance schemas;
- keeps the StageFlow V1 project format and every application fully standalone.

The Windows installer includes StageFlow Desktop and the optional AutoCAD 2026 connector. StageFlow remains free and offline-friendly.

SHA-256: `CEE2F868C8FF904882223ECA617012E7793B1E93CDDD574C49063005F75A5AD7`

Windows installer is currently unsigned.

Source : https://github.com/Mamat79/StageFlow/releases/tag/v0.1.1

## v0.1.0 · 2026-08-31 · unspecified · original

Première version publique de SiLeMIO StageFlow pour Windows. Application gratuite, autonome, bilingue FR/EN, avec éditeur de patch, patch commun et groupes, export Excel A4, plan de scène, projet partagé .stageflow et connecteur AutoCAD 2026 optionnel.\n\nSHA-256 de l’installateur : 4A6AC24120C22EE791D88709EBA96F15370E96DF7F2C2024F5E5DF0AE4533FA8\n\nL’installateur n’est pas encore signé numériquement ; Windows peut afficher SmartScreen.

Source : https://github.com/Mamat79/StageFlow/releases/tag/v0.1.0
