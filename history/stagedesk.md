# StageDesk — Notes de version / Release notes

## v2027.1.60 · 2026-12-26 · unspecified · original

# StageDesk 2027.1.60

## Français

- **Départs Avantis entre Bridge-3 et Bridge-5.** L’aperçu et le rapport affichent les codes de prélèvement disponibles. Sur le témoin StAux1 Bridge-5, la prise L 4 / R 4 est identifiée comme Post PEQ. Pour les sources Bridge-3, le projet commun conserve l’état Pre ou Post.
- **PDF de conversion.** Pour un changement de prélèvement Avantis approuvé, le PDF indique séparément la source, la valeur de destination avant conversion et le résultat. Les rapports FR et EN ont été relus sur quatre copies Aux stéréo et Matrix mono. Les règles d’écriture restent les mêmes.
- Les contrôles de cette version portent sur les fichiers et les rapports. Le rappel dans Director des sorties de ce lot et les essais sur console physique restent à faire.

## English

- **Avantis sends between Bridge-3 and Bridge-5.** The preview and report show the native tap codes when available. On the Bridge-5 StAux1 witness, L 4 / R 4 is identified as Post PEQ. For Bridge-3 sources, the common console project retains the Pre or Post state.
- **Conversion PDFs.** For an approved Avantis tap change, the PDF identifies the source, previous destination value and result separately. French and English reports were checked against four stereo Aux and mono Matrix copies. The native write rules are unchanged.
- Checks for this version cover the exported files and reports. Director recall of these copies and physical-console checks remain pending.

Source : https://github.com/Mamat79/StageDesk/releases/tag/v2027.1.60

## v2027.1.59 · 2026-12-26 · unspecified · original

# StageDesk 2027.1.59

## Français

- **Égaliseur Yamaha DM5 Compact vers CL3 et QL5.** Le plateau aigu à 6 300 Hz est transférable à sa fréquence exacte. Pour une source à 6 500 Hz, l’aperçu propose le cran vérifié de 6 300 Hz et demande votre accord. Les deux éditeurs Yamaha hors ligne ont confirmé le plateau à 6 300 Hz et −2 dB après rappel, avec le patch de destination conservé sur les copies testées.
- **Transfert partiel lisible.** Si aucun cran vérifié ne se trouve à 10 % ou moins et si la destination a déjà la même forme de plateau, vous pouvez approuver le gain seul. Le rapport distingue le gain transféré et la fréquence conservée à destination. Le cas 8 000 Hz vers un plateau à 10 000 Hz a été relu sur les fichiers exportés.
- Les essais sur consoles physiques restent à faire pour ces trajets.

## English

- **Yamaha DM5 Compact to CL3 and QL5 EQ.** A 6,300 Hz high shelf can be transferred at its exact frequency. For a 6,500 Hz source, the preview offers the verified 6,300 Hz step and asks for your approval. Both Yamaha offline editors confirmed the 6,300 Hz shelf at −2 dB after recall, with destination patching retained in the tested copies.
- **Partial transfers shown in the report.** With no verified step within 10% and the same shelf shape already present on the destination, you can approve a gain-only transfer. The report shows the transferred gain and the retained destination frequency. The 8,000 Hz source and 10,000 Hz destination example was verified by reading the exported files.
- Physical-console testing remains open for these routes.

Source : https://github.com/Mamat79/StageDesk/releases/tag/v2027.1.59

## v2027.1.58 · 2026-12-26 · unspecified · original

# StageDesk 2027.1.58

## Français

- **Coupe-bas Yamaha CL/QL.** Les fréquences vérifiées à 85, 100 et 112 Hz sont lues et transférées exactement. Pour une source à 115 Hz, les crans vérifiés 112 et 118 Hz sont proposés. Les réglages hors sélection, dont la pente de destination sur ces trajets, sont conservés. QL Editor hors ligne a confirmé 112 Hz sur une copie WING et trois scènes DM3 vers QL1 à 80, 85 et 80 Hz, avec le patch Input 4 en place.
- **Noms et réglages par scène.** L’aperçu permet de corriger les noms d’entrée abrégés, y compris dans les lots DiGiCo. Si les correspondances sont revues, les choix de nom et de fréquence toujours applicables sont conservés. Un nouvel accord est nécessaire avant l’export. DM3 Editor hors ligne a confirmé deux noms distincts sur deux scènes WING vers DM3 Standard avec IN 9 préservé.
- **Départs Avantis.** Entre Bridge-3 et Bridge-5, un départ post-fader peut être repris après accord si le niveau est transférable. Un départ source pré-fader, le point global du bus et le panoramique restent à vérifier selon le projet de destination. Les témoins Aux stéréo et Matrix mono ont été relus sur fichier. Le rappel de ces nouveaux départs dans Director et les essais sur console physique restent à faire.

## English

- **Yamaha CL/QL high-pass filters.** Verified frequencies of 85, 100 and 112 Hz can be read and transferred exactly. For a 115 Hz source, the preview offers the verified 112 and 118 Hz steps. Settings outside the selection, including the destination slope on these routes, are preserved. Offline QL Editor confirmed 112 Hz on an export from WING and three DM3-to-QL1 scenes at 80, 85 and 80 Hz, with the Input 4 patch retained.
- **Per-scene names and settings.** The preview allows editing abbreviated input names, including in DiGiCo batches. When mappings are revisited, applicable name and frequency choices are retained. The revised preview requires approval before export. Offline DM3 Editor confirmed two distinct names in two scenes from WING to DM3 Standard, with IN 9 preserved.
- **Avantis sends.** Between Bridge-3 and Bridge-5, a post-fader send can be copied after approval if its level is transferable. For a pre-fader source send, verify the retained destination tap, global bus point and pan in the venue project. Stereo Aux and mono Matrix witnesses were read back from the files. Recall of the newly transferred sends in Director and physical-console checks are still pending.

Source : https://github.com/Mamat79/StageDesk/releases/tag/v2027.1.58

## v2027.1.57 · 2026-12-26 · unspecified · original

# StageDesk 2027.1.57

## Français

- **Gate Yamaha TF vers DM3.** Sur les gates standard des entrées mono reconnues, StageDesk propose l’attaque et le maintien de la source dans l’aperçu. La fermeture et le Key In restent ceux du projet de destination. DM3 Editor hors ligne a rappelé deux scènes TF5 sur DM3 Standard avec des durées distinctes et un patch IN 9 conservé.
- **EQ Yamaha.** Lors d’un transfert partiel, le PDF distingue les adaptations appliquées des valeurs de fréquence et de Q conservées dans la console du lieu.
- **Key In CL/QL vers dLive et Avantis.** Le rapport indique la correspondance du canal de déclenchement si elle existe, ou le réglage à reprendre dans Director, avec les détails du filtre Yamaha reconnu. Le Key In de destination est conservé.
- **Vérifications.** Un projet commun QL5 de recette a fourni deux scènes vers dLive S7000 et Avantis, avec relecture des PDF. Un show X32 issu d’un projet commun Lawo de recette a été relu sur fichier avec deux cues et ses deux scènes. Le rappel de ces copies dans Director et X32-Edit, ainsi que les essais sur console physique, restent à faire.

## English

- **Yamaha TF gate to DM3.** For recognized standard gates on mono inputs, StageDesk proposes the source attack and hold times in the preview. Gate decay and Key In are retained from the destination project. Offline DM3 Editor recalled two TF5 scenes on DM3 Standard with distinct times and the IN 9 patch preserved.
- **Yamaha EQ.** When only part of a band can be transferred, the PDF distinguishes the adaptations that were applied from the frequency and Q kept on the venue console.
- **CL/QL Key In to dLive and Avantis.** The report shows the trigger input mapping when available or identifies the setting to recreate in Director, including details of the recognized Yamaha filter. The destination Key In is retained.
- **Verification.** One QL5 test exchange project supplied two scenes each for dLive S7000 and Avantis, and both PDFs were checked. An X32 show from a Lawo test exchange project was read back from disk with its two cues and scenes. Recall of these copies in Director and X32-Edit, and physical-console checks, remain pending.

Source : https://github.com/Mamat79/StageDesk/releases/tag/v2027.1.57

## v2027.1.56 · 2026-12-26 · unspecified · original

# StageDesk 2027.1.56

## Français

- **Lots Yamaha TF.** Une révision des correspondances communes met à jour les Aux stéréo et matrices hérités. Les choix et exclusions propres à chaque scène restent en place. Le TF5 a été vérifié sur deux scènes modifiées et sur un lot réunissant mise à jour et création.
- **Protection Yamaha TF.** Lorsqu’une scène est créée à partir d’un modèle protégé, l’aperçu et le PDF indiquent que la nouvelle scène est modifiable et que le modèle reste protégé. StageDesk relit les deux états dans la copie.
- **Groupes Lawo.** Une révision commune conserve les exceptions par scène. Le trajet Lawo vers X32 a été vérifié sur deux fichiers séparés, avec approbation du nom adapté et relecture des affectations. Si les affectations d’une scène Lawo n’ont pas été lues, le rapport le signale et celles du projet du lieu restent en place.
- **Rapports dLive et Avantis.** Le rapport Manual RMS distingue les codes recopiés dans un bloc natif et ceux qui restent sans équivalence lors d’un échange entre formats. Les rapports signalent également les réglages de dynamique des voies DM3 ou DM3 Standard laissées sans destination.
- **Périmètre vérifié.** Les nouveaux contrôles portent sur l’interface StageDesk, les copies exportées et leurs rapports. Les rappels de ces nouvelles copies dans les éditeurs constructeurs et les essais sur console physique restent à faire.

## English

- **Yamaha TF batches.** Revising shared mappings updates inherited stereo Aux and Matrix choices. Scene-specific choices and skips are kept. TF5 was verified with two existing scenes and with a batch that updates one scene and creates another.
- **Yamaha TF scene protection.** When a scene is created from a protected template, the preview and PDF show that the new scene is writable and the template remains protected. StageDesk reads back both states in the copy.
- **Lawo groups.** Revising a shared group mapping keeps scene overrides. Lawo to X32 was verified with two separate files, including approval of an adapted name and readback of group assignments. When source assignments could not be read for a Lawo scene, the report flags them and the venue assignments are retained.
- **dLive and Avantis reports.** Manual RMS reports distinguish codes copied in the native block from codes with no verified equivalent across formats. Reports also include dynamics settings from unmapped DM3 and DM3 Standard inputs.
- **Verification scope.** The new checks cover the StageDesk workflow, exported files and their reports. Recall of these new copies in manufacturer editors and physical-console checks remain pending.

Source : https://github.com/Mamat79/StageDesk/releases/tag/v2027.1.56

## v2027.1.55 · 2026-12-26 · unspecified · original

# StageDesk 2027.1.55

## Français

- **Départs à faible niveau vers WING.** Dans les exports sur fichier compatibles, StageDesk propose le cran fini vérifié à −89,5 dB au lieu d’écrire un niveau que WING Edit peut rappeler à −∞. Un vrai silence source est conservé.
- **Aperçu et rapport.** L’aperçu demande l’accord et affiche les niveaux avec l’unité dB. Le PDF FR/EN donne les valeurs source et exportées et classe les écarts numériques.
- **Vérifications.** WING Edit 3.3.3 hors ligne a rappelé et réexporté les témoins X32/M32, TF5 et DM5 Compact. Le moteur a aussi vérifié le patch, l’activation et les départs hors sélection. Les essais sur console physique restent à faire.

## English

- **Quiet sends to WING.** For compatible file exports, StageDesk offers the verified finite step of −89.5 dB where WING Edit would otherwise recall a lower tested value as −∞. Source silence is preserved.
- **Preview and report.** The preview asks for approval and displays levels in dB. The French and English PDFs show the source and exported values and group numerical differences.
- **Verification.** Offline WING Edit 3.3.3 recalled and re-exported the X32/M32, TF5 and DM5 Compact examples. Structural tests also checked patching, enabled states and unselected sends. Physical-console checks remain pending.

Source : https://github.com/Mamat79/StageDesk/releases/tag/v2027.1.55

## v2027.1.54 · 2026-12-26 · unspecified · original

# StageDesk 2027.1.54

## Français

- **Faders d’entrée vers WING.** Quand un niveau fini est sous le premier cran fini vérifié, l’aperçu propose −89,5 dB pour les trajets Yamaha TF et DM5, Lawo mc², X32/M32 et VENUE pris en charge.
- **Faders de sortie et DCA X32/M32 vers WING.** La même adaptation s’applique aux sorties compatibles et aux DCA associés. Le silence source reste à −∞.
- **Aperçu et rapport.** L’export attend l’accord pour l’adaptation et rapporte le niveau d’origine, le niveau obtenu et le motif. Les niveaux de départ suivent leurs propres règles.
- **Vérifications.** WING Edit 3.3.3 hors ligne a confirmé le cran fini au rappel et à la sauvegarde, notamment sur les auxiliaires, bus, matrices, Main et DCA. Un témoin TF5 converti a également été relu dans l’éditeur. Les autres trajets du lot ont été contrôlés sur fichier et par leurs rapports. Les essais sur console physique restent à faire.

## English

- **Input faders to WING.** When a finite level falls below the first verified finite step, the preview offers −89.5 dB on supported Yamaha TF and DM5, Lawo mc², X32/M32 and VENUE routes.
- **X32/M32 output and DCA faders to WING.** The same adaptation applies to compatible mapped outputs and DCAs. Source silence remains at −∞.
- **Preview and report.** Export requires approval of the adaptation and reports the source level, resulting level and reason. Send levels follow their own rules.
- **Verification.** Offline WING Edit 3.3.3 confirmed the finite step on recall and save, including on auxiliaries, buses, matrices, Main and DCAs. A converted TF5 example was also checked in the editor. The other routes in this release were checked through generated files and reports. Physical-console checks remain pending.

Source : https://github.com/Mamat79/StageDesk/releases/tag/v2027.1.54

## v2027.1.53 · 2026-12-26 · unspecified · original

# StageDesk 2027.1.53

## Français

- **Affectation des scènes.** Lorsque les emplacements libres ne suffisent pas, l’aperçu propose des scènes enregistrées distinctes pour le surplus et les scènes sans destination. Les boutons appliquent les affectations affichées.
- **Motif des omissions.** Le rapport précise lorsqu’une scène a été écartée à la demande de l’utilisateur car ses correspondances n’auraient transféré aucun réglage.
- **Dynamique Yamaha TF vers dLive et Avantis.** Les seuils, durées et autres valeurs reconnues des voies sans destination figurent parmi les réglages non transférés, dans les PDF FR et EN. Le code de ratio inconnu 255 est conservé dans le rapport.
- **Lecture de l’EQ.** Le PDF classe aussi les écarts de Q lorsqu’il s’agit d’un champ numérique distinct. Le classement mesure l’écart numérique de Q.
- **Vérifications.** QL Editor a confirmé l’adaptation d’une bande EQ TF5 vers QL5 et rappelé Balance et Concert en profil QL1 depuis un projet commun dLive. Les contrôles des nouvelles mentions TF vers dLive et Avantis portent sur les fichiers et les rapports. Les rappels Director correspondants et les essais sur console physique restent à faire.

## English

- **Scene assignments.** When there are too few free slots, the preview suggests distinct saved scenes for excess creations and scenes without a destination. Each button applies the displayed assignments.
- **Omission reasons.** The report identifies scenes omitted at the user's request when their mappings would transfer no settings.
- **Yamaha TF dynamics to dLive and Avantis.** Known thresholds, timings and other values for unmapped channels appear as untransferred settings in the French and English PDFs. Unknown ratio code 255 remains visible in the report.
- **EQ review.** The PDF also ranks Q differences when Q is reported as a separate numerical field. The ranking measures the numerical Q difference.
- **Verification.** QL Editor confirmed a TF5 EQ-band adaptation on QL5 and recalled Balance and Concert in the QL1 model from a common dLive project. The updated TF-to-dLive and TF-to-Avantis reports were checked against generated files. The associated Director recalls and physical-console checks remain pending.

Source : https://github.com/Mamat79/StageDesk/releases/tag/v2027.1.53

## v2027.1.52 · 2026-12-26 · unspecified · original

# StageDesk 2027.1.52

## Français

- **Gate et compresseur Yamaha TF ↔ DM3 ou DM3 Standard.** Le mode complet propose les deux traitements dans le même export, avec correspondance par voie. Après accord, le gate reprend le seuil, l’activation et la profondeur finie. Vers TF, l’attaque et le maintien sont aussi proposés aux crans compatibles. Le rapport indique les durées conservées et les profondeurs infinies qui restent à ajuster.
- **Compresseur DM3 vers dLive et Avantis.** Un ratio source codé 255 est explicite et laisse le ratio Director en place. Lorsque l’ancien gain de destination n’est lisible qu’en code natif, le rapport affiche ce code et indique le cran proposé ou la valeur conservée.
- **Vérifications.** TF Editor et DM3 Editor ont rappelé deux scènes dans chaque sens sur les témoins DM3, DM3 Standard et TF5. Les nouvelles mentions Director ont été contrôlées sur fichiers dLive S7000 v14 et Avantis Bridge-5. Les rappels Director correspondants et les essais sur signal et sur console restent à faire.

## English

- **Yamaha TF ↔ DM3 or DM3 Standard gate and compressor.** Full conversion offers both processors in a single export with channel mapping. After approval, StageDesk transfers the gate threshold, enabled state and finite range. For TF destinations, it also offers compatible attack and hold steps. The report lists retained timing values and infinite ranges that need manual review.
- **DM3 compressor to dLive and Avantis.** The report identifies source ratio code 255 and confirms that the Director ratio is retained. If the previous destination gain can only be read as a native code, the report shows the code and identifies the proposed step or retained value.
- **Verification.** TF Editor and DM3 Editor recalled two scenes in each direction on the DM3, DM3 Standard and TF5 test routes. The updated Director report was checked against dLive S7000 v14 and Avantis Bridge-5 files. The corresponding Director recalls, signal tests and console checks remain pending.

Source : https://github.com/Mamat79/StageDesk/releases/tag/v2027.1.52

## v2027.1.51 · 2026-12-26 · unspecified · original

# StageDesk 2027.1.51

## Français

- **Compresseur Yamaha TF vers DM3 et DM3 Standard.** Le mode complet propose les réglages compatibles du compresseur manuel standard, avec correspondance par voie. StageDesk conserve le coude, le KeyIn et les réglages hors sélection de la console de destination. Les ratios TF inconnus, dont le code 255, sont signalés et laissent le ratio DM3 en place.
- **Rapport PDF.** Le rapport indique comment rappeler les scènes DM3 par numéro. Il donne la durée relue dans le fichier, qui peut être plus précise que celle affichée dans DYN 2.
- **Périmètre vérifié.** Sur TF5 vers DM3 Standard, deux scènes ont été créées et rappelées dans DM3 Editor hors ligne. Les attaques, relâchements, coude, KeyIn et patch de la voie témoin ont été contrôlés. Le trajet TF3 vers DM3 Standard avec un ratio inconnu a été vérifié sur fichier. Le contrôle sur signal ou sur console reste à faire.

## English

- **Yamaha TF compressor to DM3 and DM3 Standard.** Full conversion offers compatible settings from the standard manual compressor, with per-channel mapping. StageDesk retains the destination knee, Key In and unselected settings. Unknown TF ratios, including code 255, are reported and leave the DM3 ratio unchanged.
- **PDF report.** The report explains how to recall DM3 scenes by number. It lists the time read back from the file, which may have more decimal places than the DYN 2 display.
- **Verified scope.** Two scenes were created from a TF5 project and recalled on the DM3 Standard model in offline DM3 Editor. Attack, release, knee, Key In and the tested input patch were checked. TF3 to DM3 Standard with an unknown ratio was verified on file. Signal and hardware checks remain pending.

Source : https://github.com/Mamat79/StageDesk/releases/tag/v2027.1.51

## v2027.1.50 · 2026-12-26 · unspecified · original

# StageDesk 2027.1.50

## Français

- **Compresseur DM3 et DM3 Standard vers Yamaha TF.** Le mode complet propose les réglages compatibles du compresseur standard mono. Le coude, le détecteur et les réglages hors sélection restent ceux du TF. Un ratio DM3 codé 255 est signalé et le ratio TF est conservé.
- **Attaque TF5 vers dLive v14 et Avantis Bridge-5.** L’aperçu peut proposer 18,6 ms à partir de 19 ms même si l’ancienne attaque Manual RMS de destination est hors table. Le PDF garde le code natif précédent. Une attaque de 20 ms sans cran attesté conserve le réglage de destination.
- **Finalisation des exports Windows.** Si un verrou temporaire empêche le déplacement du dossier de préparation, StageDesk réessaie brièvement la même opération. Un dossier de destination existant est préservé.
- **Vérification.** Deux scènes DM3 ont été relues dans un fichier TF5 exporté. Des essais sur fichiers couvrent aussi TF3, dLive S7000 v14 et Avantis Bridge-5. Les nouveaux rappels dans TF Editor ou Director et les essais sur console restent à faire.

## English

- **DM3 and DM3 Standard compressor to Yamaha TF.** Full conversion offers compatible settings from the standard mono compressor. The TF knee, detector and unselected settings are preserved. A DM3 ratio stored as code 255 is reported and the TF ratio is retained.
- **TF5 attack to dLive v14 and Avantis Bridge-5.** The preview can offer 18.6 ms from 19 ms even when the previous Manual RMS attack is unlisted. The PDF keeps the previous native code. A 20 ms source without a verified step leaves the destination setting unchanged.
- **Windows export finalization.** If a temporary file lock prevents the export folder from being moved, StageDesk briefly retries the same operation. An existing destination folder is preserved.
- **Verification.** Two DM3 scenes were read back from an exported TF5 file. File tests also cover TF3, dLive S7000 v14 and Avantis Bridge-5. The new TF Editor and Director recalls and console checks remain pending.

**Disponibilité / Availability**

Windows x64 2027.1.50. macOS reste disponible / is still available at [2027.1.30](https://github.com/Mamat79/StageDesk/releases/tag/v2027.1.30).

Source : https://github.com/Mamat79/StageDesk/releases/tag/v2027.1.50

## v2027.1.49 · 2026-12-25 · unspecified · original

# StageDesk 2027.1.49

## Français

- **Relâchement vers dLive et Avantis.** Un bloc Manual RMS reconnu accepte un cran attesté après accord, même si StageDesk ne sait pas lire l’ancienne durée. Le code natif précédent reste visible dans l’aperçu et le PDF.
- **Départs sans correspondance.** Le rapport indique les codes de prélèvement dLive et, sur Avantis Bridge-5, le prélèvement et le code natif du panoramique si ce dernier réglage est sélectionné.
- **Vérification.** Deux scènes du même projet commun QL5 ont été relues sur dLive S7000 v14 et Avantis Bridge-5 avec 187 → 184 ms et 197 → 200 ms. Le mix courant, les protections et les scènes hors sélection ont été préservés. Ces copies restent à rappeler dans Director et à vérifier sur console.

## English

- **Release transfer to dLive and Avantis.** A recognized Manual RMS block can use a verified time after approval, even when StageDesk cannot decode the previous time. The old native code remains visible in the preview and PDF.
- **Unmapped sends.** The report shows dLive pickoff codes and, on Avantis Bridge-5, the pickoff and native pan code when pan is selected.
- **Verification.** Two scenes from one QL5 common project were read back on dLive S7000 v14 and Avantis Bridge-5 with 187 → 184 ms and 197 → 200 ms. The current mix, recall protections and unselected scenes were preserved. These copies still require Director recall and console verification.

**Disponibilité / Availability**

Windows x64 2027.1.49. macOS reste disponible / is still available at [2027.1.30](https://github.com/Mamat79/StageDesk/releases/tag/v2027.1.30).

Source : https://github.com/Mamat79/StageDesk/releases/tag/v2027.1.49

## v2027.1.48 · 2026-12-25 · unspecified · original

# StageDesk 2027.1.48

## Français

- **Relâchement CL/QL vers TF, WING et X32/M32.** Sur les profils CL3 et QL5 qualifiés, confirmez que la source fonctionne à 48 kHz pour proposer les durées attestées. L’aperçu indique le cran cible et le rapport consigne l’accord. Les valeurs sans correspondance qualifiée restent à reprendre manuellement.
- **Deux scènes depuis un même projet commun.** Le témoin QL5 a créé Balance et Concert sur TF5 et TF3, avec la voie source 7 affectée aux voies 9 et 10 respectivement. Les durées de 187 et 197 ms ont été relues dans les copies et le PDF indique les deux correspondances.
- **Rapport PDF.** Les écarts de fréquence sont ordonnés du plus grand au plus petit dans chaque tranche de pourcentage, y compris pour les coupe-bas dont les deux fréquences sont connues et le motif ne contient pas de pourcentage.
- **Limites.** Les nouvelles copies ont été relues sur fichier. Le rappel constructeur et l’essai sur console restent à faire pour ces nouveaux trajets. La notice bilingue accessible depuis le menu d’aide détaille les profils et les limites.

## English

- **CL/QL release to TF, WING and X32/M32.** With qualified CL3 and QL5 profiles, confirm that the source runs at 48 kHz to use verified durations. The preview shows the destination step and the report records approval. Settings without a verified mapping still require manual review.
- **Two scenes from one common project.** The QL5 test created Balance and Concert on TF5 and TF3, mapping source input 7 to destination inputs 9 and 10 respectively. The 187 and 197 ms values were read back from the output files and both mappings are shown in the PDF.
- **PDF report.** Frequency differences are ordered from largest to smallest within each percentage band, including high-pass filters where both frequencies are known and the reason has no percentage.
- **Limits.** The new outputs were verified by file readback. Manufacturer editor recall and physical-console checks are still pending for these new routes. The bilingual guide in the Help menu describes supported profiles and limits.

**Disponibilité / Availability**

Windows x64 2027.1.48. macOS reste disponible / is still available at [2027.1.30](https://github.com/Mamat79/StageDesk/releases/tag/v2027.1.30).

Source : https://github.com/Mamat79/StageDesk/releases/tag/v2027.1.48

## v2027.1.47 · 2026-12-25 · unspecified · original

# StageDesk 2027.1.47

## Français

- Corrige une erreur d’export vers Yamaha TF lorsque le seuil de compresseur de la source est inconnu et que le seuil de la destination est conservé. Le rapport indique que le seuil source est inconnu et cite la relecture du seuil conservé. Le bloc natif non sélectionné reste intact.
- La notice bilingue de la .46 reste accessible depuis le menu d’aide. La conversion dépend des formats, modèles et réglages choisis. Le contrôle final sur la console du lieu reste nécessaire.

## English

- Fixes a Yamaha TF export error when the source compressor threshold is unknown and the destination threshold is retained. The report lists the source threshold as unknown and cites readback of the retained threshold. The untouched native block is preserved.
- The .46 bilingual guide is still available from the Help menu. Conversion depends on the selected formats, console models and settings. Verify the result on the venue console before use.


**Disponibilité / Availability**

Windows x64 2027.1.47. macOS reste disponible / is still available at [2027.1.30](https://github.com/Mamat79/StageDesk/releases/tag/v2027.1.30).

Source : https://github.com/Mamat79/StageDesk/releases/tag/v2027.1.47

## v2027.1.46 · 2026-12-25 · unspecified · original

# StageDesk 2027.1.46

## Français

- **Aide à la conversion.** Le menu d’aide ouvre une notice bilingue consacrée au projet commun, aux scènes, aux correspondances et aux valeurs proposées avant export. La notice distingue la relecture du fichier, le rappel dans un éditeur et l’essai sur console.
- **Depuis la précédente version publique.** Le mode complet peut préparer plusieurs scènes et plusieurs destinations avec une même source sur les trajets pris en charge. La création ou la mise à jour des scènes se confirme dans l’aperçu. Le rapport PDF indique les correspondances, adaptations et omissions par scène.
- **Exemples vérifiés.** Le coupe-bas WING à 134 Hz est repris à 132 Hz sur QL5 après accord et rappel hors ligne. Sur les copies WING → X32/M32 relues dans StageDesk, un départ à −7,6 dB peut être repris à −7,5 dB après accord. Le rappel éditeur de ces nouveaux crans X32/M32 reste à faire.
- **Couverture.** La conversion complète dépend des deux formats, des modèles et des réglages choisis. Les quatre rappels du lot TF5 → dLive/Avantis et la relecture des nouvelles sessions DiGiCo SD11/Quantum 2 dans leurs éditeurs restent ouverts. Vérifiez le patch, les protections et les réglages nécessaires avant diffusion.

## English

- **Conversion help.** The Help menu opens a bilingual guide to the common project, scenes, mappings and proposed values before export. The guide distinguishes file readback, editor recall and physical-console verification.
- **Since the previous public release.** Full mode can prepare several scenes and destinations from one source on supported routes. Review and approve scene creation or updates in the preview. The PDF reports mappings, adaptations and omissions by scene.
- **Verified examples.** A WING high-pass filter at 134 Hz is transferred to QL5 at 132 Hz after approval, with offline editor recall verified. In WING → X32/M32 files read back by StageDesk, a send at −7.6 dB can use −7.5 dB after approval. Recall of the new X32/M32 steps in the editor is pending.
- **Coverage.** Full conversion depends on both formats, the console models and the selected fields. The four TF5 → dLive/Avantis recalls and editor readback of new DiGiCo SD11/Quantum 2 sessions are pending. Check patching, recall protections and relevant settings before a show.


**Disponibilité / Availability**

Windows x64 2027.1.46. macOS reste disponible / is still available at [2027.1.30](https://github.com/Mamat79/StageDesk/releases/tag/v2027.1.30).

Source : https://github.com/Mamat79/StageDesk/releases/tag/v2027.1.46

## v2027.1.30 · 2026-11-29 · unspecified · original

# StageDesk 2027.1.30 · Maintenance de sécurité

## Français

- Les échanges avec StageFlow LIVE limitent les ressources utilisées pour découvrir les sessions et lire les réponses réseau. Les réponses qui dépassent les limites sont refusées.
- L’ouverture des projets Allen & Heath GLD et SSL Live contrôle les tailles déclarées et décompressées. Les protections SSL Live s’appliquent aussi à la lecture de l’état enregistré et à la relecture des cues.
- L’export CSV Dante Config Editor signale les noms que les tableurs interprètent comme des formules. L’export XML natif permet de conserver ces noms tels quels.
- Une tentative de remplacement de licence qui échoue conserve la licence active. Une relance de la même activation réutilise l’identité d’installation en attente.

## English

- StageFlow LIVE limits the resources used for session discovery and reading network responses. Responses beyond those limits are rejected.
- Opening Allen & Heath GLD and SSL Live projects checks the declared and expanded sizes. SSL Live protection also covers saved state and cue readback.
- Dante Config Editor CSV export flags names that spreadsheets interpret as formulas. Native XML export preserves those names exactly.
- A failed attempt to replace a licence preserves the active licence. Retrying the same activation reuses its pending installation identity.

## Téléchargements / Downloads

StageDesk 2027.1.30 est disponible pour Windows x64, macOS Apple Silicon et macOS Intel. [Notes macOS en français et en anglais](https://github.com/Mamat79/StageDesk/releases/download/v2027.1.30/RELEASE_NOTES_2027.1.30_MACOS.md).

StageDesk 2027.1.30 is available for Windows x64, macOS Apple Silicon, and macOS Intel. [Mac release notes in French and English](https://github.com/Mamat79/StageDesk/releases/download/v2027.1.30/RELEASE_NOTES_2027.1.30_MACOS.md).

Source : https://github.com/Mamat79/StageDesk/releases/tag/v2027.1.30

## v2027.1.30 · 2026-11-29 · unspecified · original

# StageDesk 2027.1.30 · Maintenance de sécurité

## Français

- Les échanges avec StageFlow LIVE limitent les ressources utilisées pour découvrir les sessions et lire les réponses réseau. Les réponses qui dépassent les limites sont refusées.
- L’ouverture des projets Allen & Heath GLD et SSL Live contrôle les tailles déclarées et décompressées. Les protections SSL Live s’appliquent aussi à la lecture de l’état enregistré et à la relecture des cues.
- L’export CSV Dante Config Editor signale les noms que les tableurs interprètent comme des formules. L’export XML natif permet de conserver ces noms tels quels.
- Une tentative de remplacement de licence qui échoue conserve la licence active. Une relance de la même activation réutilise l’identité d’installation en attente.

## English

- StageFlow LIVE limits the resources used for session discovery and reading network responses. Responses beyond those limits are rejected.
- Opening Allen & Heath GLD and SSL Live projects checks the declared and expanded sizes. SSL Live protection also covers saved state and cue readback.
- Dante Config Editor CSV export flags names that spreadsheets interpret as formulas. Native XML export preserves those names exactly.
- A failed attempt to replace a licence preserves the active licence. Retrying the same activation reuses its pending installation identity.

## Téléchargements / Downloads

Cette livraison concerne Windows x64. Les paquets macOS restent disponibles dans la [version 2027.1.29](https://github.com/Mamat79/StageDesk/releases/tag/v2027.1.29).

This update is for Windows x64. The macOS packages are available in [version 2027.1.29](https://github.com/Mamat79/StageDesk/releases/tag/v2027.1.29).

Source : https://github.com/Mamat79/StageDesk/releases/tag/v2027.1.30

## v2027.1.29 · 2026-11-23 · unspecified · original

# StageDesk 2027.1.29 · Avantis dPack

## Français

- En réseau ou via **Director sur ce PC**, les profils **Avantis dPack** et **Avantis Solo dPack** prennent en charge les 96 entrées. Les profils standard couvrent 64 entrées. Le bouton **Tester** vérifie la réponse de l’entrée 96 avec le profil dPack.
- Dans Avantis Director 2.02 hors ligne sous Windows, les deux modes dPack ont fourni les 96 entrées. StageDesk a envoyé, relu et rétabli les noms et couleurs des entrées 65 et 96 sur le show usine.
- La page Réseau des notices FR/EN détaille la capacité, la sélection du modèle et le transfert sur Current.

## English

- Over the network or using **Director on this computer**, **Avantis dPack** and **Avantis Solo dPack** support all 96 inputs. Standard models cover 64. The **Test** button checks the response from input 96 on a dPack profile.
- Both dPack modes exposed all 96 inputs in offline Avantis Director 2.02 on Windows. StageDesk sent, read back and restored the names and colours of inputs 65 and 96 on the factory show.
- The networking section of the French and English manuals covers capacities, model selection and transfers to Current.

Source : https://github.com/Mamat79/StageDesk/releases/tag/v2027.1.29

## v2027.1.28 · 2026-11-23 · unspecified · original

# StageDesk 2027.1.28 · Connexion aux consoles / Console connectivity

## Français

- **Director sur ce PC** utilise la connexion locale de dLive Director ou Avantis Director et détecte le canal MIDI. La détection réseau dLive et Avantis renseigne aussi l’adresse et le canal du résultat choisi.
- Avant un transfert réseau, choisissez les types de réglages à envoyer parmi ceux disponibles pour la destination. Le transfert direct porte sur **Current**. Utilisez **Show enregistré…** pour travailler sur une scène dans un fichier.
- La flèche du bandeau Source / Modifier / Convertir est centrée en bas. La licence permanente Windows reste à **49 € TTC**. L’édition Mac reste gratuite.

## English

- **Director on this computer** connects locally to dLive Director or Avantis Director and detects the MIDI channel. For dLive and Avantis network discovery, selecting a result also fills in its address and channel.
- Choose which supported settings to send before a network transfer. Direct transfers use **Current**. Use **Saved show…** to work on a scene in a show file.
- The arrow is centred at the bottom of the Source / Edit / Convert strip. The permanent Windows license costs **€49 including tax**. The Mac edition remains free.

Source : https://github.com/Mamat79/StageDesk/releases/tag/v2027.1.28

## v2027.1.27 · 2026-11-23 · unspecified · en

# StageDesk 2027.1.27 · Windows

- The purchase button and StageDesk guides show **€49 including tax** for the permanent Windows license. The one-time purchase is available in the SiLeMI/O store.
- Windows offers a full 30-day trial, including offline. Existing activations retain their licensed installation limits.
- StageDesk 2027.1.26 remains the free Mac edition for Apple Silicon and Intel. Updated Mac guides specify that the price applies to Windows.

Source : https://github.com/Mamat79/StageDesk/releases/tag/v2027.1.27

## v2027.1.27 · 2026-11-23 · unspecified · fr

# StageDesk 2027.1.27 · Windows

- Le bouton d’achat et les notices StageDesk indiquent **49 € TTC** pour la licence permanente Windows. Le paiement unique est disponible sur la boutique SiLeMI/O.
- Windows propose un essai complet de 30 jours, y compris hors ligne. Les licences déjà activées conservent les droits accordés.
- StageDesk 2027.1.26 reste l’édition gratuite pour Mac, sur Apple Silicon et Intel. Les notices Mac actualisées précisent que le tarif concerne Windows.

Source : https://github.com/Mamat79/StageDesk/releases/tag/v2027.1.27

## v2027.1.27 · 2026-11-23 · unspecified · original

# StageDesk 2027.1.27 · Windows

## Français

- Le bouton d’achat et les notices StageDesk indiquent **49 € TTC** pour la licence permanente Windows. Le paiement unique est disponible sur la boutique SiLeMI/O.
- Windows propose un essai complet de 30 jours, y compris hors ligne. Les licences déjà activées conservent les droits accordés.
- StageDesk 2027.1.26 reste l’édition gratuite pour Mac, sur Apple Silicon et Intel. Les notices Mac actualisées précisent que le tarif concerne Windows.

## English

- The purchase button and StageDesk guides show **€49 including tax** for the permanent Windows license. The one-time purchase is available in the SiLeMI/O store.
- Windows offers a full 30-day trial, including offline. Existing activations retain their licensed installation limits.
- StageDesk 2027.1.26 remains the free Mac edition for Apple Silicon and Intel. Updated Mac guides specify that the price applies to Windows.

Source : https://github.com/Mamat79/StageDesk/releases/tag/v2027.1.27

## v2027.1.26 · 2026-11-22 · unspecified · en

# StageDesk 2027.1.26 · Windows x64

- The dLive and Avantis network preview lists selected changes to Current. StageDesk reads back labels and colours on both families and also checks mutes and supported fader steps on dLive.
- The group and pair pulse while a StageFlow LIVE label alert is unread.
- The Windows trial includes every feature for 30 days, including offline. The first launch after the trial requires a licence. Reinstalling under the same Windows account keeps the start date. Existing activations retain their entitlements and work offline.
- Windows manuals are available in French and English. Physical console testing remains pending.

Source : https://github.com/Mamat79/StageDesk/releases/tag/v2027.1.26

## v2027.1.26 · 2026-11-22 · unspecified · fr

# StageDesk 2027.1.26 · Windows x64

- L’aperçu réseau dLive et Avantis détaille les changements sélectionnés sur Current. StageDesk relit les labels et couleurs sur les deux familles, et les mutes et paliers de fader reconnus sur dLive.
- Le groupe et la paire clignotent tant qu’une alerte StageFlow LIVE de label reste à lire.
- L’essai Windows donne accès à toutes les fonctions pendant 30 jours, même hors ligne. Le premier démarrage après l’essai demande une licence. Une réinstallation sous le même compte conserve la date de départ. Les licences déjà activées gardent leurs droits et fonctionnent hors ligne.
- Les guides Windows sont disponibles en français et en anglais. La recette sur console physique reste à faire.

Source : https://github.com/Mamat79/StageDesk/releases/tag/v2027.1.26

## v2027.1.26 · 2026-11-22 · unspecified · original

# StageDesk 2027.1.26

## Français

- **dLive et Avantis en réseau local.** L’aperçu de Current liste les changements sélectionnés et les valeurs lisibles avant envoi. StageDesk relit les labels et les couleurs sur les deux familles, ainsi que les mutes et les paliers de fader reconnus sur dLive. Les autres paramètres envoyés peuvent demander une vérification sur la console.
- **StageFlow LIVE.** Un point clignote sur le groupe et la paire concernés tant qu’une alerte de label reste à lire.
- **macOS.** L’usage reste gratuit, même hors ligne. L’activation d’un nouveau code est disponible sur Windows.
- Les notices FR et EN couvrent les protocoles réseau, les transferts et les vérifications manuelles. L’essai réseau sur une console physique reste à faire.

Disponible pour Windows x64, macOS Apple Silicon et macOS Intel.

- L’essai Windows donne accès à toutes les fonctions pendant 30 jours, même hors ligne. Le premier démarrage après l’essai demande une licence. Une réinstallation sous le même compte conserve la date de départ. Les licences déjà activées gardent leurs droits et fonctionnent hors ligne.

[Notes Windows FR](https://github.com/Mamat79/StageDesk/releases/download/v2027.1.26/RELEASE_NOTES_2027.1.26-WINDOWS-FR.md)

## English

- **dLive and Avantis on the local network.** The Current preview lists selected changes and readable values before sending. StageDesk reads back labels and colours on both families and also checks mutes and supported fader steps on dLive. Other sent settings may require a check on the console.
- **StageFlow LIVE.** A dot pulses on the affected group and pair while a label alert is unread.
- **macOS.** StageDesk remains free to use, including offline. New licence code activation is available on Windows.
- The French and English manuals cover networking protocols, transfer and manual checks. Physical console testing remains pending.

Available for Windows x64, macOS Apple Silicon and macOS Intel.

- The Windows trial includes every feature for 30 days, including offline. The first launch after the trial requires a licence. Reinstalling under the same Windows account keeps the start date. Existing activations retain their entitlements and work offline.

[Windows release notes EN](https://github.com/Mamat79/StageDesk/releases/download/v2027.1.26/RELEASE_NOTES_2027.1.26-WINDOWS-EN.md)

Source : https://github.com/Mamat79/StageDesk/releases/tag/v2027.1.26

## v2027.1.26 · 2026-11-22 · unspecified · original

# StageDesk 2027.1.26 · macOS

## Français

- **dLive et Avantis en réseau local.** L’aperçu de Current liste les changements sélectionnés et les valeurs lisibles avant envoi. StageDesk relit les labels et les couleurs sur les deux familles, ainsi que les mutes et les paliers de fader reconnus sur dLive. Les autres paramètres envoyés peuvent demander une vérification sur la console.
- **StageFlow LIVE.** Un point clignote sur le groupe et la paire concernés tant qu’une alerte de label reste à lire.
- **macOS.** L’usage reste gratuit, même hors ligne. L’activation d’un nouveau code est disponible sur Windows.
- Les notices FR et EN couvrent les protocoles réseau, les transferts et les vérifications manuelles. L’essai réseau sur une console physique reste à faire.

Cette version Mac est disponible pour Apple Silicon et Intel. Pour Windows, la version publique reste la 2027.1.25.

## English

- **dLive and Avantis on the local network.** The Current preview lists selected changes and readable values before sending. StageDesk reads back labels and colours on both families and also checks mutes and supported fader steps on dLive. Other sent settings may require a check on the console.
- **StageFlow LIVE.** A dot pulses on the affected group and pair while a label alert is unread.
- **macOS.** StageDesk remains free to use, including offline. New licence code activation is available on Windows.
- The French and English manuals cover networking protocols, transfer and manual checks. Physical console testing remains pending.

This Mac release is available for Apple Silicon and Intel. The public Windows release remains 2027.1.25.

Source : https://github.com/Mamat79/StageDesk/releases/tag/v2027.1.26

## v2027.1.25 · 2026-11-18 · unspecified · original

# StageDesk 2027.1.25

## Français

Les modes **Patch** et **Conversion console** réunissent les fonctions de
préparation et de conversion de StageDesk. En mode complet, un projet console
commun peut servir à plusieurs destinations. Vous pouvez choisir les scènes
et les réglages à reprendre, adapter les correspondances et consulter le
rapport de conversion. La prise en charge dépend de la console, du format de
show et du réglage. L’aperçu indique les adaptations et les reprises manuelles.

La notice décrit les protocoles de connexion directe par console, avec les
ports, les canaux MIDI utiles et les possibilités sur l’état courant et les
scènes. Consultez la page 8 de la notice complète ou la page 6 du démarrage rapide.
Les guides de la suite SiLeMI/O intégrés à l’aide passent à l’édition 2027.7.
Sur macOS, les conversions acceptent les dossiers temporaires fournis par le système.

Le bouton d’achat ouvre la boutique SiLeMI/O. La licence permanente StageDesk
coûte **99 € TTC**. Les conditions d’utilisation de chaque plateforme et
les possibilités d’activation sont précisées avant l’achat et dans l’aide.

## English

The **Patch** and **Console conversion** modes bring together StageDesk’s
preparation and conversion tools. In full mode, one exchange project can serve
several destinations. Choose the scenes and settings to transfer, adjust
resource mappings, and check the conversion report. Support depends on the
console, show format, and setting. The preview identifies adjustments and
settings that need manual follow-up.

The manual lists the direct connection protocols by console, with ports,
MIDI channels where relevant, and support for the current mix and scenes.
See page 8 of the professional guide or page 6 of the quick start.
The in-app SiLeMI/O suite guides are updated to edition 2027.7.
On macOS, conversions accept the system’s temporary directories.

The purchase button opens the SiLeMI/O store. A permanent StageDesk licence
costs **€99 including tax**. Platform-specific licensing and activation
details are available before purchase and in Help.

## Qualification / Validation

L’application Apple Silicon a démarré depuis le DMG monté en lecture seule sur le Mac mini M2. Elle s’est fermée normalement et les contrôles applicatifs ont réussi. Codemagic a signalé un volume occupé lors du démontage après ces contrôles. Les deux DMG et leurs manuels ont été relus et leurs SHA-256 correspondent. Le paquet Intel a été contrôlé statiquement. L’installation personnelle vérifiée dans ce lot concerne le Dell Windows.

The Apple Silicon app launched from the read-only DMG on the M2 Mac mini, exited normally and passed application checks. Codemagic reported a busy volume during cleanup. Both DMGs and their manuals were inspected, and their SHA-256 checksums match. The Intel package was checked statically. Local installation was verified on the Windows Dell.

Source : https://github.com/Mamat79/StageDesk/releases/tag/v2027.1.25

## v2027.1.10 · 2026-11-01 · unspecified · original

# StageDesk 2027.1.10 — Windows / macOS

Ouvrir une source, modifier si besoin, convertir : nouveau projet, nouvelle scène/snapshot, ou insertion dans un projet existant. L'aperçu indique la cible et l'effet CL/QL sur Current. Les outils et formats existants restent accessibles.

Open a source, edit if needed, then convert: new project, new scene/snapshot, or insertion into an existing project. The preview identifies the target and CL/QL effects on Current. Existing tools and formats remain available.

Windows x64 : installateur et ZIP, quatre guides Windows FR/EN et leurs SHA-256. Mise à jour locale vérifiée après sauvegardes ; réglages, modèles et données existantes conservés. Installed visual smoke: 41 renders / 8 language-theme-size combinations, natural exit 0. Three real CL3 file intentions, cancellations, replacement backups and readback passed on synthetic fixtures. No physical console, network/audio acceptance or fresh Yamaha Editor import is claimed.

macOS **2027.1.10**: new Apple Silicon and Intel DMGs, two SHA-256 sidecars and four Mac guides added after separate qualification and eight full anonymous downloads. New Mac CI: 2,193 passed, 0 failed/skipped. ARM read-only mounted DMG smoke exited naturally with code 0; 41 synthetic component renders / 24 conversion views / 8 contexts, eight samples reviewed. Intel static only; macOS 14 metadata minimum; no Developer ID/notarization, personal upgrade, real console/network/audio or adapter writes through the Mac UI. New permanent Mac activation remains unsupported; free Continue remains available. [Vérifications Mac / Mac checks and limits](https://github.com/Mamat79/StageDesk/blob/main/QUALIFICATION-MAC-2027.1.10.md).

[Notes FR/EN](https://github.com/Mamat79/StageDesk/blob/main/RELEASE_NOTES_2027.1.10.md) · [Vérifications et limites / checks and limits](https://github.com/Mamat79/StageDesk/blob/main/QUALIFICATION-WINDOWS-2027.1.10.md)

Installer SHA-256: `9249d58f8dfa38a60e0a6550ad9d398d501812eadae6c98c5bfac688fc1f4a1a`

ZIP SHA-256: `278c8368cfd1772c61fe765450c57fc71ea9bd8fba965b71a9b5fe5830e20741`

Source : https://github.com/Mamat79/StageDesk/releases/tag/v2027.1.10

## v2027.1.9 · 2026-10-26 · unspecified · original

# StageDesk 2027.1.9 — interface de préparation / preparation workspace

**Cette livraison concerne Windows 2027.1.9. Les paquets et notices macOS restent en 2027.1.8.** Les nouveaux paquets Mac seront publiés après leur propre qualification. Les anciennes releases sont conservées.

**This release delivers Windows 2027.1.9. macOS packages and specific manuals remain at 2027.1.8.** New Mac packages will be published after their separate qualification. Previous releases are preserved.

## Français

- La route **Récupérer → Modifier → Envoyer** garde les systèmes choisis et le
  nom de préparation sous les yeux. Cliquer sur une étape ouvre son formulaire
  complet ; revenir à **Modifier** redonne la place au tableau.
- **Inclure**, le numéro de canal, **Label original** et **Label préparé** sont
  visibles côte à côte. **Détails** retrouve les métadonnées de référence et les
  choix Appliquer par paramètre. Les autres réglages restent dans le tableau.
- L’inspecteur affiche le canal sélectionné. Il permet de modifier le label,
  la couleur, l’icône et les paramètres détaillés du même canal. Les valeurs
  originales restent des références en lecture seule ; les choix Appliquer
  conservent leur rôle dans le transfert.
- Les thèmes clair et sombre suivent la direction graphique commune de la suite.
  Le bandeau répartit ses commandes sur deux rangées quand la fenêtre rétrécit,
  et le focus clavier est visible.

Les formats, raccourcis, PatchSets, sauvegardes et capacités propres à chaque
destination sont conservés. **Valider** reste un outil disponible à la demande :
aucune nouvelle obligation de validation n’est ajoutée avant l’export.
Les protections d’opération en cours et les confirmations de transfert restent
actives. La politique de licence et les limites d’activation Mac sont inchangées.

## English

- The **Import → Edit → Send** route keeps the selected systems and preparation
  name visible. Click a step to open its full form; return to **Edit** to give
  the table more space.
- **Include**, channel number, **Original label** and **Prepared label** sit
  together. **Details** restores reference metadata and per-parameter Apply
  choices. Other settings remain available in the table.
- The inspector follows the selected channel and edits that channel’s label,
  colour, icon and detailed parameters. Original values remain read-only
  references; Apply choices keep their existing transfer semantics.
- Light and dark themes follow the suite’s shared visual direction. The header
  puts its actions on a second row when needed, with visible keyboard focus.

Formats, shortcuts, PatchSets, backups and destination-specific capabilities are
preserved. **Validate** remains an optional tool; this version adds no validation
gate before export. Busy-state protections and transfer confirmations remain
active. Licensing policy and Mac activation limits are unchanged.


[Qualification Windows FR/EN](https://github.com/Mamat79/StageDesk/blob/v2027.1.9/QUALIFICATION-WINDOWS-2027.1.9.md). Windows x64 non signé / unsigned. Installation existante et données contrôlées ; aucune qualification matérielle physique. macOS reste / remains 2027.1.8: https://github.com/Mamat79/StageDesk/releases/tag/v2027.1.8. Les anciens paquets et tags sont conservés / previous packages and tags preserved.

Source : https://github.com/Mamat79/StageDesk/releases/tag/v2027.1.9

## v2027.1.8 · 2026-10-24 · unspecified · original

## Français

**StageDesk 2027.1.8 pour Windows x64** clarifie les deux parcours de la fenêtre de licence :

- pour essayer ou utiliser StageDesk gratuitement, y compris hors ligne, aucun code ni activation en ligne requis : choisir **Continuer avec StageDesk** ;
- le champ facultatif concerne un code de licence permanente acheté ou offert. Internet est nécessaire à son activation, pas à l’utilisation gratuite ; un échec de connexion rappelle cette possibilité.

La politique reste identique : trente jours sans attente, puis un rappel de cinq secondes au démarrage ; toutes les fonctions restent disponibles. Une licence valide supprime le rappel et l’attente. Prix, droits, clés et formats de licence sont inchangés.

Le paquet Windows a été contrôlé, installé et démarré avec le profil personnel existant. Les réglages et les 24 règles ont été conservés ; les valeurs de licence restent identiques hormis la date normale de dernière utilisation. Voir les vérifications et limites détaillées dans **QUALIFICATION-WINDOWS-2027.1.8.md** joint. Les quatre guides FR/EN sont joints avec leurs sommes SHA-256 ; **SHA256SUMS-2027.1.8-Windows.txt** couvre tous les livrables.

Les nouveaux paquets macOS 2027.1.8 sont disponibles ci-dessous ; les anciens paquets Mac 2027.1.7 sont conservés dans leur release.

## English

**StageDesk 2027.1.8 for Windows x64** separates free use from optional permanent-license activation. No code or online activation is required to try or use StageDesk for free, including offline: choose **Continue with StageDesk**. A purchased or complimentary permanent code is optional; Internet is needed to activate that code. A connection failure does not block free use.

The policy is unchanged: thirty days without a delay, followed by a five-second startup reminder while all features remain available. A valid licence removes reminder and wait. Pricing, rights, keys and licence formats are unchanged.

The Windows package was qualified, installed and started with the existing personal profile. Settings and all 24 replacement rules were retained; licence values stayed unchanged except the normal last-seen date. See the attached **QUALIFICATION-WINDOWS-2027.1.8.md** for actual checks and limits, and **SHA256SUMS-2027.1.8-Windows.txt** for all asset hashes. Four bilingual guides and their checksums are included.

The new macOS 2027.1.8 packages are available below; the previous Mac 2027.1.7 packages are preserved in their original release.


---

## macOS 2027.1.8 — ajouté le 25 octobre 2026 / added 25 October 2026

L'utilisation gratuite, y compris hors ligne, ne demande ni code ni activation en ligne : choisir Continuer avec StageDesk. Le rappel existant reste de cinq secondes après 30 jours. Cette version Mac ne permet pas une nouvelle activation permanente car ce parcours repose sur Windows DPAPI ; cette limite est présentée avant l'achat. Les prix et droits existants sont inchangés. Les quatre guides Mac sont publiés sous des noms distincts et correspondent aux PDF embarqués dans les deux applications.

Free use, including offline, requires no code or online activation: choose Continue with StageDesk. The existing reminder remains five seconds after 30 days. New permanent activation is unavailable in this Mac version because the activation path depends on Windows DPAPI; this limitation is stated before purchase. Existing prices and rights are unchanged. The four Mac-specific guides match the PDFs embedded in both applications and do not replace Windows guides.

### Mac downloads and guides

- [StageDesk-v2027.1.8-osx-arm64.dmg](https://github.com/Mamat79/StageDesk/releases/download/v2027.1.8/StageDesk-v2027.1.8-osx-arm64.dmg), 85973211 bytes, SHA-256 `aed5ea31369494567ef95b37d7124685b1bbef978a63377048df70592e27b4f2`.
- [StageDesk-v2027.1.8-osx-arm64.dmg.sha256](https://github.com/Mamat79/StageDesk/releases/download/v2027.1.8/StageDesk-v2027.1.8-osx-arm64.dmg.sha256), 100 bytes, SHA-256 `5b68a250e425adf935a73f63306949b5e6770b949b863d251d50e0b9524c5a8c`.
- [StageDesk-v2027.1.8-osx-x64.dmg](https://github.com/Mamat79/StageDesk/releases/download/v2027.1.8/StageDesk-v2027.1.8-osx-x64.dmg), 88117539 bytes, SHA-256 `76792e7e8a75fcce202ba98dbccd991e6ddc8d1d57a6b61ae38f289055f7d3af`.
- [StageDesk-v2027.1.8-osx-x64.dmg.sha256](https://github.com/Mamat79/StageDesk/releases/download/v2027.1.8/StageDesk-v2027.1.8-osx-x64.dmg.sha256), 98 bytes, SHA-256 `346531b7a417352c15a7dade5be2fcf0967e859d01e90559f0fe18219e500d68`.
- [StageDesk-Mac-Guide-Professionnel-FR.pdf](https://github.com/Mamat79/StageDesk/releases/download/v2027.1.8/StageDesk-Mac-Guide-Professionnel-FR.pdf), 456192 bytes, SHA-256 `2c3a3946a18e947b809e92bbe0fcff34ed830226293761a09993bedc5d5ba308`.
- [StageDesk-Mac-Professional-Guide-EN.pdf](https://github.com/Mamat79/StageDesk/releases/download/v2027.1.8/StageDesk-Mac-Professional-Guide-EN.pdf), 449635 bytes, SHA-256 `b9724607d4971160a7e5eaee4576eab82e5455a6b1547cc07791b18c896cf798`.
- [StageDesk-Mac-Demarrage-Rapide-FR.pdf](https://github.com/Mamat79/StageDesk/releases/download/v2027.1.8/StageDesk-Mac-Demarrage-Rapide-FR.pdf), 305538 bytes, SHA-256 `0bfb50e5a2ab71229d1dd291a039760431c67611ec8b09adb2251953729b29bb`.
- [StageDesk-Mac-Quick-Start-EN.pdf](https://github.com/Mamat79/StageDesk/releases/download/v2027.1.8/StageDesk-Mac-Quick-Start-EN.pdf), 304221 bytes, SHA-256 `39175ac75f9b7082d9972d32602abe7dbe6e38f025b9034a9f3d389744fc874a`.

### Mac checks and limits

2 173 tests réussis : 1 259 Core + 914 Desktop, aucun échec ou test ignoré. Deux applications versionnées 2027.1.8, 168 fichiers chacune, apphosts ARM/x64 contrôlés, runtime .NET 10.0.12 autonome et minimum déclaré macOS 14. Les quatre guides Mac ont 16 liaisons internes conformes dans les deux DMG ; les PDF Windows restent inchangés. Les guides professionnels font 27 pages par langue et les démarrages rapides quatre pages par langue.

The real ARM application ran from staging, not from a mounted DMG. Its 17 RenderTargetBitmap exports, including synthetic alert components, are not desktop screenshots or complete human visual acceptance and do not exercise real networks. Intel is cross-built and structurally verified only. Ad-hoc strict signing was checked on the runner; no Developer ID or notarization. No physical Intel or macOS 14 runtime matrix, real commercial activation, personal installation, console/phone/LAN/audio hardware qualification is claimed. The genuine earlier c255 failure is retained; this qualification and publication cover the corrected bcc839e source only.

All fourteen pre-existing Windows/documentation assets and the previous Mac 2027.1.7 release are preserved. Only the public README and Mac release metadata are updated; the public tag target and Windows source provenance are unchanged. Private QA and sources are not published.

Mac source `bcc839e80398b84c6754388d3a555c25a8f67fb4`, branch `clarte-essai-licences-mac-20261025`, workflow `stagedesk-macos-release`, Codemagic job `6adde5f4b9f87f17767e0a1d`.

Source : https://github.com/Mamat79/StageDesk/releases/tag/v2027.1.8

## v2027.1.7 · 2026-10-17 · unspecified · original

StageDesk 2027.1.7 — Windows et macOS

Apple Silicon et Intel : macOS 14 minimum, applications autonomes .NET 10.0.12. 2 158 tests Mac réussis. Le lancement ARM a été contrôlé dans le dossier de préparation, sans validation de l’application depuis le DMG monté. Dix-sept exports RenderTargetBitmap sont des images hors écran. Intel est vérifié par compilation croisée et inspection, sans exécution native Intel. Signature ad hoc, sans notarisation. Aucune installation ni mise à niveau personnelle Mac n’est validée.

Windows x64 : installeur standard par utilisateur et archive portable 2027.1.7, accompagnés de leurs sommes SHA-256. Le nouvel EXE Release a passé sa recette de démarrage et de fermeture normale dans un profil isolé : 17 rendus français/anglais, clair/sombre, six commandes de parcours et conservation des fichiers synthétiques. Les rendus ne constituent pas une recette visuelle humaine complète. Les essais matériels audio/console/réseau ne sont pas revendiqués. Les données, licences, projets et anciens téléchargements sont conservés ; aucune migration V2 automatique. Les paquets Windows et les deux architectures Mac disposent désormais de leurs paires versionnées dans cette release, qui devient Latest.

Échanges de projets : V1 reste le parcours par défaut. V2 exige une nouvelle copie locale explicite, sans migration automatique sur place. Les échanges V2 réseau/LIVE/AutoCAD ne sont pas pris en charge dans cette tranche. Conserver une copie V1 pour les applications anciennes.

Les vérifications automatisées, les lancements masqués et les inspections ne constituent pas une recette visuelle humaine complète ni une validation du matériel audio, MIDI, téléphone, projecteur, réseau ou AutoCAD. Aucun certificat Developer ID ni notarisation Apple n'est revendiqué.

Source : https://github.com/Mamat79/StageDesk/releases/tag/v2027.1.7

## v2027.1.6 · 2026-10-10 · unspecified · original

# StageDesk 2027.1.6 — maintenance

Livraison du 10 octobre 2026, qualifiée sur Windows x64 et macOS Apple Silicon.
Les paquets et leurs empreintes sont publiés ; l'installation sur chaque poste
reste une étape distincte.

## Français

- Les copies de récupération illisibles sont signalées avec leur emplacement
  et conservées. Un dossier de copies différées inaccessible n'empêche plus
  de proposer les copies lisibles. Les sauvegardes suivantes ne remplacent
  pas silencieusement une copie reconnue illisible.
- Migration vers .NET 10 LTS, runtime auto-contenu 10.0.12 : aucun SDK requis
  pour l'utilisateur des paquets distribués. Nouvelle candidate Mac : macOS 14
  ou ultérieur ; vérifier ce prérequis avant remplacement d'une version antérieure.
- Aucune nouvelle fonction de console, modification des formats de projets,
  contrats LIVE, droits/signatures de licence ou remise à zéro de l'essai.
  Le rappel de fin d'essai conserve ses 5 secondes ; une licence valide n'attend pas.
- Les essais logiciels ne constituent pas une validation sur console physique.
  Les limites matérielles, Intel natif, signature et notarisation restent celles
  des recettes documentées ; ne pas les déduire d'une compilation réussie.

## English

- Unreadable recovery copies are retained and reported with their location.
  An inaccessible deferred-copy directory no longer hides readable copies.
  Later autosaves do not silently replace a copy identified as unreadable.
- Migration to .NET 10 LTS, self-contained runtime 10.0.12. Distributed packages
  do not require a user-installed SDK. New Mac candidate requires macOS 14 or later.
- No new console feature or change to project formats, LIVE contracts, licence
  rights/signatures or trial lifetime. Expired-trial reminder stays at five seconds;
  valid licences retain zero wait.
- Software tests are not physical-console qualification. Native Intel execution,
  signing and notarization remain separate, explicitly recorded acceptance steps.

## Qualification et provenance / Qualification and provenance

Source produit : 96dcd0a11b5244f582c5b3a578ebc96c4148cf42, tag v2027.1.6.
Les paquets Windows qualifiés et les deux DMG proviennent de cette même source.
Le dépôt public conserve uniquement la distribution et la documentation.

Les DMG publics sont les fichiers du véritable job Codemagic tagué
6aca20edbe310044f98dfe89, et non ceux du build de branche privé. Tests de ce
job : 1153 Core et 866 Desktop, zéro échec ; lancement natif arm64 réussi,
17 exports FR/EN clair/sombre. Les cinq exports relus par l'atelier et les
douze restants relus avant publication couvrent les 17 fichiers, uniquement
dans les régions capturées. Les tests conditionnels Windows-only ne prouvent
pas les permissions Windows sur Mac.

Le job tagué reste en statut failed : seule l'étape de publication a échoué
à la lecture de la release existante, sans cause d'authentification précise
exposée. Le téléversement a été réparé avec l'accès GitHub opérationnel, sans
rebuild, sans nouveau tag, sans écrasement et sans transfert de secret. Les
24 assets publics et leurs 12 sidecars ont été contrôlés ; les quatre fichiers
Mac ont été retéléchargés anonymement et comparés aux artefacts de ce job.

- Apple Silicon : 85 922 985 octets, SHA-256
  `443df41e3599dda167064c9cee3a8fac0186408719afe1ec2f058b4b03807282`.
- Intel x64 : 88 103 833 octets, SHA-256
  `0637baf97964a691157a65d16b396bd3016559a225462dfe62c9c68e64f945f4`.
- Installateur Windows : SHA-256
  `e27f43e899a32fbf1e5ea82dc3d4a8e2e6438c424065243396ca43aaed20ba9a`.
- ZIP Windows : SHA-256
  `843e564bfd5f7743fb81f45e44badc77b4e159aec4377fa26e64052e3f611bee`.

Le seuil macOS 14+ de la recette privée est accepté par correspondance
historique documentée : Xcode 26.6 (17F113), image documentée macOS 26.5.1.
Ce recoupement n'est pas une mesure directe sw_vers du runner.

Limites : pas de mise à jour de profil Mac utilisateur, pas d'exécution native
Intel, pas de signature Developer ID/notarisation, pas d'activation physique ni
de nouvelle recette sur console réelle. Signature Mac d'intégrité ad hoc,
installateur Windows non signé. Le smoke lance le bundle de staging, pas
l'application depuis le DMG monté. Les exports visuels sont des rendus de
l'application, pas une recette réseau sur du matériel. Le contrôle de toutes
les vues défilantes et transitions DPI n'est pas déclaré effectué.

L'asset `RELEASE_NOTES_2027.1.6.md` et son checksum joints à la release sont
conservés sans écrasement comme instantané du staging initial. Le présent
document du dépôt et le texte de la release décrivent la livraison finale.
Aucune installation utilisateur ni mise à jour du site n'est déclarée par
ce reçu de publication.

Public Mac DMGs are the exact artifacts from the genuine tagged Codemagic
job above. Tests, both packages and the native arm64 smoke passed; the job's
overall failed status is retained because its release-read/upload step failed.
GitHub upload was repaired without rebuilding or overwriting. Native Intel,
Mac user-profile upgrade, Developer ID/notarization and physical-console or
activation qualification remain unperformed. macOS 14+ is required. The
attached release-notes asset is the immutable initial staging snapshot;
this repository document and the release body supersede its staging status.

Source : https://github.com/Mamat79/StageDesk/releases/tag/v2027.1.6

## v2027.1.5 · 2026-10-04 · unspecified · original

# StageDesk 2027.1.5 — qualification Windows/macOS / Windows/macOS qualification

## Français

Cette version réduit à 5 secondes le rappel au démarrage après les 30 jours
d'essai inchangés. Une licence valide conserve zéro attente. Le rappel ne bloque
aucune fonction après le décompte et n'interrompt jamais une session en cours.
Les projets, réglages et activations sont conservés.

Paquets Windows x64, macOS Apple Silicon (arm64) et macOS Intel (x64), avec
empreintes SHA-256. Ils proviennent du même commit source privé qualifié :
`562742c183e165f4f5a62f4c80a4080929573216`.
Le tag public désigne uniquement la documentation et la distribution sans source.

Vérifications Windows : 1153 tests du moteur, 856 tests Desktop, 68 contrats WPF,
et 27 tests ciblés de licence. Le test du dialogue attend effectivement environ
5 secondes dans les deux langues. Installation standard vérifiée sur Windows ;
les 166 fichiers du paquet concordent.

Vérifications Mac : build Codemagic `6ac2857b6c3f58a525bef88f` sur Mac mini M2,
1153 tests du moteur et 856 tests Desktop réussis. Les deux paquets et leurs
architectures sont vérifiés. Le démarrage natif Apple Silicon est contrôlé avec
17 captures automatisées FR/EN, clair/sombre. Les quatre notices StageDesk
extraites indépendamment de chaque DMG concordent avec les notices Windows.

### Limites de qualification

- Pas d'exécution native ni de recette d'installation sur Mac Intel.
- Pas de recette native Mac dédiée au décompte après expiration de l'essai ;
  la validation Mac couvre les tests automatisés partagés et le démarrage arm64.
- Pas de signature Developer ID ni de notarisation Apple revendiquées.
- Les captures automatisées ne sont pas une recette manuelle en exploitation.
  Huit images d'alertes utilisent des composants synthétiques, pas des alertes
  d'un réseau réel.
- Aucun nouveau test sur console physique ni aucune recette terrain.
  Le comportement et les limites Lawo, CL/QL et des autres connecteurs de
  la version 2027.1.4 restent inchangés.

Les notices, licences et anciennes releases sont conservées. Les fichiers de
récupération ne sont pas supprimés par le remplacement du programme.

## English

This release reduces the startup reminder to 5 seconds after the unchanged
30-day trial. Valid licences retain zero wait. The countdown never disables
features afterwards or interrupts an active session. Projects, settings and
activations are preserved.

Windows x64, macOS Apple Silicon (arm64) and macOS Intel (x64) packages include
SHA-256 checksums. All are built from the same qualified private source commit:
`562742c183e165f4f5a62f4c80a4080929573216`.
The public tag identifies only the source-free documentation/distribution.

Windows checks: 1153 Core tests, 856 Desktop tests, 68 WPF contracts and 27
targeted licensing tests passed. The dialog test actually awaits approximately
five seconds in both languages. The standard Windows installation was verified
with all 166 package files matching.

Mac checks: Codemagic build `6ac2857b6c3f58a525bef88f` on a Mac mini M2 passed
1153 Core and 856 Desktop tests. Both packages and their architectures were
verified. Native Apple Silicon startup was checked with 17 automated captures,
FR/EN and light/dark. All four StageDesk manuals independently extracted from
each DMG match the Windows manuals.

### Qualification limits

- No native execution or installation acceptance on an Intel Mac.
- No dedicated native Mac acceptance of the expired-trial countdown; Mac
  evidence covers shared automated tests and native arm64 startup.
- No Developer ID signing or Apple notarization is claimed.
- Automated captures are not manual production acceptance. Eight alert images
  exercise synthetic components, not real network alerts.
- No new physical-console testing or field acceptance. Lawo, CL/QL and other
  connector behavior and qualification limits from 2027.1.4 remain unchanged.

Manuals, licences and earlier releases are retained. Program replacement does
not delete recovery copies.

Source : https://github.com/Mamat79/StageDesk/releases/tag/v2027.1.5

## v2027.1.4 · 2026-10-03 · unspecified · original

# StageDesk 2027.1.4

## Français

Cette version ajoute les échanges de labels Lawo dans StageDesk, sur fichiers
natifs et, pour les profils modernes testés, directement sur le réseau local.

- Productions `.lpn` : import de Current ou d'un snapshot, transfert des labels
  vers un état existant, ou création d'un snapshot par duplication.
- Profils testés : mc²66 MKII sous mxGUI 5.14.2.6 ; mc²36 MKII 32 faders,
  mc²56 MKIII et mc²96 sous mxGUI 12.4.0.0.
- Nouvelle production depuis votre seed natif privé. Les données héritées sont
  conservées : ce n'est pas un modèle usine vierge ni une conversion entre
  générations. Aucun projet personnel n'est distribué.
- Ember+ moderne : IPv4 manuelle ou détection volontaire sur l'interface
  choisie, port configuré explicitement, identification typée du produit et du
  firmware, puis lecture et envoi des labels Current.
- Identités DSP stables, sans correspondance fondée sur l'ordre des faders.
  Le nom court moderne est conservé lors de l'envoi depuis le tableau.
- Prélecture, confirmation et sauvegarde avant envoi ; nouvelle lecture côté
  fournisseur puis contrôle indépendant avant annonce de réussite. Un échec
  ou une annulation n'entraîne aucune nouvelle tentative automatique.
- Labels uniquement : aucun gain, mute, fader, routage, couleur, icône, rappel
  ou mémorisation de snapshot n'est envoyé par le connecteur Lawo.
- Le profil ancien 5.14 reste limité aux fichiers. Les révisions inconnues,
  protections non qualifiées et miroirs legacy incomplets sont refusés.

Les productions ont été chargées, sauvegardées et relues dans mxGUI ; les
échanges Ember+ ont été vérifiés sur des simulateurs isolés. Ces preuves ne
constituent pas une qualification sur console physique. Le nombre de
structures DSP stockées ne prouve pas les capacités ou licences du matériel.
Consultez le [complément Lawo](https://github.com/Mamat79/StageDesk/releases/download/v2027.1.4/LAWO_NATIVE_AND_NETWORK.md) pour les limites de
noms, les sauvegardes et la procédure de préparation hors antenne.

La génération commerciale v2027, les licences et les corrections 2027.1.3
restent conservées. Les guides PDF existants sont accompagnés du complément
Lawo bilingue. Windows x64, macOS Apple Silicon et Intel utilisent le même
connecteur ; l'exécution native Mac Intel et la notarisation Apple ne sont pas
revendiquées.

## English

This version adds Lawo label exchange in StageDesk through native files and,
for the tested modern profiles, directly over the local network.

- `.lpn` productions: import Current or a snapshot, transfer labels to an
  existing state, or create a snapshot by duplication.
- Tested profiles: mc²66 MKII with mxGUI 5.14.2.6; mc²36 MKII 32 faders,
  mc²56 MKIII and mc²96 with mxGUI 12.4.0.0.
- New production from your private native seed. Inherited data are retained;
  this is not a blank factory template or cross-generation conversion. No
  personal production is distributed.
- Modern Ember+: manual IPv4 or explicit discovery on the selected interface,
  an explicitly configured port, typed product/firmware identification, then
  Current-label read and transfer.
- Stable DSP identities, never fader-order matching. Modern short names are
  preserved when sending from the StageDesk table.
- Safety read, confirmation and backup before sending; fresh provider values
  and an independent readback are required before reporting success. Failure
  or cancellation never triggers an automatic retry.
- Labels only: the Lawo connector sends no gain, mute, fader, routing, colour,
  icon, snapshot recall or snapshot-store commands.
- The legacy 5.14 profile remains file-only. Unknown revisions, unqualified
  protections and incomplete legacy mirrors are refused.

Productions were loaded, saved and reread in mxGUI, and Ember+ transfers were
verified on isolated simulators. This is not physical-console qualification.
Stored DSP structures do not prove hardware capacity or licences. Read the
[Lawo supplement](https://github.com/Mamat79/StageDesk/releases/download/v2027.1.4/LAWO_NATIVE_AND_NETWORK.md) for naming limits, backups and
off-air preparation guidance.

The v2027 commercial generation, licensing and 2027.1.3 fixes are retained.
Existing PDF guides are accompanied by the bilingual Lawo supplement. Windows
x64, macOS Apple Silicon and Intel use the same connector; native Mac Intel
execution and Apple notarisation are not claimed.

Source : https://github.com/Mamat79/StageDesk/releases/tag/v2027.1.4

## v2027.1.3 · 2026-10-02 · unspecified · original

## Français

### StageDesk 2027.1.3
- Préserve l'origine et les révisions StageFlow LIVE lors des sauvegardes, réouvertures et exports.
- Protège les modifications effectuées pendant un export ou un transfert vers StageFlow.
- Améliore la restauration des copies de récupération, leur sélection et leur conservation entre projets.
- Demande de traiter les modifications non enregistrées avant une importation ou un changement de contexte.
- Conserve les alertes du projet lors du redémarrage de son suivi et précise les groupes et la portée des marques de lecture.
- Sépare l'état du fichier, le transport LIVE, la révision adoptée et les capacités d'exécution, sans assimilation à une configuration matérielle active.
- Conserve les sélecteurs compacts Source/Destination et précise les champs transférables, les capacités et les exclusions des profils.
- Corrige la disposition du parcours fichier dans les fenêtres compactes : les cartes Source / Table / Destination défilent si nécessaire pour garder la grille de patch visible, sans supprimer de commandes ni modifier le header compact.
- Harmonise les préférences, l'aide et les informations À propos. Les diagnostics restent volontaires et limités aux informations assainies.

Cette version comprend l'installateur et l'archive Windows x64, ainsi que les images disque macOS Apple Silicon et Intel. Chaque téléchargement est accompagné de son fichier SHA-256.

Aucune reconnexion LIVE ni connexion à une console n'est déclenchée automatiquement. La génération commerciale v2027 et les contrats de licence restent inchangés. Les notices PDF existantes sont conservées. La préparation logicielle ne remplace pas la vérification du système audio et des équipements réels.

## English

### StageDesk 2027.1.3
- Preserves StageFlow LIVE origin and revisions when saving, reopening and exporting.
- Protects edits made while an export or StageFlow transfer is in progress.
- Improves recovery-copy selection, restoration and retention across projects.
- Prompts users to handle unsaved edits before importing or changing context.
- Retains project alerts when monitoring restarts and clarifies groups and the scope of read markers.
- Separates file state, LIVE transport, adopted revision and execution capabilities without implying that hardware is active.
- Preserves compact Source/Destination selectors and clarifies transferable fields, profile capabilities and exclusions.
- Fixes the file-workflow layout in compact windows: the Source / Table / Destination cards scroll when needed to keep the patch grid visible, without removing commands or changing the compact header.
- Aligns preferences, help and About information. Diagnostics remain voluntary and limited to sanitized information.

This version includes the Windows x64 installer and archive, plus macOS Apple Silicon and Intel disk images. Each download includes its SHA-256 checksum file.

No LIVE reconnection or console connection is triggered automatically. The v2027 commercial generation and licensing contracts remain unchanged. Existing PDF guides are retained. Software preparation does not replace checking the actual audio system and hardware.

## SHA-256

```text
StageDesk-Setup-v2027.1.3.exe
  a14ac8a5742dc80e50ece0b2bec7b43b2065ff84b1fda1353f6a36768fa593f4
StageDesk-v2027.1.3-win-x64.zip
  6d10f3f52ebcb6f97e7e96d98c569e9bebd468d98ef79e5e2c6c53ff751405e4
StageDesk-v2027.1.3-osx-arm64.dmg
  7aa021804d985cb7c4cdc4a12652a8b7e19199adacabac5aa6b2c0f12c5e12f1
StageDesk-v2027.1.3-osx-x64.dmg
  5478d997f5c3000de1343c86b2885ae4c1f13dffdbe0fc4705b00e176ca6200b
```

Source : https://github.com/Mamat79/StageDesk/releases/tag/v2027.1.3

## v2027.1.2 · 2026-09-24 · unspecified · original

# StageDesk 2027.1.2

## Français

- Corrige l’export vers Yamaha CL/QL lorsqu’un label raccourci se terminait par un espace, notamment « Guitare jardin » au canal 15.
- Normalise les espaces de fin avant l’écriture afin d’éviter les fausses erreurs de relecture sur les consoles utilisant des champs de labels de longueur fixe.
- Vérifie le correctif sur les modèles CL3 et CL5 et protège tous les profils de destination acceptant des labels.

## English

- Fixes Yamaha CL/QL export when a shortened label ended with a space, including “Guitare jardin” on channel 15.
- Normalizes trailing whitespace before writing to prevent false readback errors on consoles using fixed-width label fields.
- Verifies the fix with CL3 and CL5 and protects every destination profile that accepts labels.

---

## Complément UX20261001 — Français

La version technique reste 2027.1.2. Ce complément conserve les correctifs décrits ci-dessus.

- Centralise dans Outils > Préférences la langue, le thème, le suivi du projet StageFlow local, la réception des alertes et la proposition de récupération au démarrage. Appliquer enregistre les choix ; Annuler conserve les réglages précédents.
- Ajoute Fichier > Projets récents : jusqu'à 15 raccourcis, du plus récent au plus ancien, pour les projets StageDesk et StageFlow locaux. Retirer une entrée ou effacer la liste conserve les fichiers. Un chemin retrouvé remplace l'ancien après ouverture réussie ; les modifications non enregistrées restent protégées.
- Permet de masquer la proposition de récupération au démarrage et de la réactiver dans Préférences. Les copies automatiques continuent d'être enregistrées et restent accessibles dans Fichier > Copies de récupération. Restaurer ouvre un projet autonome non enregistré sans remplacer le fichier d'origine.
- Protège les préférences et l'historique contre le remplacement d'un fichier invalide, verrouillé, inaccessible ou modifié depuis son chargement. En cas de refus StageFlow, le programme tente de rétablir les réglages locaux et signale un éventuel échec de rétablissement.
- Propose Nouveau projet / Nouveau Snap pour les nouvelles créations, avec des noms modifiables ; les noms des projets existants restent conservés.
- Conserve le protocole StageFlow 1.0 avec des champs de provenance facultatifs compatibles. Réappliquer le même choix de réception ne renvoie pas de commande de réception ni de nouvel acquittement. Aucune reconnexion LIVE automatique n'est ajoutée.

### Validation et limites du complément

Le rapport d'intégration existant consigne 351 tests ciblés réussis : 231 Desktop et 120 Core. Ces résultats portent sur les tests logiciels et les fixtures ; ils ne constituent pas une suite complète ni une nouvelle recette matérielle. Les mentions CL3/CL5 du texte historique concernent les contrôles logiciels sur fichiers et modèles, pas une validation sur consoles physiques.

Les sources documentaires FR/EN ont été enrichies ; aucun PDF approuvé n'a été régénéré pour ce complément. Aucune nouvelle recette native macOS, Intel ou console physique n'est revendiquée ici. Le stockage local et la commande HTTP StageFlow ne forment pas une transaction distribuée atomique ; une réponse perdue après application côté hôte peut laisser un état ambigu. Ce scénario n'a pas été validé de bout en bout.

## UX20261001 addendum — English

The technical version remains 2027.1.2. This addendum preserves the fixes described above.

- Centralizes language, theme, local StageFlow project following, alert reception and the startup recovery offer in Tools > Settings. Apply saves the choices; Cancel preserves the previous settings.
- Adds File > Recent projects: up to 15 shortcuts, newest first, for local StageDesk and StageFlow projects. Removing an entry or clearing the list preserves project files. Relocation replaces the old path only after successful opening; unsaved changes remain protected.
- Allows the startup recovery offer to be hidden and re-enabled in Settings. Automatic copies continue to be saved and remain available from File > Recovery copies. Restoring opens an unsaved standalone project without replacing the original file.
- Protects settings and history against overwriting an invalid, locked, inaccessible or externally changed settings file. After a StageFlow refusal, the application attempts to restore local settings and reports any restoration failure.
- Proposes editable New project / New Snap names for new creations while preserving existing project names.
- Retains StageFlow protocol 1.0 with compatible optional provenance fields. Reapplying the same reception choice sends no repeated reception command or new acknowledgement. No automatic LIVE reconnection is added.

### Addendum validation and limitations

The existing integration report records 351 passing targeted tests: 231 Desktop and 120 Core. These are software tests and fixtures, not the full test suite or new hardware acceptance. The historical CL3/CL5 statements refer to software checks on files and models, not acceptance on physical consoles.

FR/EN documentation sources were updated; no approved PDF was regenerated for this addendum. No new native macOS, Intel or physical-console acceptance is claimed here. Local storage and the StageFlow HTTP command do not form an atomic distributed transaction; a response lost after host-side application may leave an ambiguous state. That scenario has not been validated end to end.

## Publication du 1 octobre 2026 / Published October 1, 2026

Français : le complément UX20261001 est livré pour Windows x64, macOS Apple Silicon arm64 et macOS Intel x64, sans changement de version. Les fichiers Windows corrigés déjà publiés restent strictement identiques. Le build privé Codemagic 6abe346270ff73d8f20ca0f9, issu du commit 8212671ba6c0747f85c0f70a3212a2e065c18d82, a réussi les suites Core (1083 tests) et Desktop (805 tests). Dix-huit preuves JSON confirment l'acceptation des racines de fixtures temporaires canoniques par le guard d'isolation inchangé, notamment la résolution de /var vers /private/var. Le smoke automatisé Apple Silicon a réussi et produit 17 captures ; ces captures n'ont pas été revues manuellement pour cette livraison. Les contrôles logiciels des six commandes sur fixtures ont conservé leurs fichiers, selon les preuves du runner.

English: UX20261001 is delivered for Windows x64, macOS Apple Silicon arm64 and macOS Intel x64 without changing the version. The corrected Windows files already published remain byte-identical. Private Codemagic build 6abe346270ff73d8f20ca0f9, from commit 8212671ba6c0747f85c0f70a3212a2e065c18d82, passed the Core (1083 tests) and Desktop (805 tests) suites. Eighteen JSON records confirm that canonical temporary fixture roots pass the unchanged isolation guard, including resolution of /var to /private/var. The automated Apple Silicon smoke passed and produced 17 screenshots; those screenshots were not manually reviewed for this delivery. Software checks of the six fixture commands preserved their files according to runner evidence.

Limites / Limitations: ces résultats automatisés ne constituent pas une qualification physique ou visuelle, une recette native sur Mac Intel, un essai audio, une signature Developer ID ou une notarisation Apple. Aucun de ces résultats n'est revendiqué. Les guides PDF approuvés sont conservés et n'ont pas été régénérés. / These automated results do not establish physical or visual acceptance, native Mac Intel runtime acceptance, audio testing, Developer ID signing or Apple notarization. None of those outcomes is claimed. Approved PDF guides are preserved and were not regenerated.

Source : https://github.com/Mamat79/StageDesk/releases/tag/v2027.1.2

## v2027.1.1 · 2026-09-24 · unspecified · original

# StageDesk 2027.1.1

## Français

- Les choix de machine source et de destination sont maintenant accessibles directement dans le bandeau compact.
- Le panneau détaillé conserve les choix de modèle, de mode et les réglages propres aux formats et consoles.
- L'espace du patch reste prioritaire lorsque les panneaux de détails sont repliés.

## English

- Source and destination machine selectors are now available directly in the compact route bar.
- The expanded details retain model, mode, and format- or console-specific settings.
- The patch remains the primary workspace when detail panels are collapsed.

Source : https://github.com/Mamat79/StageDesk/releases/tag/v2027.1.1

## v2027.1.0 · 2026-09-19 · unspecified · original

# StageDesk 2027.1.0 — notes de version / release notes

## Français

- StageDesk protège désormais automatiquement les modifications non
  enregistrées dans une copie de récupération atomique et indépendante du
  projet d’origine. Au lancement suivant, cette copie peut être restaurée comme
  projet autonome, supprimée explicitement ou conservée en quittant.
- Le centre Connexion StageFlow se réorganise sur une seule colonne dans les
  petites fenêtres, conserve le défilement et reste utilisable jusqu’à
  640 x 360 DIP sans réduire les textes.
- Le rappel de licence suit le nouveau contrat commun : pendant l’essai de
  30 jours il est refermable immédiatement ; après l’essai, il affiche un
  décompte monotone de 60 secondes au démarrage uniquement, puis StageDesk
  reste entièrement utilisable. Une activation valide supprime immédiatement
  le rappel et l’attente.
- Les licences existantes, reçus hors ligne, projets, réglages et données LIVE
  sont préservés. Aucune attente n’est ajoutée pendant une session ou lors d’un
  changement de projet.

## English

- StageDesk now protects unsaved changes automatically in an atomic recovery
  copy that is independent from the original project. On the next launch, this
  copy can be restored as a standalone project, explicitly deleted, or kept by
  quitting.
- The StageFlow connection center reflows to one column in small windows,
  retains scrolling, and remains usable down to 640 x 360 DIP without reducing
  text sizes.
- The license reminder follows the new shared contract: during the 30-day trial
  it can be closed immediately; after the trial, it shows a monotonic 60-second
  countdown at startup only, then StageDesk remains fully usable. A valid
  activation immediately removes both the reminder and the delay.
- Existing licenses, offline receipts, projects, settings and LIVE data are
  preserved. No delay is added during a session or when switching projects.

Windows and macOS packages require their respective final acceptance before
publication. Network workflows remain voluntary and never trigger a console or
DAW transfer implicitly.

Source : https://github.com/Mamat79/StageDesk/releases/tag/v2027.1.0

## v2027.0.7 · 2026-09-09 · unspecified · original

# StageDesk 2027.0.7 - Connexions réseau / Console networking

## Français

- Connexion LAN directe : IP/hôte manuel, port configurable et détection volontaire
  sur l'interface choisie. Aucun scan ni reconnexion automatique.
- Lecture de Current et envoi des champs cochés pour Yamaha DM7, RIVAGE PM,
  CL/QL, TF, DM3, Allen & Heath dLive/Avantis, Behringer X32/Midas M32 et WING.
- Canal MIDI A&H configurable ; réponses MIDI temps réel intercalées tolérées.
- X32/M32 : liste des scènes, import après rappel explicite confirmé, mémorisation
  de tout Current dans un emplacement vide revérifié. Aucun écrasement volontaire
  d'un slot occupé ni répétition automatique d'un rappel/stockage incertain.
- Sauvegarde des champs relus en `.smt` + SHA-256 avant envoi ou rappel de scène ;
  Simulation sans socket, annulation et arrêt au premier échec de vérification.
- Paramètres et limites propres à chaque famille, y compris préservation de
  l'apparence visible WING lors du détachement du lien cosmétique `clink`.
- Panneaux réseau utilisables sur petit et grand écran, en français/anglais,
  clair/sombre ; notices professionnelles et démarrages rapides actualisés.

**Limites importantes :** les tests utilisent de vraies sockets TCP/UDP locales,
pas des consoles physiques. La recette matérielle hors antenne reste à faire.
A&H ne relit que labels/couleurs ; les autres champs acceptés sont envoyés sans
relecture. Les transferts ne sont pas atomiques : aucun autre contrôleur ne doit
modifier les mêmes paramètres ou mémoriser dans le même slot en parallèle.
La sauvegarde StageDesk n'est pas un show complet ni un rollback.
Un rappel X32/M32 peut changer tout le mix et laisse la console dans l'état rappelé.
Les scènes sauvegardées des autres familles passent par leurs fichiers natifs.

Voir les [procédures réseau détaillées](https://github.com/Mamat79/StageDesk/blob/main/docs/NETWORK_CONSOLES.md) et les guides PDF.
Les projets, activations, identifiants et formats historiques restent compatibles.

## English

- Direct LAN connection with manual IP/host, configurable port and explicit
  discovery on the chosen interface. No automatic scanning or reconnection.
- Current import and checked-field sending for Yamaha DM7, RIVAGE PM, CL/QL,
  TF, DM3, Allen & Heath dLive/Avantis, Behringer X32/Midas M32 and WING.
- Configurable A&H base MIDI channel and interleaved real-time MIDI handling.
- X32/M32 scene listing, separately confirmed recall/import and storage of the
  entire Current mix into a freshly checked empty slot. Occupied slots refused;
  uncertain recall/store commands are never retried automatically.
- Readable-field `.smt` + SHA-256 backup before sending or recalling; zero-socket
  Simulation, cancellation and stop on the first verification failure.
- Family-specific limits, WING linked-appearance preservation, responsive network
  panels and updated French/English professional and quick-start PDF guides.

**Limits:** real local TCP/UDP socket tests are not physical console qualification.
Off-air hardware validation remains required. A&H reads back labels/colours only;
other supported writes are sent without readback. Transfers are non-atomic:
avoid concurrent controllers editing the same fields or storing into the same
slot. Backups are not full shows or automatic rollback. X32/M32 recall may change
the entire mix and leaves the console in that state. Other saved scenes use
native files. See the [network procedures](https://github.com/Mamat79/StageDesk/blob/main/docs/NETWORK_CONSOLES.md).

macOS DMGs use ad-hoc integrity signing, without Apple Developer ID/notarization.
The native Apple Silicon smoke test does not qualify execution on Intel hardware.

Source : https://github.com/Mamat79/StageDesk/releases/tag/v2027.0.7

## v2027.0.6 · 2026-09-07 · unspecified · original

# StageDesk v2027

Version Windows : 2027.0.6.

## Français

- Les tableaux indiquent désormais clairement les cellules modifiables et les
  champs en lecture seule, sans changer les droits ni les règles métier.
- Les colonnes dotées d'un éditeur intégré (libellé, couleur et icône) sont
  correctement signalées comme modifiables.
- Les contrastes des actions, états et textes secondaires ont été renforcés en
  thèmes clair et sombre, en français comme en anglais.
- Les alertes LIVE locales de StageFlow sont lues séparément de la connexion au
  projet : elles restent disponibles sur le même ordinateur même sans session
  réseau jointe.
- L'acquittement est local à chaque destinataire. Mettre la réception locale en
  pause ou suspendre l'émission globale écarte le retard accumulé au lieu de le
  rejouer lors de la reprise.
- Les fichiers LIVE sont contrôlés avant lecture (session, projet, schéma,
  taille et cohérence) et ne modifient pas le document du projet.

Les identifiants nécessaires à la compatibilité restent inchangés : projets
`.smt` et `.smtshow`, domaine `smt/smt.json`, identifiant d'application, alias
de mise à jour et canal historique. Le nom public reste exclusivement
**StageDesk**. Les profils, licences et données utilisateur existants sont
conservés.

Cette livraison ne modifie ni ne republie les artefacts macOS.

[Télécharger pour votre système](https://www.silemio.com/logiciels/stagedesk)

## English

- Tables now clearly distinguish editable cells from read-only fields without
  changing permissions or business rules.
- Columns with embedded editors (label, colour and icon) are correctly marked
  as editable.
- Action, status and secondary-text contrast has been strengthened in light and
  dark themes, in both French and English.
- Local StageFlow LIVE alerts are read independently from project connection:
  they remain available on the same computer without a joined network session.
- Acknowledgement is local to each recipient. Pausing local reception or global
  emission discards accumulated backlog instead of replaying it after resume.
- LIVE files are checked before use (session, project, schema, size and
  consistency) and never modify the project document.

Compatibility identifiers remain unchanged: `.smt` and `.smtshow` projects,
the `smt/smt.json` domain, application identifier, update alias and historical
channel. The public product name remains exclusively **StageDesk**. Existing
profiles, licences and user data are preserved.

This release neither changes nor republishes macOS assets.

[Download for your system](https://www.silemio.com/en/software/stagedesk)

Source : https://github.com/Mamat79/StageDesk/releases/tag/v2027.0.6

## v2027.0.5 · 2026-09-07 · unspecified · original

Version macOS uniquement, compilée sur Codemagic après validation non publique.

- Apple Silicon (arm64) et Intel (x64)
- DMG et fichiers SHA-256 publiés sans remplacer d’asset existant
- Pipeline Windows inchangé ; la release Windows actuelle reste Latest
- Cette version n’est pas encore signée Developer ID ni notariée

Source : https://github.com/Mamat79/StageDesk/releases/tag/v2027.0.5

## v2027.0.4 · 2026-09-06 · unspecified · original

# StageDesk v2027

Version Windows : 2027.0.4.

## Français

- L'aller-retour StageDesk / StageFlow conserve les champs inconnus du patch,
  les identifiants et les données des autres modules. « Enregistrer sous » copie
  les domaines, ressources et classeurs liés du projet local ; les sessions LIVE
  temporaires ne sont pas recopiées. Les conflits restent signalés.
- Le bouton « Guide » ouvre la notice StageDesk dans la langue choisie.
  Le guide commun reste accessible par « Guide de la suite » dans Aide.
- La notice professionnelle FR/EN détaille les compatibilités et leurs limites,
  l'échange StageFlow, le modèle Excel de canaux et le classeur de groupes V3.
  « Valeurs spécifiques au groupe » remplace le terme ambigu « Surcharge » ;
  les indications Balances / Soundcheck du planning restent distinctes.
- Le centre « Connexion StageFlow » reprend maintenant l'organisation commune
  de la suite : projet courant, projet local autonome, session StageFlow LIVE et
  accès à l'intégration mobile StageDesk depuis un même écran non bloquant.
- La découverte distingue clairement les sessions du même PC et du réseau
  local. Le projet et l'ordinateur hôte restent lisibles ; l'adresse technique
  est rangée dans un détail secondaire.
- Le volet « Télécommande StageDesk » décrit les commandes réellement relayées
  par StageFlow. Le QR code et le portail mobile sont créés et hébergés par
  StageFlow ; StageDesk ne prétend pas démarrer un serveur QR propre.
- L'entrée d'en-tête reste toujours nommée « Connexion StageFlow » et affiche
  son état sur une seconde ligne, y compris le projet rejoint.
- Le nom public est désormais **StageDesk** partout dans les documents livrés,
  les exemples, la page d’achat et les métadonnées publiques.
- L’ancien sous-titre n’est plus affiché comme une marque active.
- Un contrôle automatisé empêche son retour dans les surfaces publiques et
  vérifie que l’abréviation historique n’est pas employée comme nom de produit.
- La page d’achat StageDesk a été redéployée avec le nom public unique.

Les identifiants nécessaires à la compatibilité restent inchangés : projets
`.smt` et `.smtshow`, domaine `smt/smt.json`, codes de licence, identifiant
d’application, alias de mise à jour et canal historique. Les profils, licences
et données utilisateur existants restent conservés.

La version publique macOS reste 2027.0.2 pour Intel et Apple Silicon jusqu’à
une future compilation et recette natives.

[Télécharger pour votre système](https://www.silemio.com/logiciels/stagedesk)

## English

- StageDesk / StageFlow round trips preserve unknown patch fields, identities
  and other modules' data. Save As copies local project domains, resources and
  linked workbooks; temporary LIVE sessions are not copied. Conflicts remain
  explicit.
- The Guide button opens the StageDesk manual in the selected language.
  The common guide stays under Suite guide in Help.
- The FR/EN professional manual details compatibility and limits, StageFlow
  exchange, the channel Excel template and the V3 group workbook.
  Group-specific values and Soundcheck scheduling information are clearly
  distinguished.
- The “StageFlow connection” center now follows the suite-wide layout: current
  project, standalone local project, StageFlow LIVE session, and access to the
  StageDesk mobile integration from one non-blocking screen.
- Discovery clearly distinguishes sessions on the same computer and on the
  local network. The project and host computer remain readable, while the
  technical address is moved to secondary details.
- The “StageDesk remote control” pane documents only the commands actually
  relayed by StageFlow. The QR code and mobile portal are created and hosted by
  StageFlow; StageDesk does not claim to start its own QR server.
- The header entry remains consistently named “StageFlow connection” and shows
  its state on a second line, including the joined project.
- The public product name is now **StageDesk** throughout bundled documents,
  examples, the purchase page and public metadata.
- The former subtitle is no longer presented as an active brand.
- An automated contract prevents its return on public surfaces and ensures the
  historical abbreviation is not used as the product name.
- The StageDesk purchase page has been redeployed with the single public name.

Compatibility identifiers remain unchanged: `.smt` and `.smtshow` projects,
the `smt/smt.json` domain, license codes, application identifier, update alias
and historical channel. Existing profiles, licences and user data are preserved.

The public macOS version remains 2027.0.2 for Intel and Apple Silicon until a
future native build and acceptance.

[Download for your system](https://www.silemio.com/en/software/stagedesk)

Source : https://github.com/Mamat79/StageDesk/releases/tag/v2027.0.4

## v2027.0.3 · 2026-09-06 · unspecified · original

# StageDesk v2027

Version Windows : 2027.0.3.

## Français

- Le bandeau StageDesk reprend le langage visuel commun SiLeMI/O 2027 :
  dimensions cohérentes, commandes accessibles, focus clavier visible et
  pictogrammes vectoriels communs.
- Le thème courant reste affiché et le bouton propose maintenant un choix
  explicite entre Clair et Sombre. La langue, le Guide de la suite et l'Aide
  StageDesk conservent des destinations distinctes et des libellés accessibles.
- La connexion StageFlow utilise un point d'entrée unique et une fenêtre
  centrée qui ne force plus l'agrandissement maximal de l'espace de travail.
- Le bandeau distingue le nombre d'alertes non acquittées, la réception locale
  désactivée et l'émission suspendue par l'hôte. Ces états ne déclenchent aucune
  connexion, synchronisation ou action audio implicite.
- Les noms longs de projets restent consultables sans être silencieusement
  tronqués.
- Avant un export, un aperçu en lecture seule résume les canaux transférables,
  les lignes exclues, les canaux hors capacité et les types de paramètres non
  pris en charge. Il décrit les capacités connues sans prétendre compter des
  conversions avant leur exécution.
- Les guides communs SiLeMI/O 2027.2 en français et en anglais sont inclus avec
  leur manifeste approuvé.

Les projets, formats, réglages, préférences, activations, licences et
connecteurs existants restent compatibles. Ce correctif n'ajoute aucune preuve
de fonctionnement d'une console, d'un réseau de spectacle ou d'un autre
matériel physique.

La version publique macOS reste 2027.0.2 pour Intel et Apple Silicon jusqu'à
une future compilation et recette natives. Ces DMG utilisent une signature ad
hoc, sans Developer ID ni notarisation Apple.

[Télécharger pour votre système](https://www.silemio.com/logiciels/stagedesk)

## English

- The StageDesk header now follows the shared SiLeMI/O 2027 visual language,
  with consistent dimensions, accessible commands, visible keyboard focus and
  shared vector glyphs.
- The current theme remains visible and the button now provides an explicit
  Light or Dark choice. Language, Suite Guide and StageDesk Help keep distinct
  destinations and accessible labels.
- StageFlow connection uses a single entry point and a centred window that no
  longer forces a maximised workspace.
- The header distinguishes the unacknowledged alert count, local reception
  being disabled and alert emission being paused by the host. These states do
  not implicitly start a connection, synchronisation or audio action.
- Long project names remain available instead of being silently truncated.
- Before export, a read-only preview summarises transferable channels, excluded
  rows, channels beyond destination capacity and unsupported parameter types.
  It describes known capabilities without claiming conversion counts before
  the export has run.
- The approved French and English SiLeMI/O 2027.2 suite guides and their
  manifest are included.

Existing projects, formats, settings, preferences, activations, licences and
connectors remain compatible. This fix adds no evidence of operation with a
physical console, show network or other hardware.

The public macOS version remains 2027.0.2 for Intel and Apple Silicon until a
future native build and acceptance. Those DMGs use ad-hoc signing without an
Apple Developer ID or notarisation.

[Download for your system](https://www.silemio.com/en/software/stagedesk)

Source : https://github.com/Mamat79/StageDesk/releases/tag/v2027.0.3

## v2027.0.2 · 2026-09-05 · unspecified · original

# StageDesk v2027

Version 2027.0.2 - Windows x64, macOS Intel et Apple Silicon.

## Français

- Le simple affichage du tableau conserve les couleurs et les icônes, y compris
  les valeurs personnalisées. Un défaut de sélection pouvait auparavant les
  vider lors de la création visuelle des cellules.
- Les commandes PatchSet partagent une barre compacte : même sur une petite
  fenêtre, les premières lignes restent visibles et le tableau peut s'agrandir.
- La recherche de mises à jour trouve la version stable la plus récente adaptée
  à Windows, à un Mac Intel ou à un Mac Apple Silicon, même si le dernier
  correctif d'une autre plateforme porte un numéro différent.
- Seules les publications avec le bon installateur et son fichier SHA-256 sont
  proposées. Le fichier téléchargé est contrôlé avant d'être présenté ;
  l'installation reste une décision de l'utilisateur.
- Le bandeau compact et la navigation latérale lisible sont réunis dans cette
  version commune Windows et Mac. Les panneaux restent repliables pour agrandir
  le tableau, en français comme en anglais.
- Les notices StageDesk et les guides communs SiLeMIO 2027.1 sont inclus en
  français et en anglais, avec les parcours autonomes, StageFlow local et LIVE.
- Le contrôle global ouvre effectivement les panneaux repliés et renvoie leur
  état actualisé. Les commandes déjà reçues ne sont pas rejouées ; un résultat
  expiré est signalé sans nouvel essai automatique.

Les projets, réglages, activations et connecteurs existants restent compatibles.
Sous Windows, l'installateur remplace StageDesk dans son emplacement habituel.
Les DMG Mac utilisent une signature d'intégrité ad hoc, sans signature Developer ID
ni notarisation Apple. Ne désactivez pas les protections de macOS.

[Télécharger pour votre système](https://www.silemio.com/logiciels/stagedesk)

## English

- Displaying the table preserves colours and icons, including custom values.
  A selection-binding defect could previously clear them when cells were
  created on screen.
- PatchSet commands share a compact toolbar, keeping the first rows visible
  in a small window while allowing the table to expand.
- Update checks find the highest stable version matching Windows, Intel Mac or
  Apple Silicon Mac, even when another platform's latest fix has a different
  version number.
- Only releases containing the correct installer and its SHA-256 file are
  offered. The download is verified before it is presented; installation
  remains the user's decision.
- This shared Windows and Mac release includes the compact header and readable
  sidebar. Panels remain collapsible to expand the table in French and English.
- French and English StageDesk manuals and the common SiLeMIO 2027.1 guides are
  included, covering standalone work, local StageFlow projects and LIVE sessions.
- Global control reveals collapsed panels and returns current state. Previously
  received commands are not replayed; expired results are reported without an
  automatic retry.

Existing projects, settings, activations and connectors remain compatible.
On Windows, the installer replaces StageDesk in its usual location.
Mac DMGs use ad-hoc integrity signing, without Apple Developer ID signing or
notarization. Do not disable macOS security protections.

[Download for your system](https://www.silemio.com/en/software/stagedesk)

Source : https://github.com/Mamat79/StageDesk/releases/tag/v2027.0.2

## v2027.0.1 · 2026-09-04 · unspecified · original

# StageDesk 2027.0.1 — Windows

## Français

Cette version améliore la lisibilité de l'interface Windows :

- Les commandes de projet restent lisibles en entier, en français et en anglais,
  avec un retour à la ligne adapté et sans réduire la taille des caractères.
- Le bandeau réunit le nom de l'application, les menus, les projets StageFlow LIVE,
  la réception locale des alertes, le thème, la langue, le guide de la suite et l'aide.
- Les commandes se répartissent sur une seconde rangée lorsque la largeur le
  nécessite, sans ascenseur dans le bandeau.
- Les commandes existantes, le repli des panneaux, les projets, les connecteurs
  et les licences sont conservés. Les états LIVE et des alertes reflètent l'état réel.

[Télécharger l'installateur Windows 2027.0.1](https://github.com/Mamat79/StageDesk/releases/download/v2027.0.1/StageDesk-Setup-v2027.0.1.exe)
— Windows 10 ou version ultérieure, x64. Le fichier SHA-256 est fourni à côté.

Ce correctif est distribué séparément pour Windows. La version commune indiquée
par la recherche automatique de mises à jour reste 2027.0.0 ; utiliser le lien
ci-dessus pour obtenir le correctif Windows. Les notices de la suite restent
celles de la livraison 2027.0.0.

Les versions Mac restent 2027.0.0 :

- [Mac Apple Silicon](https://github.com/Mamat79/StageDesk/releases/download/v2027.0.0/StageDesk-v2027.0.0-osx-arm64.dmg)
- [Mac Intel](https://github.com/Mamat79/StageDesk/releases/download/v2027.0.0/StageDesk-v2027.0.0-osx-x64.dmg)

Il n'y a pas de DMG 2027.0.1 dans cette livraison. Les DMG Mac 2027.0.0 conservent
leur signature d'intégrité ad hoc, sans signature Developer ID ni notarisation
Apple ; macOS peut afficher un avertissement.

## English

This release improves the Windows interface:

- Project commands remain fully readable in French and English, with proper
  wrapping and no reduction in font size.
- The header groups the application name, menus, StageFlow LIVE projects,
  local alert reception, theme, language, suite guide and help.
- Controls move to a second row when needed, without a header scrollbar.
- Existing commands, panel folding, projects, connectors and licenses are
  preserved. LIVE and alert indicators reflect the actual state.

[Download the Windows 2027.0.1 installer](https://github.com/Mamat79/StageDesk/releases/download/v2027.0.1/StageDesk-Setup-v2027.0.1.exe)
— Windows 10 or later, x64. A SHA-256 file accompanies the download.

This is a separate Windows update. The shared automatic update channel remains
at 2027.0.0; use the link above to obtain this Windows fix. The bundled suite
guides are unchanged from the 2027.0.0 release.

Mac downloads remain at 2027.0.0:

- [Mac Apple Silicon](https://github.com/Mamat79/StageDesk/releases/download/v2027.0.0/StageDesk-v2027.0.0-osx-arm64.dmg)
- [Mac Intel](https://github.com/Mamat79/StageDesk/releases/download/v2027.0.0/StageDesk-v2027.0.0-osx-x64.dmg)

This release contains no 2027.0.1 DMG. The existing Mac 2027.0.0 DMGs retain their
ad-hoc integrity signatures, without Apple Developer ID signing or notarization;
macOS may display a warning.

Source : https://github.com/Mamat79/StageDesk/releases/tag/v2027.0.1

## v2027.0.0 · 2026-09-04 · unspecified · original

# StageDesk v2027

Version 2027.0.0 - Windows x64, macOS Intel et Apple Silicon.

## Français

- Centre StageFlow LIVE accessible en haut à droite : découverte réseau,
  adresse manuelle, projet et hôte identifiés, association volontaire et déconnexion.
- Collage des codes à six chiffres avec espaces ou tirets et conservation des
  zéros initiaux. Les sessions redémarrées et les codes incorrects sont distingués.
- Déconnexion immédiate côté application : une réponse réseau tardive ne peut
  pas rétablir une session quittée. Le tableau reste ouvert, sans reconnexion automatique.
- Installateur Windows EXE et DMG distincts pour Mac Intel et Apple Silicon.
- La recherche de mises à jour compare la version complète installée et choisit
  l'installateur correspondant au système.
- Nom public StageDesk, icône officielle transparente, notices FR/EN harmonisées.

Les projets `.smt`, `.smtshow` et `.stageflow`, les connecteurs existants et les
licences restent compatibles. Aucun export console ou DAW n'est déclenché par LIVE.

Les DMG utilisent une signature d'intégrité ad hoc. Ils ne sont pas signés avec
Developer ID ni notarisés par Apple ; macOS peut donc afficher un avertissement.
Les SHA-256 sont fournis avec chaque téléchargement officiel.

## English

- Top-right StageFlow LIVE connection center: network discovery, manual address,
  identified project and host, voluntary association and disconnection.
- Six-digit codes accept pasted spaces or hyphens and preserve leading zeros.
  Restarted sessions and incorrect codes have distinct messages.
- Immediate local disconnection: late network responses cannot restore a session
  that has been left. The table stays open without automatic reconnection.
- Windows EXE installer and separate Intel / Apple Silicon DMGs.
- Update checks compare the complete installed version and select the installer
  matching the operating system and architecture.
- StageDesk public name, official transparent icon and consistent FR/EN guides.

Existing `.smt`, `.smtshow` and `.stageflow` projects, connectors and licenses remain
compatible. LIVE never triggers a console or DAW export.

DMGs use ad-hoc integrity signing, not Apple Developer ID signing or notarization;
macOS may therefore display a warning. SHA-256 files accompany official downloads.

Source : https://github.com/Mamat79/StageDesk/releases/tag/v2027.0.0

## v2026.9.1 · 2026-09-02 · unspecified · original

# StageDesk v2026.9.1 — installateur Windows et symbole transparent

## Français

Cette version applique le symbole StageDesk fourni dans l’application, les raccourcis, les notices, le site et les paquets. Le PNG transparent évite le halo blanc.

Elle ajoute l’installateur Windows `StageDesk-Setup-v2026.9.1.exe` : il installe ou remplace proprement StageDesk, crée le raccourci StageDesk et conserve une sauvegarde réversible. L’archive ZIP reste disponible pour un usage portable. Les projets, formats, exports, licences et préférences restent inchangés.

## English

This release applies the supplied transparent StageDesk symbol across the application, shortcuts, manuals, website and packages.

It adds the Windows installer `StageDesk-Setup-v2026.9.1.exe`: it cleanly installs or replaces StageDesk, creates the StageDesk shortcut and keeps a reversible backup. The ZIP archive remains available for portable use. Projects, formats, exports, licences and preferences are unchanged.

Source : https://github.com/Mamat79/StageDesk/releases/tag/v2026.9.1
