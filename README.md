# SendIna

Envoie des photos, des vidéos, des fichiers et du texte entre ton téléphone et ton ordinateur, **sur le même Wi-Fi**. Pas besoin d'Internet ni de compte, et aucune limite de taille.

SendIna fonctionne entre iPhone, Android, Mac, Windows et Linux, dans tous les sens. Elle échange aussi avec l'app [LocalSend](https://localsend.org).

## Télécharger

| Appareil | Fichier |
|---|---|
| **Android** (7.0 ou plus) | [SendIna-android.apk](https://github.com/adidiibou0218-ui/SendIna-Releases/releases/latest/download/SendIna-android.apk) |
| **Mac** (macOS 11 ou plus, puces Apple et Intel) | [SendIna-macos.zip](https://github.com/adidiibou0218-ui/SendIna-Releases/releases/latest/download/SendIna-macos.zip) |
| **Windows** 10 et 11 (64 bits) | [SendIna-windows-x64.zip](https://github.com/adidiibou0218-ui/SendIna-Releases/releases/latest/download/SendIna-windows-x64.zip) |
| **Linux** (64 bits) | [SendIna-linux-x64.tar.gz](https://github.com/adidiibou0218-ui/SendIna-Releases/releases/latest/download/SendIna-linux-x64.tar.gz) |
| **iPhone** | Bientôt sur TestFlight |

Toutes les versions et leurs notes sont dans la page [Releases](https://github.com/adidiibou0218-ui/SendIna-Releases/releases).

## Installer

### Android
1. Ouvre `SendIna-android.apk` sur le téléphone.
2. Autorise l'installation d'apps inconnues si Android le demande.
3. Si Play Protect affiche un avertissement, choisis **Installer quand même**.

Les fichiers reçus arrivent dans **Téléchargements/SendIna**.

### Mac
1. Ouvre `SendIna-macos.zip`, puis glisse **SendIna** dans **Applications**.
2. Au premier lancement, macOS bloque l'app, car elle n'est pas encore validée par Apple. Ouvre **Réglages Système > Confidentialité et sécurité**, puis clique sur **Ouvrir quand même** en bas de la page.
3. Autorise l'accès au réseau local et les connexions entrantes.

### Windows
1. Fais un clic droit sur `SendIna-windows-x64.zip`, puis **Extraire tout**. Lancer l'app directement depuis le zip ne marche pas.
2. Ouvre le dossier extrait et lance **SendIna.exe**.
3. Si Windows affiche « Windows a protégé votre ordinateur », clique sur **Informations complémentaires**, puis **Exécuter quand même**.
4. Autorise SendIna sur les **réseaux privés** quand le pare-feu le demande.

### Linux
```sh
tar -xzf SendIna-linux-x64.tar.gz
./SendIna/sendina
```
Il faut GTK 3, déjà présent sur la plupart des distributions.

## Utiliser SendIna

1. Connecte les deux appareils au **même Wi-Fi** et ouvre SendIna sur chacun.
2. Sur celui qui envoie, va dans l'onglet **Envoyer** et choisis des fichiers, des photos ou du texte.
3. Touche l'appareil de destination dans la liste.
4. Sur l'autre appareil, touche **Accepter**.

Pour envoyer vers un appareil qui n'a pas SendIna, choisis tes fichiers puis touche **Lien**. Ouvre l'adresse affichée, ou scanne le QR code, dans le navigateur de l'autre appareil.

## Ça ne marche pas ?

- **L'autre appareil n'apparaît pas** : vérifie que les deux sont sur le même Wi-Fi, sans VPN. Les Wi-Fi « invité », d'hôtel ou d'entreprise empêchent souvent les appareils de se voir. Essaie **Actualiser**, ou **Ajouter par adresse IP** avec l'adresse affichée dans l'onglet **Recevoir** de l'autre appareil.
- **Ordinateur avec un pare-feu** : SendIna utilise le port **53317** (TCP et UDP).
- Pour signaler un problème, ouvre une [issue](https://github.com/adidiibou0218-ui/SendIna-Releases/issues). Joins le journal de **Réglages > Journal technique**, que tu peux copier avec **Tout copier**.

## Vérifier un téléchargement

Chaque version publie un fichier `SHA256SUMS.txt`, qui contient l'empreinte de chaque fichier. Pour contrôler un fichier :

```sh
shasum -a 256 SendIna-android.apk     # Mac et Linux
certutil -hashfile SendIna-windows-x64.zip SHA256   # Windows
```

---

Ce dépôt contient seulement les versions prêtes à installer de SendIna.
