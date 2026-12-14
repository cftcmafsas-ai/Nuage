# Univers Nuage

Interface unique de consultation et d'utilisation des espaces Photos et Messagerie, intégrée à l'écosystème Univers.

## Adresse de production provisoire

https://mon-nuage-photo-messagerie.pages.dev/

Cette adresse Pages est la référence provisoire de production. Aucun domaine personnalisé n'est configuré pour le moment. Les anciennes URL de prévisualisation contenant `prototype-initial-app-shell` ne doivent plus être utilisées.

## Architecture centrale

- Univers est l'unique système d'identité, de session, d'autorisations, de données, de fichiers, de préférences et de sauvegardes.
- Univers Nuage est une interface applicative ; elle ne possède pas de compte, base de données, bucket ou stockage métier autonome.
- Toute lecture et écriture persistante passe par les services centraux authentifiés et le registre d'applications Univers.
- Les accès sont déterminés par le registre central ; les utilisateurs ne doivent pas avoir des URL différentes selon leur compte.
- Les espaces Photos et Messagerie restent cloisonnés selon les autorisations centrales ; leur partage est explicite et autorisé.
- Les intégrations externes utilisent uniquement les API/OAuth officiels et leurs capacités réellement disponibles.
- Aucun secret fournisseur ni jeton ne doit être placé dans le code client ou dans GitHub.

## Déploiement

- Dépôt GitHub : `cftcmafsas-ai/Univers-Nuage`.
- Branche de production : `main`.
- Le déploiement est piloté par GitHub vers Cloudflare Pages.
- L'adresse Pages ci-dessus est provisoire ; aucun domaine personnalisé n'est demandé ou configuré à ce stade.
- Les branches de prévisualisation ne constituent pas des sources de production.

## Nettoyage et données

- La version de production est celle actuellement publiée sur `main`.
- Ne pas réintroduire les anciens systèmes d'authentification, de stockage ou de synchronisation qui créeraient une identité ou un stockage parallèle.
- Ne pas supprimer de données utilisateur pendant un nettoyage de code.
- Les originaux et leurs références centrales doivent être préservés.
