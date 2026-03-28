English - Español  - Françoise


English
What these scripts do in Puppy Linux and EasyOS
These scripts are designed to give the user fine-grained control over desktop drive icons in ROX-based systems such as Puppy Linux and EasyOS.
Their main purpose is simple:
    • show only the drive and partition icons you really want
    • hide unwanted disk icons from the desktop
    • keep the desktop cleaner, faster to read, and more ergonomic
    • make ROX pinboard behavior more controllable and predictable
Why this matters
In Puppy-family systems, desktop drive icons are not just visual decorations.
They are usually generated dynamically by the pup_event / frontend infrastructure and then placed onto the ROX pinboard.
That means the standard behavior is often:
    • all drives appear
    • all partitions appear
    • icons are regenerated automatically
    • manual removal is temporary because the system may recreate them
For users who want a minimalist desktop, a tray-first workflow, kiosk-like behavior, or simply less clutter, this becomes a real usability issue.
These scripts solve that problem.
How they work in Puppy Linux
In classic Puppy Linux, the original script works by combining two mechanisms:
1. Selection list of hidden devices
The script stores the devices that must be hidden in a file such as:
nodriveicons.txt
This file acts as a persistent ignore list.
2. Frontend patching
In Puppy, drive icons are often created through functions inside files such as:
/usr/local/pup_event/frontend_rox_funcs
or equivalent frontend helpers.
The script patches that logic so that, when Puppy generates desktop drive icons, it first checks the ignore list and skips selected drives or partitions.
Technical result in Puppy
This is the cleanest method because:
    • icons are prevented before they are created
    • regeneration respects the hidden list
    • persistence is more natural
    • less post-processing is needed
So in Puppy Linux, the script behaves like a true icon visibility manager integrated into the icon-generation pipeline.
How they work in EasyOS
EasyOS is related to Puppy, but internally it may use a different frontend structure.
That is exactly why a Puppy-oriented automatic patch can fail in EasyOS.
In EasyOS, the reliable method is often different:
1. Read the current ROX pinboard
The script works directly with:
/root/Choices/ROX-Filer/PuppyPin
This file contains the current desktop icon definitions.
2. Filter out selected drive entries
Instead of trying to alter the icon generator itself, the script removes the selected drive entries from PuppyPin.
For example, it can remove entries related to:
    • sda1
    • sdb2
    • nvme0n1p1
    • mounted paths like /mnt/sda1
3. Reload ROX pinboard
After editing the pinboard, the script reloads ROX so the icons disappear from the desktop immediately.
4. Reapply at startup
Because EasyOS can regenerate icons later, the script can install a small helper in:
/root/Startup
This helper reapplies the filtering on every boot or desktop start.
Technical result in EasyOS
In EasyOS, this makes the script more of a pinboard-level drive icon hider than a frontend patcher.
That is actually an advantage because it is:
    • more portable across EasyOS builds
    • less dependent on frontend internals
    • easier to maintain
    • easier to adapt between versions
What makes these scripts attractive
For users:
    • cleaner desktop
    • less visual noise
    • better ergonomics
    • more control over which drives are visible
    • useful for minimal, kiosk, RAM-only, or tray-centric setups
For developers:
    • shell-based
    • lightweight
    • reversible
    • no heavy dependencies
    • works with native Puppy/EasyOS mechanisms
    • easy to inspect, modify, and package as .pet
Technical highlights
These scripts typically:
    • use shell scripting
    • interact with ROX-Filer pinboard files
    • integrate with Puppy/EasyOS event logic
    • store hidden targets persistently
    • avoid heavy background daemons
    • remain compatible with low-resource systems
They are especially interesting because they address a long-standing UX issue in ROX desktops:
the difference between what the system can generate and what the user actually wants to see.
Why developers may find them interesting
This kind of tool is not just cosmetic. It is really about desktop policy control.
It opens the door to:
    • per-device visibility rules
    • selective desktop exposure
    • better support for multi-drive systems
    • cleaner workstation layouts
    • more advanced desktop management tools for Puppy/EasyOS
In other words, it turns a fixed desktop behavior into a configurable one.
A concise promotional description
Drive Icon Visibility Manager / EasyOS Drive Icon Hider is a lightweight shell tool for Puppy Linux and EasyOS that gives users precise control over which drive and partition icons appear on the ROX desktop. In Puppy it can integrate with the icon-generation frontend; in EasyOS it works directly at pinboard level for better compatibility. The result is a cleaner, more ergonomic, and more developer-friendly desktop.

Español
Qué hacen estos scripts en Puppy Linux y EasyOS
Estos scripts están diseñados para dar al usuario control fino sobre los iconos de discos del escritorio en sistemas basados en ROX como Puppy Linux y EasyOS.
Su objetivo principal es muy claro:
    • mostrar solo los iconos de discos y particiones que realmente interesan
    • ocultar los iconos no deseados del escritorio
    • mantener el escritorio más limpio, legible y ergonómico
    • hacer el comportamiento del pinboard de ROX más controlable y predecible
Por qué esto es importante
En los sistemas de la familia Puppy, los iconos de unidades no son solo decoración visual.
Normalmente se generan dinámicamente mediante la infraestructura pup_event / frontend y luego se colocan en el pinboard de ROX.
Eso significa que el comportamiento estándar suele ser:
    • aparecen todos los discos
    • aparecen todas las particiones
    • los iconos se regeneran automáticamente
    • borrarlos a mano suele ser temporal porque el sistema puede recrearlos
Para usuarios que quieren un escritorio minimalista, un flujo de trabajo centrado en la bandeja, un entorno tipo kiosco o simplemente menos ruido visual, esto se convierte en un problema real de usabilidad.
Estos scripts resuelven ese problema.
Cómo funcionan en Puppy Linux
En Puppy Linux clásico, el script original combina dos mecanismos:
1. Lista de selección de dispositivos ocultos
El script guarda los dispositivos que deben ocultarse en un archivo como:
nodriveicons.txt
Ese archivo actúa como una lista persistente de exclusión.
2. Parcheo del frontend
En Puppy, los iconos de discos suelen generarse a través de funciones dentro de archivos como:
/usr/local/pup_event/frontend_rox_funcs
o archivos equivalentes del frontend.
El script modifica esa lógica para que, cuando Puppy genere los iconos del escritorio, primero consulte la lista de exclusión y salte los discos o particiones seleccionados.
Resultado técnico en Puppy
Este es el método más limpio porque:
    • los iconos se bloquean antes de crearse
    • la regeneración respeta la lista de ocultación
    • la persistencia es más natural
    • se necesita menos postprocesado
Por tanto, en Puppy Linux el script actúa como un verdadero gestor de visibilidad de iconos integrado en el flujo de generación.
Cómo funcionan en EasyOS
EasyOS está emparentado con Puppy, pero internamente puede usar una estructura frontend distinta.
Por eso un parche automático pensado para Puppy puede fallar en EasyOS.
En EasyOS, el método fiable suele ser otro:
1. Leer el pinboard actual de ROX
El script trabaja directamente con:
/root/Choices/ROX-Filer/PuppyPin
Ese archivo contiene las definiciones actuales de iconos del escritorio.
2. Filtrar las entradas de discos seleccionadas
En vez de modificar directamente el generador de iconos, el script elimina de PuppyPin las entradas correspondientes a los discos seleccionados.
Por ejemplo, puede quitar entradas relacionadas con:
    • sda1
    • sdb2
    • nvme0n1p1
    • rutas montadas como /mnt/sda1
3. Recargar el pinboard de ROX
Después de editar el pinboard, el script recarga ROX para que los iconos desaparezcan inmediatamente.
4. Reaplicar al inicio
Como EasyOS puede regenerar iconos más tarde, el script puede instalar un pequeño helper en:
/root/Startup
Ese helper vuelve a aplicar el filtrado en cada arranque o inicio del escritorio.
Resultado técnico en EasyOS
En EasyOS, esto convierte al script más en un ocultador de iconos a nivel de pinboard que en un parcheador del frontend.
Y eso en realidad es una ventaja, porque es:
    • más portable entre builds de EasyOS
    • menos dependiente de detalles internos del frontend
    • más fácil de mantener
    • más fácil de adaptar entre versiones
Qué hace atractivos a estos scripts
Para usuarios:
    • escritorio más limpio
    • menos ruido visual
    • mejor ergonomía
    • más control sobre qué unidades se ven
    • útil en configuraciones minimalistas, tipo kiosco, RAM-only o centradas en la bandeja
Para desarrolladores:
    • están hechos en shell
    • son ligeros
    • son reversibles
    • no añaden dependencias pesadas
    • trabajan con mecanismos nativos de Puppy/EasyOS
    • son fáciles de inspeccionar, modificar y empaquetar como .pet
Puntos técnicos destacados
Estos scripts suelen:
    • usar shell scripting
    • interactuar con los archivos del pinboard de ROX-Filer
    • integrarse con la lógica de eventos de Puppy/EasyOS
    • guardar de forma persistente los objetivos ocultos
    • evitar demonios pesados en segundo plano
    • seguir siendo compatibles con sistemas de pocos recursos
Son especialmente interesantes porque resuelven un problema clásico de UX en escritorios ROX:
la diferencia entre lo que el sistema puede generar y lo que el usuario realmente quiere ver.
Por qué pueden interesar a desarrolladores
Este tipo de herramienta no es solo cosmética. En realidad trata sobre control de políticas del escritorio.
Abre la puerta a:
    • reglas de visibilidad por dispositivo
    • exposición selectiva en el escritorio
    • mejor soporte para sistemas con muchos discos
    • layouts de trabajo más limpios
    • herramientas más avanzadas de gestión del escritorio en Puppy/EasyOS
Es decir, convierte un comportamiento fijo del escritorio en uno configurable.
Descripción promocional breve
Drive Icon Visibility Manager / EasyOS Drive Icon Hider es una herramienta ligera en shell para Puppy Linux y EasyOS que ofrece control preciso sobre qué iconos de discos y particiones aparecen en el escritorio ROX. En Puppy puede integrarse con el frontend de generación de iconos; en EasyOS trabaja directamente sobre el pinboard para mayor compatibilidad. El resultado es un escritorio más limpio, ergonómico y amigable para usuarios avanzados y desarrolladores.

Français
Ce que font ces scripts dans Puppy Linux et EasyOS
Ces scripts sont conçus pour donner à l’utilisateur un contrôle précis sur les icônes de disques du bureau dans les systèmes basés sur ROX comme Puppy Linux et EasyOS.
Leur objectif principal est simple :
    • n’afficher que les icônes de disques et de partitions réellement utiles
    • masquer les icônes de disques non désirées sur le bureau
    • garder un bureau plus propre, plus lisible et plus ergonomique
    • rendre le comportement du pinboard de ROX plus contrôlable et prévisible
Pourquoi c’est important
Dans les systèmes de la famille Puppy, les icônes de lecteurs ne sont pas de simples éléments décoratifs.
Elles sont généralement générées dynamiquement par l’infrastructure pup_event / frontend, puis placées sur le pinboard ROX.
Cela signifie que le comportement standard est souvent le suivant :
    • tous les disques apparaissent
    • toutes les partitions apparaissent
    • les icônes sont régénérées automatiquement
    • leur suppression manuelle est temporaire, car le système peut les recréer
Pour les utilisateurs qui veulent un bureau minimaliste, un flux de travail centré sur la barre ou le tray, un mode kiosque ou simplement moins de désordre visuel, cela devient un vrai problème d’ergonomie.
Ces scripts résolvent ce problème.
Fonctionnement dans Puppy Linux
Dans Puppy Linux classique, le script d’origine combine deux mécanismes :
1. Liste des périphériques à masquer
Le script enregistre les périphériques à masquer dans un fichier tel que :
nodriveicons.txt
Ce fichier agit comme une liste d’exclusion persistante.
2. Patch du frontend
Dans Puppy, les icônes de disques sont souvent générées par des fonctions dans des fichiers comme :
/usr/local/pup_event/frontend_rox_funcs
ou d’autres helpers équivalents du frontend.
Le script modifie cette logique afin que, lorsque Puppy génère les icônes du bureau, il consulte d’abord la liste d’exclusion et ignore les disques ou partitions sélectionnés.
Résultat technique dans Puppy
C’est la méthode la plus propre parce que :
    • les icônes sont bloquées avant leur création
    • la régénération respecte la liste de masquage
    • la persistance est plus naturelle
    • moins de post-traitement est nécessaire
Ainsi, dans Puppy Linux, le script agit comme un véritable gestionnaire de visibilité des icônes intégré à la chaîne de génération.
Fonctionnement dans EasyOS
EasyOS est proche de Puppy, mais il peut utiliser en interne une structure frontend différente.
C’est exactement pour cela qu’un patch automatique conçu pour Puppy peut échouer dans EasyOS.
Dans EasyOS, la méthode fiable est souvent différente :
1. Lire le pinboard actuel de ROX
Le script travaille directement avec :
/root/Choices/ROX-Filer/PuppyPin
Ce fichier contient les définitions actuelles des icônes du bureau.
2. Filtrer les entrées de disques sélectionnées
Au lieu de modifier directement le générateur d’icônes, le script supprime de PuppyPin les entrées correspondant aux disques sélectionnés.
Par exemple, il peut supprimer les entrées liées à :
    • sda1
    • sdb2
    • nvme0n1p1
    • des chemins montés comme /mnt/sda1
3. Recharger le pinboard ROX
Après modification du pinboard, le script recharge ROX afin que les icônes disparaissent immédiatement du bureau.
4. Réappliquer au démarrage
Comme EasyOS peut régénérer les icônes plus tard, le script peut installer un petit helper dans :
/root/Startup
Ce helper réapplique le filtrage à chaque démarrage ou lancement du bureau.
Résultat technique dans EasyOS
Dans EasyOS, cela fait du script un masqueur d’icônes au niveau du pinboard plutôt qu’un patch du frontend.
Et c’est en réalité un avantage, car cette approche est :
    • plus portable entre différentes builds EasyOS
    • moins dépendante des détails internes du frontend
    • plus facile à maintenir
    • plus facile à adapter selon les versions
Ce qui rend ces scripts attractifs
Pour les utilisateurs :
    • bureau plus propre
    • moins de bruit visuel
    • meilleure ergonomie
    • plus de contrôle sur les unités visibles
    • utile pour les configurations minimalistes, kiosque, RAM-only ou orientées tray
Pour les développeurs :
    • écrits en shell
    • légers
    • réversibles
    • sans dépendances lourdes
    • basés sur les mécanismes natifs de Puppy/EasyOS
    • faciles à inspecter, modifier et empaqueter en .pet
Points techniques importants
Ces scripts :
    • utilisent le shell scripting
    • interagissent avec les fichiers de pinboard de ROX-Filer
    • s’intègrent à la logique d’événements de Puppy/EasyOS
    • stockent de façon persistante les cibles à masquer
    • évitent les démons lourds en arrière-plan
    • restent compatibles avec les systèmes modestes en ressources
Ils sont particulièrement intéressants parce qu’ils résolvent un vieux problème d’UX des bureaux ROX :
la différence entre ce que le système peut générer et ce que l’utilisateur veut réellement voir.
Pourquoi cela peut intéresser les développeurs
Ce type d’outil n’est pas simplement cosmétique. Il s’agit en fait de contrôle de la politique du bureau.
Il ouvre la voie à :
    • des règles de visibilité par périphérique
    • une exposition sélective sur le bureau
    • une meilleure prise en charge des systèmes multi-disques
    • des postes de travail plus propres
    • des outils plus avancés de gestion du bureau pour Puppy/EasyOS
Autrement dit, il transforme un comportement fixe du bureau en comportement configurable.
Description promotionnelle courte
Drive Icon Visibility Manager / EasyOS Drive Icon Hider est un outil shell léger pour Puppy Linux et EasyOS qui donne un contrôle précis sur les icônes de disques et de partitions affichées sur le bureau ROX. Dans Puppy il peut s’intégrer au frontend de génération d’icônes ; dans EasyOS il agit directement au niveau du pinboard pour une meilleure compatibilité. Le résultat est un bureau plus propre, plus ergonomique et plus intéressant pour les utilisateurs avancés comme pour les développeurs.
