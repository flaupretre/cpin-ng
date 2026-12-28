
# Composants

![(le PNG contient sa source XML et peut s'ouvrir avec DrawIO)](img/cpin-components.drawio.png)

Note : certains de ces composants sont installés une seule fois par cluster (dans le cas de l'installation de plusieurs instances DSO sur un même cluster). \<A préciser>

## Console

Point d'entrée unique (API et GUI). Les GUI des outils 'argo, harbor, etc) sont accédés via la console (iframe ? à déterminer).

## Postgresql / CNPG

SGBD

## Keycloak

Authentification, provider OIDC.

Fédération d'identité sur annuaire externe.

Accédé depuis :

- TODO

## Vault

Contient toutes les données sensibles (DSO et projets).

Accès :

- en écriture :
  - console
  - proc d'installation
- en lecture :
  - External secrets
  - ArgoCD
  - ... TODO

Evolution possible : rendre vault optionnel et remplaçable par un secrets manager externe, genre 'AWS secrets manager'.

## ArgoCD

Déploie sur les clusters d'application :

- les pré-requis (ESO, Kyverno)
- les applications (via appset)

Inclut 'ArgoCD Image Updater' pour permettre le déploiement automatique des nouvelles versions des projets.

Note : suppression de VSO, remplacé par ESO.

## Forgejo

Repositories git

Deux types de repo :

- Repos 'techniques' écrits par la proc d'install ou par la console
- Repos 'librairies' de charts ou ci gérés par le socle
- Repos miroir des codes applicatifs et/ou charts.

Modes de mirroring :

- pull : défaut. Nécessite un repo accessible depuis le cluster DSO

- push : pour repos non accessibles. Nécessitera un repo intermédiaire accessible depuis l'extérieur et depuis le cluster DSO (pas de push direct sur git DSO).

Seuls la console et le mécanisme de mirroring peuvent écrire dans les repos git (avec chacun des droits restreints à des emplacements spécifiques).

## Tekton

Pipelines de build

## Shipwright

Pipelines de build pré-définis ([plus d'infos ici](https://github.com/shipwright-io/build))

Permet de supporter plusieurs types de construction d'image (buildkit, buildah, buildpacks, kaniko, source to image, etc...)

## Harbor

Registry d'image de conteneurs

Deux types d'images :

- Images issues d'un build tekton/shipwright
- Images mirrorées à partir d'un repo externe. Ces images sont scannées et signées avant de pouvoir tourner sur les clusters applicatifs.

## Cosign

Signatures d'images

Une Clé différente pour chaque projet.

Kyverno ne doit accepter que des images :

- construites par ce projet
- ou mirrorées depuis une registry externe et signées par la procédure de mirroring

Les clés sont stockées dans le 'secrets manager'

## Trivy

Scanner de vulnérabilités.

Scanne les images et, potentiellement, d'autres éléments. Bloque les vulnérabilités considérées comme critiques et envoie des alertes.

## Grafana /observabilité

TODO

## External Secrets Operator (ESO)

Crée des secrets Kubernetes à partir du contenu du secrets manager.

Une instance sur chaque cluster applicatif. A confirmer mais probablement une instance également sur le cluster DSO.

## Kyverno

Admission controller

Une instance sur chaque cluster applicatif.

Vérifie un certain nombre de points avant d'autoriser la création de ressource sur le cluster Kube :

- signature des images : dans un namespace applicatif, on ne peut exécuter que des images provenant de la registry harbor et signées, soit avec la clé spécifique du projet, soit avec la clé de mirroring d'images.
- vérifications spécifiques à openshift (RunasUser, SecurityPolicy, etc). Désactivées si cluster target non openshift.

## Reloader

Permet de redémarrer automatiquement les deployments/statefulsets en cas de modification d'une congmap ou d'un secret qu'ils référencent.

Installé sur cluster DSO et cluster applicatifs.
