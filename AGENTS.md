# AGENTS.md — Guide pour les agents IA

## Projet

gwine est un build personnalisé de Wine construit via wine-tkg-git (Frogging-Family). Le dépôt contient uniquement les workflows CI et les patches — le code source Wine est cloné depuis wine-tkg-git lors du build.

## Variants

| Variant | Base | Container CI | winedmo | Description |
|---------|------|-------------|---------|-------------|
| gwine | Valve proton-experimental-bleeding-edge | fedora:44 | Oui (FFmpeg shared bundle) | Build basé sur l'arbre Valve avec winedmo pour la lecture vidéo |

## Fichiers importants

- `.github/workflows/build-gwine.yml` — Workflow CI gwine (`workflow_dispatch` uniquement)
- `Containerfile` — Image Podman de base pour build local (deps + FFmpeg 32+64-bit + GStreamer 32+64-bit)
- `test-build.sh` — Script de build local gwine via Podman (output dans `/tmp/gwine-output/`)
- `patches/*.mypatch` — Patches personnalisés copiés dans wine-tkg-userpatches/
  - `wmadec_getcurrenttype.mypatch` — Implémente `transform_GetInputCurrentType` et `transform_GetOutputCurrentType` dans `wma_decoder.c` (stub E_NOTIMPL → convertit DMO_MEDIA_TYPE en IMFMediaType via MFCreateMediaTypeFromRepresentation). Le stub E_NOTIMPL causait un crash quand la DLL native xaudio2_7 appelle GetInputCurrentType sur le MFT wmadec (null pointer deref). Portée : gwine
  - `disable_mediaconv_fallback.mypatch` — Désactive le fallback `use_mediaconv` dans `wg_parser.c` : "Proton video converter" est toujours skippé par `autoplug_select_cb`, pas de retry avec mediaconv si le 1er essai échoue. Sans ce patch, `protonvideoconverter` substitue la vidéo par un blank quand il n'y a pas de cache fozdb. Portée : gwine uniquement
  - `use_real_username.mypatch` — **réécrit le 29/11/2026, nouveau fichier cible `dlls/advapi32/security.c`** : Valve a supprimé le hack `steamuser` de `GetUserNameA/W` (`advapi.c`, notre ancienne cible — patch qui échouait « 2 out of 2 hunks FAILED at 44/60 » sur `experimental-wine-bleeding-edge-11.0-483062-20261128`) mais l'a **déplacé** dans `LookupAccountSidW` (`case 1000: /* first user account */ ac = L"steamuser"`). `GetUserNameW` ne fait plus que résoudre le SID du token (`TokenUser`) via `LookupAccountSidW` → sans le patch, le prefix retombe sur `steamuser`. Le patch remplace ce littéral par `GetEnvironmentVariableW(L"WINEUSERNAME")` (set par ntdll, `dlls/ntdll/unix/env.c`), repli `steamuser` si absent. Corriger **ici et pas dans `GetUserName*`** : le nom du profil (`ProfileImagePath`, `drive_c/users/<nom>`) passe aussi par là. Vérifier que le littéral n'a pas encore bougé à chaque montée de tag (`grep -rn steamuser dlls/`)
  - `content_sniffing_fallback.mypatch` — Ajoute le content sniffing dans `resolver_get_bytestream_handler` (`dlls/mfplat/main.c`) : quand ni extension de fichier ni MIME type ne sont disponibles, appelle `resolver_get_bytestream_url_hint` pour détecter le type via les magic bytes (MP4, ASF, WAV, MP3). Sans ce patch, les jeux qui utilisent des fichiers vidéo sans extension (ex: Legend of Mana) reçoivent `MF_E_UNSUPPORTED_BYTESTREAM_TYPE` et les cinématiques sont skippées. Portée : gwine uniquement
  - `mpeg4_m4s2_decoder_fix.mypatch` — Ajoute le support du décodage MPEG-4 v2 Simple Profile (codec tag `M4S2`/`MP4V`/`MP4S`) dans winegstreamer : (1) `video_decoder.c` — ajoute `MFVideoFormat_M4S2`, `MFVideoFormat_MP4V`, `MFVideoFormat_MP4S` aux types d'entrée du `wmv_decoder` et met RGB32 en priorité dans les types de sortie ; (2) `wg_media_type.c` — ajoute `init_caps_from_video_mpeg4` pour mapper MF→Gst (`video/mpeg,mpegversion=4`) et gère le mapping inverse Gst→MF dans `caps_to_media_type` ; (3) `wmvdecod/wmvdecod.c` — ajoute `MFVideoFormat_M4S2`/`MP4V`/`MP4S`/`MP43` au `MFTRegister`. Sans ce patch, `MFTEnumEx` ne trouve pas de décodeur pour M4S2 → `MF_E_TOPO_CODEC_NOT_FOUND` (0xc00d5212). Portée : gwine uniquement
  - `mfplat_buffer_stride_fix.mypatch` — Corrige le calcul de stride dans `dlls/mfplat/buffer.c` : `buffer->_2d.width` (largeur en pixels) était utilisé comme stride ET width en bytes dans `copy_image()`, incorrect pour les formats > 8 bpp. Utilise le vrai pitch à la place. Sans ce patch, `MFCopyImage` copie avec stride 1280 au lieu de 5120 pour du RGB32 → 75% des données perdues → image corrompue. Portée : gwine uniquement
  - `cpuid_fault_handler.mypatch` — Ajoute la gestion du CPUID faulting dans le handler SIGSEGV de Wine (`dlls/ntdll/unix/signal_x86_64.c`) : interception des instructions CPUID quand le kernel émet un segfault via `ARCH_SET_CPUID`, spoofing des valeurs CPUID (vendor, features), patching de `KUSER_SHARED_DATA`, et bypass syscall via registres XMM. **Comportement AVX** : activé par défaut (`GWINE_NO_AVX` non défini) ; si le programme émet le leaf CPUID `0x336933` (initialisation du spoofing), AVX/XSAVE/AVX2 basculent automatiquement à 0 pour la session. La variable `GWINE_NO_AVX=1` permet de forcer la désactivation manuellement. Ne contient que `signal_x86_64.c` — les modifications protocol (faketime) sont gérées séparément par `apply-faketime.py`. Portée : gwine uniquement. **Régénéré le 29/11/2026** contre le tag bleeding-edge `experimental-wine-bleeding-edge-11.0-483062-20261128` : (1) le handler a été scindé côté Valve (`segv_handler` + `trap_handler` + `handle_syscall_opcode`) — le bloc CPUID doit vivre dans **`segv_handler`**, après `init_handler()`, et le bypass syscall dans **`handle_syscall_opcode`** ; appliqué avec fuzz il atterrissait dans `trap_handler` (SIGTRAP) → spoofing mort sans erreur de build, donc **regénérer via `git diff` et vérifier les fonctions d'accueil** après chaque montée de tag ; (2) `errno`/`strerror` retirés du message `MESSAGE` (le fichier n'inclut plus `<errno.h>` → `error: 'errno' undeclared`) ; (3) `handle_cpuid_fault()` (hack Valve `WINE_HIDE_AMD_CPU`) court-circuite le fault en amont de notre bloc, sans effet hors cette variable d'env
  - `apply-faketime.py` — Script Python exécuté après le staging wine-tkg et avant `make_requests`. Modifie `server/protocol.def` (ajout `@REQ(set_faketime)`) pour que `make_requests` régénère automatiquement `server_protocol.h` et `request_handlers.h` avec les entrées faketime. Modifie aussi `server/fd.c` (variable `faketime`, handler `DECL_HANDLER(set_faketime)`, ajustement de `current_time`) et `loader/wine.inf.in` (GUID de profil hardware). Injecté dans `wine-tkg-scripts/prepare.sh` par `test-build.sh` ET par le workflow CI (`build-gwine.yml`) avant l'appel à `tools/make_requests`. Portée : gwine uniquement
  - `faketime.mypatch` — Patch de référence (non utilisé directement) contenant les modifications protocol pour le support faketime. Conservé pour documentation et régénération future. Exclu de `wine-tkg-userpatches/` par `test-build.sh` ET par le workflow CI — les modifications sont appliquées par `apply-faketime.py` à la place. Ses hunks sur `server_protocol.h`/`request_handlers.h` (fichiers générés) échouent si appliqué en userpatch.
  - `no_exe_executable_bit.mypatch` — Neutralise `is_file_executable` dans `server/file.c` (retourne toujours 0) : le wineserver ne pose plus le bit exécutable Unix sur les fichiers `.exe`/`.com` créés ou renommés par les programmes Windows (installateurs). Sans ce patch, les `.exe` installés dans `~/Windows/Games` ont `+x`, et KIO (KDE) les traite comme des binaires natifs : le double-clic affiche un dialogue « Exécuter » (non fonctionnel) au lieu d'ouvrir avec le handler par défaut (gwine). Neutraliser la fonction couvre les deux sites d'appel (création `server/file.c`, rename `server/fd.c`) sans toucher au `+x` préexistant. L'exécution directe (`./jeu.exe`) est prise en charge côté Gablue par une règle binfmt_misc (`usr/lib/binfmt.d/gablue-windows.conf`, magic MZ → gwine). Portée : gwine uniquement
  - `winebus_coalesce_axis.mypatch` — Corrige la latence accumulée des événements d'axes SDL dans winebus (`dlls/winebus.sys/bus_sdl.c`, `unix_private.h`, `unixlib.c`). Les manettes modernes (DS4/DualSense/Xbox Series) pollent à 250-1000 Hz, mais le backend SDL de winebus ne consommait qu'un seul événement par appel `wait`. Les événements d'axes s'accumulaient dans la file avec un retard médian mesuré à 3457 ms → perçu comme du drift fantôme dans les menus. Le patch introduit : (1) un drain borné de 256 événements SDL via `SDL_PollEvent()` après chaque `SDL_WaitEventTimeout()`, (2) la coalescence des rapports d'axes consécutifs pour le même device (remplacement du buffer par la dernière valeur). Les événements discrets (boutons, D-pad) restent non-coalescibles pour préserver les transitions exactes. Résultat : latence médiane passe de 3457 ms à 1.1 ms. Origine : commit `1451978` de `CachyOS/wine-cachyos` (branche `_winebus`). Portée : gwine uniquement
  - `winebus_udev_drain.mypatch` — Applique le même principe de drain + coalescence au backend evdev/hidraw de winebus (`dlls/winebus.sys/bus_udev.c`). En mode hidraw (`DisableHidraw=0`), le backend udev lit un seul rapport HID par appel `poll()`, laissant les rapports suivants s'accumuler dans le buffer kernel. Le patch : (1) utilise `bus_event_queue_coalesced_input_report` dans `hidraw_device_read_report` et `lnxev_device_read_report` pour éviter la saturation de la file d'attente, (2) ajoute un drain borné de 256 lectures après chaque `read_report()` dans `udev_bus_wait()`. Complémentaire de `winebus_coalesce_axis.mypatch` qui ne couvre que le backend SDL. Portée : gwine uniquement
  - `hid_ioctl_stub.mypatch` — Stubbe silencieusement l'ioctl HID `0xb0197` dans `dlls/hidclass.sys/device.c`. Certains jeux (ex: DragonSword-Awakening) spamment des ioctls HID vendor-specific non supportés en boucle serrée quand un périphérique hidraw est exposé. Chaque appel traverse wineserver → thread winebus → spinlock → log FIXME, saturant le thread et causant une latence massive des entrées manette. Le patch retourne `STATUS_NOT_SUPPORTED` sans log pour cet ioctl, éliminant le spam et permettant au mode hidraw (`DisableHidraw=0`) de fonctionner sans latence. Portée : gwine uniquement
  - `filestandardinfo.mypatch` — Implémente `FileStandardInformation` (classe 5) dans `default_fd_get_file_info` (`server/fd.c`). Le serveur retournait `STATUS_NOT_IMPLEMENTED` pour cette classe, ce qui causait un spam de `FIXME: server_get_file_info Unsupported info class 5` et une latence wineserver. Le patch utilise `fstat()` sur le fd Unix pour remplir un `FILE_STANDARD_INFORMATION` avec `AllocationSize`, `EndOfFile`, `NumberOfLinks`, `DeletePending` et `Directory`. Portée : gwine uniquement
  - `win32u-fill-depth-only-display-mode.mypatch` — Corrige `source_get_full_mode` dans `dlls/win32u/sysparams.c` : les vieux jeux qui changent uniquement la profondeur de couleur (`DM_BITSPERPEL` seul, sans résolution) recevaient un WARN et échouaient. Le patch remplit `dmPelsWidth`/`dmPelsHeight` (et `dmPosition`) depuis les réglages courants. Origine : Soda 11.0-4 (bottlesdevs/wine commit `93e3ed1`, closes Bottles #4297). Portée : gwine uniquement
  - `mod-loader-prefer-native.mypatch` — Ajoute `EXTRADLLFLAGS = -Wb,--prefer-native` sur `version.dll`, `winmm.dll` et `dsound.dll`. Les mods qui déposent ces DLL à côté de l'exe (mod loaders ASI, etc.) sont chargés automatiquement sans override winecfg. Origine : Soda 11.0-4 (bottlesdevs/wine commit `37aa0ba`). Portée : gwine uniquement
  - `ntdll-transparent-huge-pages.mypatch` — Transparent Huge Pages opt-in dans `dlls/ntdll/unix/virtual.c` : si `GWINE_USE_THP=1`, `madvise(MADV_HUGEPAGE)` est appelé sur les allocations virtuelles (`allocate_virtual_memory`), hors `VPROT_WRITEWATCH`/`VPROT_PLACEHOLDER` (le write-watch du GC .NET/mono exige des pages 4 Ko). Hint seulement — le kernel reste décisionnaire selon `/sys/kernel/mm/transparent_hugepage/enabled`. Variable renommée `SODA_USE_THP` → `GWINE_USE_THP`. Origine : Soda 11.0-4 (bottlesdevs/wine commit `69d56ca`). Portée : gwine uniquement
  - `winewayland-keep-toplevel-for-client-surfaces.mypatch` — Dans `WAYLAND_WindowPosChanged` (`dlls/winewayland.drv/window.c`) : ne détache plus la client surface (surface de rendu D3D/Vulkan) quand la fenêtre perd sa wayland surface, et ne la ré-attache plus au toplevel — la client surface reste mappée en permanence. Évite des clignotements/pertes de rendu sous le driver Wayland. Origine : Soda 11.0-4 (bottlesdevs/wine commit `f295c6a`). Portée : gwine uniquement

## Problèmes connus

### Rendu vidéo EVR intermittent
Le presenter EVR de Wine a des bugs de recyclage de surfaces D3D9 et de race condition avec le streaming thread. Les vidéos M4S2 (Catherine Classic) sont décodées correctement grâce aux patches ci-dessus, mais l'affichage peut être noir/blanc/scintillant de façon non-déterministe (~50% de réussite). Le problème vient du `IDirect3DDevice9` partagé entre DXVK et l'allocateur de samples EVR. Un fix upstream est nécessaire dans `dlls/evr/presenter.c` et `dlls/mfplat/buffer.c`.

### Audio WMA — pop puis silence
Jeux Unity utilisant `wmvcore` (Windows Media Audio, ex: Bubsy the Woolies Strike Back) : le son joue au démarrage puis s'arrête net avec un "pop". Le streaming WMA fonctionne partiellement — `WMReaderAdvanced_SetManualStreamSelection` est un stub (`fixme`) dans Wine. Le buffer audio se vide sans être réalimenté. Problème identique sandbox/non-sandbox, indépendant de GStreamer/pulseaudio. Bug Wine upstream, pas gwine.

**Workaround** : `winetricks wmp9` installe les DLLs natives Windows Media qui contournent winegstreamer pour le décodage WMA.

### Loader 64-bit introuvable — RÉSOLU (via symlinks de packaging)

**Symptôme** : depuis la build `gwine-11.0.433197.20260913`, plus aucun `.exe` ne démarre, et `gwine --init` échoue :
```
wine: failed to load .../lib/wine/i386-windows/ntdll.dll error 4000000e
0024:err:environ:run_wineboot failed to start wineboot 1
```

**Cause racine** : le tag Valve `experimental-wine-bleeding-edge-11.0-433197-20260913` contient le hack upstream `loader: HACK: Build wine64 and wine64-preloader` (commit `e8f45bef0e4`, gating `PROTON_EOS_EAC` supprimé par le fixup `90855a2993e` le 30/08/2026 → activé **sans condition**). Dans `preloader_exec()` (`dlls/ntdll/unix/loader.c`) :
```c
if (machine == IMAGE_FILE_MACHINE_AMD64
    && ((p = remove_tail( argv[1], "x86_64-unix/wine" )) || (p = remove_tail( argv[1], "i386-unix/wine64" ))))
{
    asprintf( &argv[0], "%si386-unix/wine64-preloader", p );
    asprintf( &argv[1], "%si386-unix/wine64", p );
}
```
Ce hack suppose la **disposition du build Proton** : `wine64` et `wine64-preloader` installés dans `lib/wine/i386-unix/` (voir `loader64/Makefile.in`, nouveau répertoire ajouté par Valve). Or gwine est compilé en **wow64 séparé** (`_NOLIB32="false"`) : ses loaders 64-bit sont dans `lib/wine/x86_64-unix/`, et `lib/wine/i386-unix/` ne contient que `wine` + `wine-preloader` (32-bit).

**Conséquence** : Wine lance `i386-unix/wine-preloader` (32-bit) pour un process AMD64 → tentative de chargement de `i386-windows/ntdll.dll` → `STATUS_IMAGE_MACHINE_TYPE_MISMATCH` (`0x4000000e`) → échec. Confirmé par strace :
```
execve(.../lib/wine/i386-unix/wine64-preloader", ...) = -1 ENOENT
execve(.../lib/wine/i386-unix/wine64",          ...) = -1 ENOENT
execve(.../lib/wine/i386-unix/wine-preloader",  ...) = 0   <-- loader 32-bit pour un process 64-bit
```

**Fix** : dans `test-build.sh` ET `.github/workflows/build-gwine.yml`, après la détection de `UNIX32`/`UNIX64`, créer deux symlinks relatifs (chemins calculés via `realpath --relative-to`, portables quel que soit `lib/` vs `lib64/`) :
```
lib/wine/i386-unix/wine64            -> ../x86_64-unix/wine64
lib/wine/i386-unix/wine64-preloader  -> ../x86_64-unix/wine64-preloader
```
Conditionné à l'existence de la cible (`-f`) et à l'absence du fichier (`! -e`) pour rester idempotent et compatible si Valve corrige un jour la disposition. Validation : `wineboot --init` passe et `cmd /c ver` fonctionne en 64-bit et en wow64 (`syswow64\cmd.exe`).

**Portée** : gwine (CI + local). ⚠️ Ce hack étant non conditionnel côté Valve, tout nouveau tag bleeding-edge peut re-casser si la détection de layout change à nouveau — vérifier la présence de ces symlinks dans les archives produites.

## Build

- gwine : déclenchement manuel (`workflow_dispatch`)
- Le build unique est basé sur l'arbre Valve Proton (ex-gwine-proton). La variante Wine standard (mainline) n'est plus maintenue.
- wine-tkg-git est cloné, configuré via sed, puis `non-makepkg-build.sh` est exécuté
- Le dependency auto-resolver de wine-tkg est désactivé (`_nomakepkg_dependency_autoresolver="false"`) car les noms de packages sont obsolètes pour Fedora 43/44
- Les releases sont des `.tar.xz` avec conservation des 3 dernières

## Build local (Podman)

L'image de base `gwine-build` contient les deps + FFmpeg + GStreamer (cachée après le 1er build).

```bash
bash test-build.sh                # gwine
bash test-build.sh --no-cache     # gwine (rebuild image sans cache)
```

L'output va dans `/tmp/gwine-output/gwine-{timestamp}/`, avec un symlink `*-latest` vers la plus récente.

**Notes techniques :**
- `podman run -i` requis pour passer le script via heredoc stdin
- **Volumes SELinux** : sur Kinoite, TOUS les volumes montés dans le conteneur doivent avoir le flag `:z` (ou `:ro,z` pour read-only). Sans `:z`, le conteneur ne peut pas lire les fichiers (Permission denied silencieux). Le volume patches (`/patches:ro,z`) et output (`/output:z`) le sont déjà — ne pas oublier pour tout nouveau volume.
- `non-makepkg-build.sh` appelé dans un subshell `( yes | ./non-makepkg-build.sh ) || true` car le script appelle `exit` à la fin
- **Séparation cpuid/faketime** : `cpuid_fault_handler.mypatch` (signal_x86_64.c uniquement) est appliqué via le mécanisme standard de wine-tkg. `faketime.mypatch` est exclu des userpatches — le script `apply-faketime.py` est injecté dans `wine-tkg-scripts/prepare.sh` via `sed` avant `tools/make_requests`, ce qui permet à `make_requests` de régénérer les fichiers protocol à partir de `protocol.def` modifié. Cette séparation évite les conflits entre nos patches et les patches staging de wine-tkg. **La logique doit être identique dans `test-build.sh` ET `build-gwine.yml`** (le CI copie `apply-faketime.py` dans `/patches/` pour garder le même sed).

## winedmo (Media Foundation FFmpeg backend)

winedmo est le backend MF basé sur FFmpeg (MR Wine !6442, patchset Valve-only). Il remplace winegstreamer pour le décodage vidéo quand il est disponible.

**Architecture winedmo + winegstreamer :**
- **winedmo** = démuxeur FFmpeg (lit les conteneurs asf, mp4, mkv...) — géré par `dlls/winedmo/unix_demuxer.c`
- **winegstreamer** = décodeurs MFT H.264/AAC (transcode les flux compressés) — géré par `dlls/winegstreamer/video_decoder.c`
- Les deux travaillent ensemble : winedmo ouvre le fichier, puis le topology loader cherche un décodeur MFT via `MFTEnumEx()`
- Si winegstreamer ne trouve pas de plugins GStreamer → erreur `GStreamer doesn't support H.264 decoding`
- **Solution** : bundler `gst-libav` (plugin GStreamer qui wrappe FFmpeg) compilé contre notre FFmpeg custom

**Pourquoi gwine utilise winedmo :**
- L'arbre Wine Valve a winedmo et winegstreamer avec le `topology_loader` complet de mfplat — il connecte winedmo → winegstreamer pour le décodage vidéo MF. Le Wine upstream a un `topology_loader` **stub** qui ne connecte pas ces composants.
- gwine utilise Fedora 44 → même glibc/GLib que le système cible (uBlue)

**FFmpeg est compilé en shared (.so)** avec les flags GE-Proton :
- ~40 décodeurs (vc1, wmv1-3, h264, hevc, aac, mpeg4...)
- swscale activé (requis pour la conversion pixel format)
- Demuxers asf, xwma, matroska, mp4...
- 32-bit et 64-bit compilés dans le container Fedora 44
- `.so` bundlés dans le package Wine avec `$ORIGIN` rpath
  - 32-bit → `lib/wine/i386-unix/` (libav*.so, libsw*.so)
  - 64-bit → `lib64/wine/x86_64-unix/` (libav*.so, libsw*.so)
- `.pc` copiés dans les dirs système + `ldconfig` pour que Wine configure trouve FFmpeg
- `--with-ffmpeg` passé aux configure args 32+64 bit
- `patchelf --set-rpath '$ORIGIN'` appliqué sur les FFmpeg .so uniquement (PAS sur winedmo.so — voir note ci-dessous)

**Pourquoi PAS de rpath `$ORIGIN` sur winedmo.so :**
- winedmo.so link dynamiquement contre libav*.so.62. Avec `$ORIGIN` rpath, winedmo trouve les FFmpeg .so bundlés → winedmo charge → le topology loader MF l'utilise comme démuxeur
- Problème : quand winedmo charge, le builtin FAudio (xaudio2_7) tente le décodage WMA via `FAudio_WMADEC_init()` → `CoCreateInstance(&CLSID_CWMADecMediaObject)` → wmadec via winegstreamer. La négociation de output type échoue → `FAudio_assert(!FAILED(hr))` → **crash** (abort ou null pointer deref)
- Sans `$ORIGIN` rpath : winedmo.so ne trouve pas FFmpeg → échoue à charger → `winedmo_demuxer_check()` retourne une erreur → la media source bascule sur `GStreamerByteStreamHandler` (winegstreamer) pour le démultiplexage ET le décodage → vidéo et audio WMA fonctionnent (comme dans gwine 10)
- Les FFmpeg .so bundlés restent nécessaires pour gst-libav (rpath → `$ORIGIN/../../wine/x86_64-unix` etc.)
- `--with-ffmpeg` reste dans les configure args : Wine compile winedmo avec le support FFmpeg, mais winedmo ne trouvera pas les .so au runtime → fallback GStreamer

**GStreamer monorepo** (gst-libav + tous plugins + libs) :
- Compilé depuis le source GStreamer monorepo (version 1.28.2, même version que les headers système Fedora 44)
- **Important** : Wine compile winegstreamer.so contre les **headers système** (`gstreamer1-devel`, `gstreamer1-plugins-base-devel`). Si ces headers sont absents, Wine configure désactive winegstreamer → E_OUTOFMEMORY sur tous les filtres quartz au runtime. Les libs et plugins bundlés remplacent les versions système au runtime via RPATH.
- Build 32-bit d'abord, puis 64-bit (glibconfig.h sauvegardé/restauré entre les deux)
- Plugins compilés : base, good, bad, ugly, libav (wrappe notre FFmpeg custom)
- 64-bit installé dans `/opt/gst64/`, 32-bit dans `/opt/gst32/`
- `.pc` copiés dans les dirs système + `ldconfig` pour que Wine configure trouve GStreamer
- Bundlé dans le package Wine :
  - Plugins 32-bit → `lib32/gstreamer-1.0/` (rpath `$ORIGIN/../gst-libs:$ORIGIN/../../<lib>/wine/i386-unix`)
  - Plugins 64-bit → `lib64/gstreamer-1.0/` (rpath `$ORIGIN/../gst-libs:$ORIGIN/../../<lib64>/wine/x86_64-unix`)
  - Libs 32-bit → `lib32/gst-libs/` + `lib/gst-libs/` (pour `$LIB` dans LD_PRELOAD)
  - Libs 64-bit → `lib64/gst-libs/`
  - gst-plugin-scanner → `lib32/libexec/gstreamer-1.0/` + `lib64/libexec/gstreamer-1.0/`
  - winegstreamer.so → rpatch `$ORIGIN:$ORIGIN/../../lib64/gst-libs` (64-bit) / `$ORIGIN/../../lib32/gst-libs` (32-bit)
  - **Deps runtime bundlées** (32-bit, `lib32/gst-libs/` + `lib/gst-libs/`) : `libdw.so.1` + `libelf.so.1` (linkés par libgstreamer-1.0 bundlé pour les backtraces GST_DEBUG) et `libOpenCL.so.1` (linké par `opencl.so` Wine 32-bit). **Pourquoi** : ces libs ne sont pas installées explicitement dans l'image hôte (Gablue/Bazzite) — elles arrivaient par des cascades de dépendances accidentelles, disparues le 20/09/2026 (retrait libheif du repo negativo17) → winegstreamer 32-bit mort au runtime (`quartz:autoplug Failed to create filter, hr 0x8007000e` sur tous les filtres, plus de vidéo dans les jeux 32-bit). `libzstd.so.1` 32-bit aussi (seul requérant système = elfutils-libelf.i686, lui-même sans requérant). `libz`/`liblzma` i686 restent système (requérants stables : fontconfig.i686, mesa multilib). Les fichiers sont sur le `LD_LIBRARY_PATH` du lanceur (`$WINE_DIR/lib32/gst-libs`) → trouvés sans rpath. Résolution du fix par analyse : `ldd` sur les plugins/libgs du runner + `nm -D` pour confirmer les symbols `dwfl_*` réellement appelés.
- Au runtime, `GST_PLUGIN_SYSTEM_PATH_1_0` ne liste que les dirs bundlés (pas de dirs système), les plugins de base (videoconvert, audioconvert, etc.) sont bundlés

**protonmediaconverter** (désactivé via patch) :
- GStreamer elements (`protonvideoconverter`, `protonaudioconverter`, `protonaudioconverterbin`, `protondemuxer`) dans `dlls/winegstreamer/media-converter/`
- Conçus pour Steam : interceptent les flux média, hashent les données, substituent avec des versions transcodées depuis un cache fozdb (Fossilize). Sans cache → substituent par des fichiers blank → vidéo coupée
- `wg_parser.c` a un mécanisme de fallback : 1er essai sans mediaconv → si échec (missing-plugin, state change failure) → retry avec mediaconv
- Le patch `disable_mediaconv_fallback.mypatch` désactive ce fallback : "Proton video converter" est toujours skippé, pas de retry avec `use_mediaconv=true`
- Conséquence : si le 1er essai (decodebin normal) échoue, la vidéo ne joue pas au lieu d'être substituée par un blank
- Les variables MEDIACONV_* et STEAM_COMPAT_TRANSCODED_MEDIA_PATH ne sont PAS settées dans le launcher — les éléments protonmediaconverter ne peuvent pas fonctionner sans
- Portée : gwine

**FAudio** (XAudio reimplementation) :
- Wine 11 (arbre Valve) a FAudio **builtin dans les PE DLLs** (xaudio2_*.dll, xactengine*.dll, x3daudio*.dll) — pas de `.so` externe
- Le builtin FAudio utilise `FAudio_INTERNAL_DecodeWMAMF` → Media Foundation → winedmo/FFmpeg pour le décodage WMA, mais cette chaîne ne fonctionne pas pour XAudio2
- **Workaround** : installer `xact` + `xact64` via winetricks (DLLs natives Microsoft avec décodeur WMA intégré)
- gwine (mainline) : FAudio est un `.so` séparé linkant contre GStreamer → WMA marche via gst-libav système → pas de workaround nécessaire
- Le `.so` FAudio bundlé et `--with-faudio` ont été retirés : inutiles pour gwine (FAudio est builtin)
- Portée : gwine

## Problèmes connus (Fedora 43/44 container)

### Renommages de packages Fedora 43/44
- `zlib-devel` → `zlib-ng-compat-devel` (zlib-ng transition)
- `SDL2-devel` → `sdl2-compat-devel` (Fedora 43 SDL3 migration)
- `vulkan-devel` → `vulkan-loader-devel` + `vulkan-headers`
- `libudev-devel` → `systemd-devel`
- `libmpg123-devel` → `mpg123-devel`
- `wget` → `wget2`
- `python-pefile` → `python3-pefile`

### Packages supprimés de Fedora 43/44
- `fontpackages-devel` — obsolète
- `mesa-libGLU-devel` — retiré de Fedora 43
- `libpng-static.x86_64` — retiré
- `libXxf86dga-devel` — retiré

### Conflits .gir i686/x86_64
Certains packages i686 installent les mêmes fichiers `.gir` dans `/usr/share/gir-1.0/` que leur contrepartie x86_64. `rpm` refuse d'écraser. Solution : télécharger les RPMs et forcer l'install avec `rpm -ivh --replacefiles --nodeps` (install, PAS upgrade — `rpm -Uvh` remplace le package x86_64 et supprime ses `.pc`).

Packages concernés : `glib2-devel.i686`, `gstreamer1-devel.i686`, `gstreamer1-plugins-base-devel.i686`, `gtk3-devel.i686`

**Ordre d'installation important** : les packages x86_64 (`gstreamer1-devel`, `gstreamer1-plugins-base-devel`, `gtk3-devel`) doivent être installés AVANT les i686. Sinon le conflit libstdc++ entre repos updates/fedora fait sauter les x86_64 par dnf.

### Autres problèmes
- **`libgphoto2-devel`** : échec à l'install (conflit systemd/lockdev dans le container). Skip — Wine se compile sans.
- **`libavformat-free-devel`** + `.i686` : provoque un conflit `noopenh264`/`openh264` entre i686 et x86_64. On build notre propre FFmpeg donc pas besoin.
- **`--allowerasing`** : NE JAMAIS utiliser ce flag dnf dans le container. Il peut supprimer des packages critiques (glibc, util-linux) et casser le toolchain 32-bit.
- **systemd-standalone-tmpfiles** : présent dans le container de base, conflit avec le paquet systemd. Ne pas tenter d'installer systemd avec `--allowerasing`.
- **Toolchain 32-bit** : les packages `glibc-devel.i686`, `libgcc.i686`, `libstdc++-devel.i686` doivent être installés AVANT le build FFmpeg 32-bit. Les `.pc` et `ldconfig` doivent être configurés avant le configure Wine.
- **`non-makepkg-build.sh` appelle `exit`** : tue le shell parent. Workaround : subshell `( yes | ./non-makepkg-build.sh ) || true`.
- **`meson` disparaît après les installs i686** : en réalité, `meson` restait installé. Le vrai problème était `rpm -Uvh` (upgrade) qui remplaçait les packages x86_64 par i686, supprimant les `.pc` x86_64 de `/usr/lib64/pkgconfig/`. Fix : `rpm -ivh` (install, pas upgrade).

### winegstreamer.so 32-bit manquant — CAUSE RACINE ET FIX

Wine's `configure` **override `PKG_CONFIG_LIBDIR`** pour le build 32-bit (ligne 6544) : `PKG_CONFIG_LIBDIR=${PKG_CONFIG_LIBDIR:-/usr/lib/i386-linux-gnu/pkgconfig:/usr/lib32/pkgconfig:/usr/lib/pkgconfig:/usr/share/pkgconfig}`. Cela **remplace** le chemin de recherche par défaut (qui inclut `/usr/lib64/pkgconfig/`), donc les dépendances transitives (orc, sysprof, libffi, pcre2, gudev, gbm, xcb, elfutils, xau, libudev, libzstd, libcap) ne sont pas trouvées car leurs `.pc` sont seulement dans `/usr/lib64/pkgconfig/`. Résultat : `GSTREAMER_CFLAGS` vide → `gst/gst.h` pas trouvé → winegstreamer désactivé.

**Fix** : installer tous les packages i686 des dépendances transitives pour que leurs `.pc` atterrissent dans `/usr/lib/pkgconfig/` :
- `orc-devel.i686`, `sysprof-capture-devel.i686`, `libffi-devel.i686`, `pcre2-devel.i686`, `libgudev-devel.i686`, `mesa-libgbm-devel.i686`, `libxcb-devel.i686`, `elfutils-devel.i686`, `libXau-devel.i686`, `systemd-devel.i686`, `libzstd-devel.i686`, `libcap-devel.i686`, `libXdamage-devel.i686`, `libXtst-devel.i686`, `nettle-devel.i686`, `libmount-devel.i686`, `libselinux-devel.i686`, `libblkid-devel.i686`, `libatomic.i686`

## GStreamer monorepo — TERMINÉ

- Containerfile : build GStreamer monorepo 64+32 bit (meson) + .pc copiés + ldconfig
- CI workflow : étape "Build GStreamer for winegstreamer" + bundling plugins+libs+scanner + rpath
- test-build.sh : copie plugins+libs+scanner + `--set-rpath` (pas `--force-rpath` !) + rpath winegstreamer.so + `--no-cache` support
- winegstreamer.so 32-bit : fix via les i686 transitive deps (libXdamage, libXtst, nettle, libmount, libselinux, libblkid, libatomic)

### glvideoflip manquant — RÉSOLU (via graphene)

**Symptôme** : jeux Unity 32-bit (ex: Bubsy the Woolies Strike Back) figent ~10s après le lancement. Erreur `winegstreamer: failed to create glvideoflip, are 32-bit GStreamer "base" plugins installed?`.

**Cause racine** : dans `subprojects/gst-plugins-base/ext/gl/meson.build`, la compilation de `gstglvideoflip.c` est conditionnelle à `graphene_dep.found()`. La bibliothèque `graphene-devel` n'était pas installée dans le container → `glvideoflip` absent du plugin `opengl` → `gst_element_factory_make("glvideoflip", NULL)` retourne NULL → le pipeline vidéo OpenGL échoue → jeu figé.

**Fix** :
- `Containerfile` : ajout `graphene-devel` + `graphene-devel.i686`
- `test-build.sh` + `build-gwine.yml` : bundling `libgraphene-1.0.so*` dans `gst-libs/` 32+64-bit pour le runtime
- Portée : gwine

## winegstreamer NV12 buffer size mismatch — EN COURS

**Symptôme** : vidéos H.264 (ex: Legend of Mana) affichent un écran noir, erreur en boucle :
```
videometa gstvideometa.c:424:default_map: plane 1, no memory at offset 2088960
default video-frame.c:168:gst_video_frame_map_id: failed to map video frame plane 1
```

**Cause racine** : dans `dlls/winegstreamer/wg_transform.c`, fonction `wg_transform_push_data`, le GstBuffer de sortie est créé via `gst_buffer_new_wrapped_full` avec `maxsize=sample->max_size` et `size=sample->max_size` (quand `sample->stride != 0`). Pour du NV12 1920×1088 : `max_size=2 088 960` (plan Y seul) mais `sample->size=3 133 440` (Y+UV complet). Le `GstVideoMeta` ajouté ensuite décrit le plan UV à l'offset 2 088 960, qui est au-delà de la mémoire du buffer → `gst_buffer_find_memory` échoue.

Le bug est côté **input** (push des données encodées dans le pipeline GStreamer), pas côté output. L'erreur se manifeste côté output car `videoconvert` essaie de mapper le plan UV du buffer et échoue.

**Fix** (`winegstreamer_nv12_buffer_fix.mypatch`) :
- `maxsize` → `max((gsize)sample->max_size, (gsize)sample->size)` — garantit maxsize >= size
- `size` → toujours `sample->size` au lieu de `sample->stride ? sample->max_size : sample->size` — utilise la vraie taille des données

**Statut** : patch créé, s'applique proprement (0 fuzz) sur l'arbre Valve bleeding-edge. SELinux `:z` fix appliqué. **En attente de validation runtime**. Le patch contient un marqueur debug `[NV12 fix applied]` pour confirmer son application dans les logs.

**Portée** : gwine (CI + local).

**Note sur les patches wine-tkg** : `patch -Np1` rejette silencieusement les hunks avec fuzz > 0 quand exécuté dans un pipe `yes |`. Toujours vérifier avec `patch -p1 --dry-run` sur un clone de l'arbre cible. Générer le patch via `git diff` garantit un contexte exact.

**Note sur les volumes SELinux** : le volume `/patches` était monté avec `:ro` au lieu de `:ro,z`, ce qui causait un Permission denied silencieux. Le conteneur ne pouvait pas lire les patches, le `cp` échouait silencieusement (`2>/dev/null || true`), et le patch n'était jamais copié dans `wine-tkg-userpatches/`. Fix : `:ro,z` sur TOUS les volumes montés.

## winedmo — BSF PCM byte order reverse

wine-tkg (depuis commit cf068be) revert automatiquement le commit `063a29bc` (PCM big-endian BSF) pour les builds non-proton utilisant `non-makepkg-build.sh`. Ce revert supprime le BSF custom `ff_pcm_byte_order_reverse_bsf` qui utilise des APIs internes FFmpeg (`ff_bsf_get_packet`, `AVBSFInternal`) absentes de FFmpeg 7+/8+. Résultat : pas besoin de notre ancien patch `winedmo_ffmpeg8_compat.mypatch`, le build est compatible FFmpeg 8+ nativement. Le revert retire aussi le support big-endian PCM (acceptable pour le gaming).

Le commit 879a479 de wine-tkg set `_lib32name="lib"` + `_lib64name="lib"` pour Valve wine 11.0 → notre sed hack `--libdir` sur `_configure_args32` devient un no-op (les deux valent `lib`).

**Conséquence sur les paths du build** : avec `_lib32name="lib"` + `_lib64name="lib"`, le build 64-bit atterrit dans `lib/wine/x86_64-unix/` (pas `lib64/wine/x86_64-unix/`). Les scripts de packaging (`test-build.sh`, CI workflow) doivent détecter dynamiquement les chemins via `ls -d .../lib/wine/x86_64-unix .../lib64/wine/x86_64-unix 2>/dev/null | head -n 1` plutôt que hardcoder `lib64/`.

**`set -euo pipefail` dans le CONTAINER_SCRIPT** : incompatible avec les patterns `ls | head` et `grep | tail` utilisés dans le script. `ls` retourne exit 2 si un path n'existe pas, `pipefail` le propage, et `set -e` tue le script. Fix : remplacé par `set -u` dans le CONTAINER_SCRIPT, et utilisé des globs bash (`nullglob`) ou des boucles `for` + tests `-d` au lieu de `ls | head`.

## OpenCL — RÉSOLU (via patch)

Wine 11 ne set `OPENCL_LIBS` que sur macOS (`-framework OpenCL`), jamais sur Linux. Résultat : `opencl.so` est compilé mais linké sans `-lOpenCL` → `undefined reference to clGetPlatformInfo`. Le patch `opencl_linux_fix.mypatch` ajoute `AC_CHECK_LIB(OpenCL, clGetPlatformInfo)` dans le cas `*)` du `case $host_os` de `configure.ac`, set `OPENCL_LIBS="-lOpenCL"` si trouvé. wine-tkg exécute `autoreconf -fiv` après les userpatches, donc le `configure` est régénéré automatiquement.

- `ocl-icd-devel` + `ocl-icd-devel.i686` installés dans le container Fedora 44 (Containerfile + CI)
- Ne PAS ajouter `--without-opencl` dans les configure args (OpenCL est requis par certains émulateurs/games)
- Portée : gwine

## ICU 68 DLLs — RÉSOLU (via bundling)

Wine 11 (arbre Valve) fournit `icu.dll` comme DLL de forwarding vers `icuuc68.dll` et `icuin68.dll` (ICU 68 versionné). Ces DLLs Windows natives ne sont pas incluses dans Wine → erreur `module not found for forward 'icuuc68.u_charsToUChars_68'`. Les jeux .NET sont particulièrement affectés.

**Fix** : télécharger les ICU 68.2 Windows PE DLLs depuis unicode-org et les bundler dans le package :
- 64-bit (`icuuc68.dll`, `icuin68.dll`, `icudt68.dll`) → `lib64/wine/x86_64-windows/`
- 32-bit (`icuuc68.dll`, `icuin68.dll`, `icudt68.dll`) → `lib/wine/i386-windows/`
- Source : `https://github.com/unicode-org/icu/releases/download/release-68_2/`
- Portée : gwine

## Conventions de commits

Format : `[variant] type: message`

- variant : `gwine` ou `all`
- type : `feat`, `fix`, `chore`, `ci`
- Exemples : `[gwine] feat: add FFmpeg build for winedmo`, `[all] fix: correct rpath on winedmo.so`

## patchelf --force-rpath : NE JAMAIS utiliser sur winegstreamer.so

`patchelf --force-rpath` peut déplacer les sections `.init` et `.plt` du premier segment PT_LOAD (R+E, exécutable) vers le dernier (RW, non-exécutable). Sur un système avec NX (tous les CPU modernes), le code dans un segment non-exécutable crashe avec SIGSEGV au premier `call` via la PLT ou au `.init`.

**Symptôme** : `winegstreamer.dll` échoue à charger (`couldn't load in-process dll`) avec un crash à `winegstreamer.so + 0x198` (dans le padding avant `.text`, pas du code valide). Registre `EBX=5` (pointeur GOT corrompu car `.init` n'a jamais pu s'exécuter pour l'initialiser).

**Solution** :
1. Toujours essayer `patchelf --set-rpath` (sans `--force-rpath`) d'abord
2. Si le nouveau RPATH est plus long que l'ancien, `--set-rpath` échoue proprement sans corrompre l'ELF
3. Fallback `--force-rpath` uniquement en dernier recours, avec un avertissement visible

**Vérification** : après patchelf, vérifier que `.init` et `.plt` sont toujours dans le premier segment PT_LOAD (flags `R E`) :
```bash
readelf -S winegstreamer.so | grep -E "\.init|\.plt"
# Doit afficher des adresses < 0x10000 (premier segment), pas > 0x40000
```

## Ne pas tester les .so en standalone

Charger un `.so` via `ld-linux.so.2 /path/to/lib.so` **crash toujours** (SIGSEGV) car une bibliothèque partagée n'a pas de `main`. Ce n'est pas un bug — c'est le comportement normal. Pour tester un `.so`, il faut le charger via `dlopen()` dans un processus existant (ex: Wine).

## Langue

- Code et documentation en français
- Messages de commit en anglais
