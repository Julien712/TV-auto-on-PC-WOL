# Ce script Bash pour Raspberry Pi surveille la présence de votre Smart TV sur le réseau et réveille automatiquement votre PC via un paquet Wake-on-LAN (WoL).

## Matériel Requis
- Serveur : Raspberry Pi (allumé 24/7)
- Cible : PC (WoL activé)
- Déclencheur : Smart TV (IP: 192.168.1.90)

## Installation

1. Dépendances :
```bash
sudo apt update && sudo apt install etherwake -y
```
2. Configurer les permissions :
- Le script doit pouvoir exécuter etherwake sans demander de mot de passe à chaque fois.
```bash
sudo visudo
```
Ajoutez cette ligne tout en bas du fichier :
- Remplacez `user` par votre nom d'utilisateur
```bash
user ALL=(ALL) NOPASSWD: /usr/sbin/etherwake
```
3. Création du script :
```bash
nano ~/tv_wol.sh
```
Copiez-collez le code suivant :
```bash
#!/bin/bash
TV_IP="192.168.1.90"
ODROID_MAC="00:1E:06:45:33:12"

WOL_SENT=0

while true; do
    # Ping une seule fois et récupère la sortie
    OUTPUT=$(ping -c 1 -W 5 $TV_IP 2>&1)

    if echo "$OUTPUT" | grep -q "64 bytes from $TV_IP"; then
        # La TV répond correctement
        if [ $WOL_SENT -eq 0 ]; then
            echo "$(date) : TV détectée allumée, envoi du WOL"
            sudo /usr/sbin/etherwake -i eth0 $ODROID_MAC
            WOL_SENT=1
        fi
    else
        # Tout autre cas : Destination Host Unreachable, timeout, sortie vide, etc.
        if [ $WOL_SENT -eq 1 ]; then
            echo "$(date) : TV éteinte ou non joignable, reset du flag WOL"
        fi
        WOL_SENT=0
    fi

    sleep 3
done
```
Rendez-le exécutable :
```bash
chmod +x ~/tv_wol.sh
```

4. Lancement automatique au démarrage :
Pour que le script se lance tout seul après un redémarrage du Raspberry Pi :
- Ouvrez la configuration crontab :
```bash
crontab -e
```
- Ajoutez cette ligne à la fin du fichier :
```bash
@reboot /home/wark/tv_wol.sh &
```

## Commandes utiles
- Vérifier : `ps aux | grep tv_wol.sh`
- Arrêter : `pkill -f tv_wol.sh`
- Test manuel : `sudo etherwake -i eth0 00:1E:06:45:33:12`
