## Légende

### Options obligatoires
- Indiquées entre `<` et `>`. Par exemple : `<nom_dossier>`

### Options non obligatoires
- Indiquées entre `[` et `]`. Par exemple : `[options]`

## Systeme
- `pwd` : Afficher le répertoire de travail actuel.
- `cd <nom_dossier>` : Changer de répertoire.
- `ls [options]` : Lister les fichiers et dossiers dans le répertoire actuel.
- `mkdir <nom_dossier>` : Créer un nouveau dossier.
- `rm <nom_fichier>` : Supprimer un fichier.
- `rmdir <nom_dossier>` : Supprimer un dossier vide.

## Réseau
- `ping <adresse_ip_ou_nom>` : Tester la connectivité.
- `route` : Affiche et configure la table de routage.
- `ifconfig` : Configuration des interfaces.
- `netstat [options]` : Infos sur les connexions réseau.
- `traceroute <adresse_ip_ou_nom>` : Trajet des paquets.

## Distance
- `ssh utilisateur@adresse_ip` : Se connecte à distance à une machine.
- `scp fichier.txt utilisateur@adresse_ip` : Copie des fichiers de manière sécurisée vers une autre machine.
- `sftp utilisateur@adresse_ip_de_votre_voisin` : Transfert de fichiers interactif de manière sécurisée.

## Fichiers
- `touch <nom_fichier>` : Créer un nouveau fichier.
- `cp <source> <destination>` : Copier un fichier ou un dossier.
- `mv <source> <destination>` : Déplacer un fichier ou un dossier.
- `cat <nom_fichier>` : Afficher le contenu d'un fichier.
- `grep [options] <mot_clef> <nom_fichier>` : Rechercher un mot clé dans un fichier.
- `chmod [options] <permissions> <nom_fichier>` : Modifier les permissions d'un fichier.

## Processus
- `ps [options]` : Afficher les processus en cours d'exécution.
- `kill <pid>` : Terminer un processus en utilisant son ID de processus.