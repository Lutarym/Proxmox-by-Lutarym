# Proxmox VE by Lutarym

[English](README.md) · [Deutsch](README.de.md) · **Français** · [日本語](README.ja.md)

Intégration Home Assistant pour Proxmox VE. Elle surveille les nœuds, les machines virtuelles, les conteneurs LXC et les stockages, et permet de commander les invités.

L’interface est disponible en allemand, anglais, français et japonais.

## Les données sont-elles à jour ?

L’API Proxmox ne possède pas de mécanisme push pour les données des ressources. Il n’existe ni WebSocket ni abonnement à des événements par lequel Proxmox transmettrait de lui-même des valeurs à Home Assistant. Cette intégration interroge donc les valeurs à intervalle fixe (polling).

Intervalle par défaut : 30 secondes, réglable entre 5 et 3600 secondes.

Concrètement :

* Un changement d’état d’une VM apparaît dans Home Assistant en moyenne après un demi-intervalle, au plus tard après un intervalle complet.
* Après l’appui sur un bouton de commande, les données sont interrogées aussitôt ; l’état est donc mis à jour sans attente.
* Les valeurs CPU fournies par Proxmox sont déjà des moyennes issues de son système RRD, et non des valeurs instantanées. Un intervalle très court ne les rend pas plus précises, il augmente seulement la charge de l’hôte Proxmox.

Moins de 10 secondes est rarement utile.

## Installation

### Avec HACS

1. Ouvrir HACS, le menu en haut à droite, puis *Dépôts personnalisés*
2. Saisir l’URL `https://github.com/Lutarym/Proxmox-by-Lutarym`, catégorie *Intégration*
3. Rechercher *Proxmox VE by Lutarym* et l’installer
4. Redémarrer Home Assistant

### Manuelle

Copier le dossier `custom_components/lutarym_proxmox` dans votre répertoire `config` afin que le chemin `config/custom_components/lutarym_proxmox/manifest.json` existe. Redémarrer ensuite Home Assistant.

## Créer un jeton API dans Proxmox

Un jeton est préférable à un mot de passe : aucun renouvellement de ticket n’est nécessaire et les droits peuvent être strictement limités.

1. Dans Proxmox, créer un utilisateur sous *Datacenter, Permissions, Users*, par exemple `homeassistant` dans le realm `pve`
2. Sous *Datacenter, Permissions, API Tokens*, cliquer sur *Add*, choisir l’utilisateur et saisir un ID de jeton, par exemple `ha`
3. Décocher *Privilege Separation*, sinon le jeton n’hérite d’aucun droit
4. Copier immédiatement le secret affiché, il n’est montré qu’une seule fois
5. Sous *Datacenter, Permissions*, attribuer à l’utilisateur le rôle `PVEAuditor` sur le chemin `/`

`PVEAuditor` suffit pour la simple lecture. Les boutons de commande nécessitent en plus `VM.PowerMgmt`.

## Configuration dans Home Assistant

Sous *Paramètres, Appareils et services, Ajouter une intégration*, rechercher *Proxmox VE by Lutarym*. La configuration comporte trois étapes.

### Étape 1, connexion

| Champ | Signification | Par défaut |
| --- | --- | --- |
| Hôte ou adresse IP | IP ou nom d’hôte, sans `https://` | |
| Port | Port de l’interface web de Proxmox | 8006 |
| Nom d’utilisateur | sans le realm, donc `homeassistant` et non `homeassistant@pve` | |
| Realm | `pam` pour les utilisateurs système locaux, `pve` pour les utilisateurs créés dans Proxmox | pam |
| Authentification | Jeton API ou mot de passe | Jeton API |
| ID du jeton et secret du jeton | pour la connexion par jeton | |
| Mot de passe | pour la connexion par mot de passe | |
| Vérifier le certificat SSL | à décocher pour un certificat autosigné | activé |
| Délai d’attente | Secondes d’attente d’une réponse avant qu’une requête soit considérée comme échouée. À augmenter pour des hôtes distants ou très chargés. | 20 s |

### Étape 2, ressources

L’intégration lit tous les nœuds, VM, conteneurs et stockages existants.

| Champ | Signification | Par défaut |
| --- | --- | --- |
| Nœuds, machines virtuelles, conteneurs LXC, stockages | Seules les ressources cochées sont interrogées et créées comme appareils. | toutes |
| Ajouter automatiquement les nouvelles ressources | Voir plus bas « VM nouvelles et supprimées ». | activé |
| Inclure les modèles | Les modèles de VM et de conteneurs ne fonctionnent jamais et ne signalent aucune charge, leurs capteurs resteraient vides. | désactivé |

### Étape 3, interrogation et nettoyage

| Champ | Signification | Par défaut | Plage |
| --- | --- | --- | --- |
| Intervalle d’interrogation | Secondes entre deux requêtes. Détermine l’actualité des données, voir plus haut. | 30 s | 5 à 3600 |
| Conserver les ressources disparues pendant | Jours avant suppression, voir plus bas « VM nouvelles et supprimées ». | 14 j | 0 à 365 |
| Créer des boutons de commande | Démarrage, arrêt et redémarrage des VM et conteneurs. Nécessite le droit `VM.PowerMgmt`. À désactiver avec un jeton en lecture seule. | activé | |
| Récupérer les détails des nœuds | Fournit charge, attente IO, swap, système de fichiers racine et version du noyau. Coûte un appel API supplémentaire par nœud et par cycle. À désactiver pour les grands clusters. | activé | |
| Fenêtre des tâches échouées | Heures prises en compte par le capteur des tâches échouées. | 24 h | 1 à 720 |

### Modifier plus tard

Tout sauf les données de connexion se modifie avec *Configurer* sur l’intégration. Un menu y propose les deux parties *Ressources* et *Interrogation et nettoyage*. L’intégration se recharge après l’enregistrement.

Les données de connexion se modifient avec *Se réauthentifier*, que Home Assistant propose aussi de lui-même dès que Proxmox refuse les identifiants.

Si vous désactivez plus tard *Créer des boutons de commande*, les boutons existants ne disparaissent pas aussitôt du registre, mais sont affichés comme indisponibles. Ils peuvent y être supprimés à la main.

## VM nouvelles et supprimées

Si vous créez dans Proxmox une VM, un conteneur, un nœud ou un stockage, les entités correspondantes apparaissent d’elles-mêmes à la requête suivante. Aucun redémarrage ni rechargement de l’intégration n’est nécessaire. Avec un intervalle de 30 secondes, cela prend donc une demi-minute au plus.

Si une ressource disparaît, son appareil n’est pas supprimé aussitôt, mais d’abord seulement marqué. L’appareil et les entités ne sont retirés que si elle ne revient pas pendant la durée de conservation réglée. La valeur par défaut est de 14 jours, réglable entre 0 et 365.

Ainsi, une migration vers un autre nœud, une restauration depuis une sauvegarde ou une maintenance prolongée ne font perdre ni l’historique ni les liens avec les automatisations. Si la ressource revient dans le délai, le marquage est levé et les entités sont simplement de nouveau disponibles.

Le délai est enregistré dans Home Assistant et se poursuit après un redémarrage ; un redémarrage ne le prolonge donc pas. L’export de diagnostic indique sous `pending_removal` les ressources marquées et le nombre de jours restants.

Si une requête échoue, par exemple parce que l’hôte Proxmox redémarre, rien n’est marqué ni supprimé. Seule une requête réussie qui ne contient plus la ressource déclenche le délai.

Avec la valeur 0, la suppression a lieu dès la première requête réussie sans la ressource.

Le comportement dépend de l’option *Ajouter automatiquement les nouvelles ressources* :

**Activée, par défaut.** Ce que vous décochez dans la sélection est exclu durablement. Tout le reste est surveillé, y compris ce qui est créé plus tard. Pour ne pas voir une VM donnée, décochez-la sous *Configurer* ; son appareil disparaît à la requête suivante.

**Désactivée.** Seules les ressources explicitement cochées sont surveillées. Une nouvelle VM reste invisible jusqu’à ce que vous l’ajoutiez sous *Configurer*. C’est utile si des VM éphémères, que Home Assistant ne doit pas voir, sont créées régulièrement sur l’hôte.

Si une VM a été retirée après la durée de conservation et réapparaît plus tard avec le même VMID, elle est traitée comme une nouvelle ressource et reçoit de nouvelles entités.

## Entités

### Nœud

CPU, cœurs CPU, mémoire en pourcentage et en octets, disque en pourcentage et en octets, charge sur 1, 5 et 15 minutes, attente IO, swap, système de fichiers racine, version du noyau, version de Proxmox, dernier démarrage, état en ligne.

### Machine virtuelle et conteneur

CPU, cœurs CPU, mémoire en pourcentage et en octets, disque en pourcentage et en octets, données lues et écrites, données réseau reçues et envoyées, dernier démarrage, état en texte, état de fonctionnement.

### Stockage

Occupation en pourcentage, utilisé, libre, total, indicateur de problème.

### Cluster

Tâches échouées des dernières 24 heures, avec les dix dernières erreurs en attribut.

### Commande

Pour les VM : démarrer, arrêt propre, arrêt forcé, redémarrer, réinitialiser, suspendre, reprendre.
Pour les conteneurs : démarrer, arrêt propre, arrêt forcé, redémarrer.

Les boutons sont masqués s’ils n’ont pas de sens dans l’état actuel. Le bouton de démarrage n’est pas utilisable quand la VM fonctionne, ni le bouton d’arrêt quand elle est arrêtée. Les modèles ne reçoivent pas de boutons utilisables.

Certaines entités sont volontairement créées désactivées, comme réinitialiser et suspendre ainsi que les tailles totales. Elles peuvent être activées dans les paramètres des entités.

## Limites connues

* **L’occupation du disque des VM QEMU est toujours 0.** Proxmox ne connaît pas l’occupation à l’intérieur d’une VM tant que l’agent invité QEMU ne fournit pas de données. C’est le comportement de l’API Proxmox, pas une erreur de l’intégration. Pour les conteneurs LXC et les stockages, la valeur est correcte.
* **Les compteurs réseau et disque reviennent à 0** quand un invité redémarre. Ils comptent à partir du démarrage de l’invité, et non de l’hôte. Les capteurs sont donc déclarés comme `total_increasing` pour que les statistiques de Home Assistant traitent correctement la remise à zéro.
* **Les températures et valeurs S.M.A.R.T.** ne sont pas lues. Elles ne sont accessibles par l’API qu’avec des droits élevés et, selon le matériel, de façon peu fiable.
* Un nœud hors ligne ne fournit pas d’état détaillé. La charge, le swap et la version du noyau sont alors *indisponibles*, les valeurs de base issues du cluster restent présentes.

## Dépannage

**Identifiants refusés.** Saisir le nom d’utilisateur sans le realm et choisir le realm séparément. Vérifier que *Privilege Separation* a été décoché à la création du jeton et qu’un rôle est attribué à l’utilisateur sur le chemin `/`.

**Serveur injoignable.** Avec un certificat autosigné, décocher *Vérifier le certificat SSL*. Contrôler le port, 8006 par défaut.

**Les boutons ne réagissent pas.** Il manque `VM.PowerMgmt` à l’utilisateur. Avec `PVEAuditor` seul, seule la lecture est possible.

**Aucune valeur.** Vérifier sous *Configurer* que la ressource concernée est sélectionnée.

Pour signaler une erreur, l’export de diagnostic de l’intégration est utile. Les identifiants y sont masqués.

## Tests

Le dossier `tests` contient cinq scripts qui vérifient l’intégration avec un serveur Proxmox simulé, sans serveur réel.

```
python3 -m venv .venv
.venv/bin/pip install homeassistant proxmoxer
.venv/bin/python tests/test_integration.py
.venv/bin/python tests/test_entities.py
.venv/bin/python tests/test_dynamic.py
.venv/bin/python tests/test_grace.py
.venv/bin/python tests/test_options.py
```

Ils vérifient entre autres la construction des appels API, le traitement des données, l’effet des listes d’inclusion et d’exclusion, le calcul de toutes les valeurs des capteurs y compris les cas limites, l’unicité des identifiants d’entités, la correspondance des erreurs HTTP et l’exhaustivité des traductions.

`test_dynamic.py` couvre les ajouts ultérieurs : nouvelle VM, nouveau conteneur, nouveau nœud, nouveau stockage, aucun doublon lors de requêtes répétées, et rien n’est créé quand une requête échoue.

`test_options.py` couvre les paramètres de configuration : chaque champ figure dans l’une des trois étapes, aucun n’est demandé deux fois, chaque valeur par défaut respecte ses limites, les valeurs existantes sont correctement préremplies, les secrets ne le sont jamais, et chaque option a un effet mesurable, par exemple la requête détaillée sur le nombre d’appels API.

`test_grace.py` couvre la durée de conservation avec une horloge simulée : marquage à la disparition, aucune suppression juste avant l’échéance, suppression ensuite, retour dans le délai, poursuite du délai après un redémarrage, suppression immédiate avec 0 jour, et aucun effet en cas de connexion perturbée.

## Prérequis

Home Assistant 2024.11 ou plus récent, Proxmox VE 7 ou 8, `proxmoxer` 2.3.0 est installé automatiquement.

## Licence

GNU General Public License v3.0 (GPL-3.0), voir LICENSE
