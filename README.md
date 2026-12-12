# ReelFin Companion

**Jellyfin 12.1 – 12.4 · 1.0.1.0 · Version de test / Test build**

[Français](#français) · [English](#english) · [Manifeste / Manifest](https://raw.githubusercontent.com/Flovflo/reelfin-jellyfin/main/manifest.json)

```text
https://raw.githubusercontent.com/Flovflo/reelfin-jellyfin/main/manifest.json
```

## Français

Quand vous reprenez un film ou un épisode, ReelFin peut demander à Jellyfin où se trouve l’image clé précédente dans le fichier. Le lecteur peut alors commencer à charger cette partie de la vidéo pendant qu’il analyse les métadonnées. Le gain dépend du fichier, du réseau et du cache.

Nous distribuons ici l’extension facultative pour le **serveur Jellyfin 12.1 à 12.4**. Le lecteur s’installe séparément sur iPhone, iPad ou Apple TV. Pour tester cette fonction, utilisez la version de test **ReelFin 1.0.5** avec le cache vidéo activé. La version 1.0.4 ne consulte pas l’extension.

**Mise à jour 1.0.1.0** — Chaque version éligible d’un même titre a désormais son propre index. Après la mise à jour, redémarrez Jellyfin puis lancez une fois la tâche d’indexation. Conservez le dépôt actuel.

**Compatibilité vérifiée sur Mac Apple Silicon.** Nous avons testé le même paquet avec Jellyfin 12.1, 12.2, 12.3 et 12.4. Si vous avez déjà la version 1.0.1.0, gardez votre dépôt et votre installation. Après la mise à jour du serveur, vérifiez que ReelFin Companion est actif et relancez la tâche si le cache du serveur a été vidé.

### Installation sur le serveur

1. Dans l’interface web de Jellyfin, ouvrez le **Tableau de bord** avec un compte administrateur. Dans **Extensions → Dépôts**, appuyez sur **+**. Selon la langue de l’interface, la rubrique peut s’appeler **Plugins**.
2. Saisissez **ReelFin Companion** et collez l’URL complète du manifeste ci-dessus. Enregistrez en conservant les autres dépôts.
3. Dans **Plugins → All** ou **Catalogue**, sélectionnez **ReelFin Companion** et choisissez **Installer**. Attendez la fin des lectures en cours avant de redémarrer Jellyfin.
4. Vérifiez que l’extension est active. Dans **Tâches planifiées**, lancez **Index ReelFin resume points**. Attendez la fin du premier passage. Celui-ci peut réveiller les disques réseau. Par défaut, la tâche s’exécute ensuite chaque jour à 4 h, heure du serveur, et ignore les fichiers inchangés.
5. Fermez puis rouvrez ReelFin. Affichez la fiche d’un MP4 déjà commencé, puis choisissez **Reprendre**.

### Vérification et limites

- Dans les journaux Jellyfin, recherchez `ReelFin scanned`. Le nombre après `wrote` indique combien de nouveaux index utilisables ont été écrits. Il peut être nul au deuxième passage.
- Les fichiers MP4, M4V et MOV locaux non fragmentés avec une table de synchronisation exploitable sont éligibles. Les MKV, le HLS et les transcodages conservent leur fonctionnement habituel.
- L’extension stocke les index dans le cache du serveur, sous `reelfin-index`. Elle ne modifie ni les vidéos ni la progression. La recherche d’une position exige une session Jellyfin et le droit de lecture du titre.
- Pour retirer l’extension, désinstallez-la dans le tableau de bord, redémarrez le serveur puis supprimez le dépôt si vous le souhaitez. ReelFin fonctionne aussi sans l’extension.

## English

When you resume a movie or episode, ReelFin can ask Jellyfin for the location of the preceding keyframe. The player can start fetching that part of the video while it reads the metadata. The benefit varies with the file, network and cache.

This repository distributes the optional plugin for **Jellyfin Server 12.1 through 12.4**. Install the player separately on iPhone, iPad or Apple TV. Testing requires the **ReelFin 1.0.5 test build** with video caching enabled. ReelFin 1.0.4 does not query the plugin.

**Update 1.0.1.0** — Each eligible version of a title now gets its own index. After updating, restart Jellyfin and run the indexing task once. Keep the existing repository.

**Verified on Apple silicon Macs.** We tested the same package with Jellyfin 12.1, 12.2, 12.3 and 12.4. If you already have 1.0.1.0, keep your repository and installation. After upgrading the server, check that ReelFin Companion is active and rerun the task if you cleared the server cache.

### Server installation

1. Sign in to Jellyfin Web as an administrator. Open **Dashboard → Plugins → Repositories** and select **+**.
2. Enter **ReelFin Companion** and paste the full manifest URL above. Save it alongside your existing repositories.
3. In **Plugins → All** or **Catalog**, select **ReelFin Companion** and choose **Install**. Wait for active playback sessions to finish before restarting Jellyfin.
4. Check that the plugin is active. Under **Scheduled Tasks**, run **Index ReelFin resume points** and wait for it to finish. The first run may wake network drives. The task runs daily at 04:00 server time by default and skips unchanged files.
5. Quit and reopen ReelFin. Open a partially watched MP4 and select **Resume**.

### Verification and limitations

- Search the Jellyfin logs for `ReelFin scanned`. The number after `wrote` counts newly created usable indexes. It may be zero on a second run.
- Eligible media include local, non-fragmented MP4, M4V and MOV files with a usable sync sample table. MKV, HLS and transcoded playback are unchanged.
- The plugin stores indexes under `reelfin-index` in the server cache. It leaves videos and watch progress untouched. Looking up a position requires a Jellyfin user session and playback permission for that title.
- To remove the plugin, uninstall it in the dashboard and restart Jellyfin. You can also remove the repository. ReelFin works without the plugin.

[Jellyfin documentation](https://jellyfin.org/docs/general/server/plugins/) · [ZIP](packages/ReelFin_1.0.1.0.zip) · [SHA-256](packages/ReelFin_1.0.1.0.zip.sha256)
