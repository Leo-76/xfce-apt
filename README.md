# xfce-apt : depot apt de kits macOS pour XFCE

Paquets : `xfce-macos-1`, `xfce-macos-2`, `xfce-macos-3`. Chacun installe une commande `/usr/bin/xfce-macos-N`
(`info | fetch | install | remove`). Aucun fichier d'original n'est embarque : ils sont telecharges a l'usage.

Depot **signe** (GPG ed25519, `InRelease` + `Release.gpg`). Empreinte : `4049 47D7 6CF0 31E6 1D1D  AE98 2EB8 B460 33C2 FD02`.

    sudo mkdir -p /etc/apt/keyrings
    sudo curl -fsSL https://leo-76.github.io/xfce-apt/xfce-apt.gpg -o /etc/apt/keyrings/xfce-apt.gpg
    echo "deb [signed-by=/etc/apt/keyrings/xfce-apt.gpg] https://leo-76.github.io/xfce-apt ./" | sudo tee /etc/apt/sources.list.d/leo.list
    sudo apt update && sudo apt install xfce-macos-3
    sudo apt install xpkg        # gestionnaire CLI 0.2 (signature Ed25519)

Teste : construction sur Debian, `apt-get install` / `remove` des 3 paquets depuis une source `file:`.
Teste aussi : `apt update` / `apt install` via HTTPS (Pages) ; rendu sous XFCE 4 (Debian 13, Plank, X11).
Non teste : menu global (le plugin `appmenu` n'existe pas dans Debian 13 : remplace par le menu Applications).

## Rendu

Apres `xfce-macos-1/2/3 install` : fond Ventura, barre du haut, dock Plank a 5 icones (Fichiers, Terminal, Navigateur, Recherche, Reglages).
Plank exige `XDG_SESSION_TYPE=x11` dans l'environnement de session.

![rendu](captures/rendu-xfce.png)

Thunar et terminal (paquet `xfce-macos-3` installe) :

![apps](captures/apps.png)

Reglages :

![reglages](captures/reglages.png)

Note : le fond Ventura n'est applique que si `xfce-macos-3 install` est lance dans une session XFCE ouverte (il utilise `xfconf-query`). Installe hors session, le fond reste celui par defaut.
