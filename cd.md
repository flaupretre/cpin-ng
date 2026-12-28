# Déploiements (CD)

Deux modes :

- standard : utilise un chart générique fourni par le socle. Après avoir choisi un type d'application, le projet utilise la console pour renseigner un certain nombre de paramètres (ressources, ingress, autoscaling éventuel, etc). Ce formulaire génère le fichier 'values' passé au chart. Un mode permet d'éditer directement le fichier yaml (comme l'édition d'application dans argocd).

- expert : similaire au fonctionnement actuel : le projet fournit son repo chart et ses fichiers values.

En mode standard, une option permet d'activer le déploiement automatique des nouvelles versions.
