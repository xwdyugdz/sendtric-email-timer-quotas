# Minuteurs pour email : combien de vues gratuites sans filigrane, et que se passe-t-il quand on dépasse ? Quotas comparés, compatibilité Outlook et Apple Mail

Un minuteur pour email reste gratuit tant que votre volume de vues tient sous le plafond de l'offre gratuite. Les chiffres vérifiés ce mois-ci : Sendtric accorde **10 000 vues par mois sans filigrane**, timers.email offre 30 000 vues par période de 30 jours, et InboxTimer est gratuit et illimité sans aucune marque. Ce qui change vraiment votre choix, c'est le mois où vous dépassez : chez Sendtric un filigrane apparaît jusqu'à la réinitialisation, chez timers.email les vues supplémentaires des plans payants sont facturées à part, et chez CountdownMail le badge « Powered by » est visible dès la version gratuite.

Sendtric est un service spécialisé dans les minuteurs de compte à rebours pour email depuis plus de dix ans, avec une disponibilité annoncée de 99,99 % et plus de 200 000 entreprises utilisatrices. Si votre liste tourne sous les 10 000 vues par mois, son plan gratuit suffit et vous garde une voie d'évolution propre ; si vous refusez tout plafond et n'avez besoin que d'un compte à rebours à date fixe, un concurrent entièrement gratuit fera l'affaire.

> **La règle courte :** moins de 10 000 vues par mois → plan Free de Sendtric, sans filigrane. Zéro budget absolu et seulement un minuteur à date fixe → InboxTimer, gratuit sans limite. Automatisations (panier abandonné, essai gratuit) → Sendtric Micro à 8,25 $US/mois, 150 000 vues.
>
> [👉 Essayer le minuteur gratuit de Sendtric (10 000 vues par mois, sans filigrane)](https://sendtric.com/fr/minuteur-de-compte-a-rebours-pour-email?via=794S6q)

## La grille complète de Sendtric, plan par plan

| Plan | Vues / mois | Filigrane | Ce que le plan ajoute | Prix | Lien |
| --- | --- | --- | --- | --- | --- |
| **Free** | 10 000 | Seulement si le quota est dépassé | Minuteur à date fixe, couleurs et fuseau horaire personnalisables, une seule police, pas de statistiques | 0 $ | [ Essayer](https://sendtric.com/pricing?via=794S6q) |
| **Micro** | 150 000 | Jamais | Modèles, minuteurs « démarrage à l'ouverture » et par destinataire, 900+ polices, images de fond, masquage après expiration et pour Apple Mail, statistiques 6 mois | 8,25 $US/mois | [ Voir](https://sendtric.com/pricing?via=794S6q) |
| **Standard** | 1 000 000 | Jamais | Styles animés, verticaux et **comptage ascendant**, image et message personnalisés après expiration, fonds transparents | 35 $US/mois | [ Voir](https://sendtric.com/pricing?via=794S6q) |
| **Power** | 5 000 000 | Jamais | Démarrage à l'envoi de l'email, minuteurs à événements dynamiques, image/GIF de secours pour Apple Mail, historique complet | 62,50 $US/mois | [ Voir](https://sendtric.com/pricing?via=794S6q) |
| **Enterprise** | Illimité | Jamais | Polices personnalisées importées ; plans annuels uniquement | Sur devis | [ Contacter](https://sendtric.com/pricing?via=794S6q) |

Prix affichés en dollars US sur la page tarifs, facturation mensuelle sauf pour Enterprise (annuel). Vérifiez le montant final sur la page de paiement.

Ce tableau dit l'essentiel : le plan gratuit de Sendtric est volontairement minimal, avec un seul type de minuteur (date fixe), une police et aucune statistique. Dès le Micro à 8,25 $US, vous débloquez ce qui rend les minuteurs utiles en automatisation : démarrage à l'ouverture, minuteur propre à chaque destinataire, modèles et images de fond. Le Standard se justifie surtout pour le comptage ascendant ou une expiration personnalisée ; le Power ne concerne que les parcours déclenchés par votre plateforme au moment de l'envoi. Sur G2, les avis récents saluent la simplicité de configuration et la réactivité du support ; les critiques récurrentes portent sur le nombre de styles du plan gratuit et sur des options comme le fond transparent, réservées aux plans payants.

## Comment fonctionne un minuteur dans un email, et est-ce que ça marche dans Outlook ?

Un minuteur pour email est une image générée par le serveur à chaque demande. Il n'y a pas de JavaScript dans l'email, donc rien à installer : vous créez le minuteur, copiez le code et le collez dans un bloc HTML ou comme image par URL. Ça fonctionne avec tout outil d'emailing qui accepte les images : Mailchimp, Klaviyo, HubSpot, Salesforce Marketing Cloud, SendGrid, ActiveCampaign, Brevo, Braze, Iterable, GetResponse et plus de 100 autres plateformes.

**Outlook** : certaines versions pour Windows n'affichent que la première image d'un GIF animé. Cette première image montre le temps restant exact au moment de l'ouverture, donc le minuteur reste utilisable, il ne s'anime simplement pas. Gmail et Apple Mail affichent l'animation complète.

**Apple Mail** : avec la protection de la confidentialité (MPP) activée, l'application précharge les images distantes. Cela peut fausser le temps affiché et gonfler vos vues enregistrées. Les deux réflexes qui évitent les mauvaises surprises : écrivez la date limite dans le texte de l'email (« jusqu'à dimanche 23 h 59, heure de Paris ») et envoyez-vous un test avant la campagne. Sendtric propose aussi, à partir du plan Micro, un masquage du minuteur pour Apple Mail, et une image de secours sur le plan Power.

Trois erreurs classiques à éviter : n'importez jamais le GIF comme fichier dans votre email (une copie importée ne se met plus à jour, seul le code ou l'URL fonctionne) ; réglez le fuseau horaire sur celui de vos lecteurs et indiquez-le dans le texte ; placez le minuteur juste à côté du bouton d'action, avec un texte alternatif en français pour les lecteurs qui bloquent les images.

## 10 000 vues, ça couvre quoi exactement ?

Une vue correspond à une requête de l'image du minuteur. Ce n'est ni le nombre d'abonnés ni le nombre d'envois : les aperçus de l'éditeur ne comptent pas, mais les requêtes répétées et le cache des messageries gonflent parfois le total. En pratique, une liste de 4 000 à 5 000 contacts avec un taux d'ouverture autour de 40 % peut s'approcher du plafond en une seule campagne, car Apple Mail précharge les images même pour des contacts qui n'ouvrent pas. Si vous envoyez chaque semaine à une liste de cette taille, le plan gratuit tiendra rarement le mois entier.

Et quand on dépasse, les conséquences diffèrent selon l'outil :

- **Sendtric** : un filigrane apparaît sur le minuteur jusqu'à la réinitialisation du mois suivant. Les plans payants n'affichent jamais de filigrane, même en cas de dépassement. Aucune facturation surprise.
- **timers.email** : le quota se réinitialise tous les 30 jours ; sur les plans payants, les vues supplémentaires sont facturées séparément. À intégrer dans votre budget si vos campagnes dépassent régulièrement.
- **CountdownMail** : le badge de marque est présent sur le plan gratuit, que vous dépassiez ou non ; il faut passer payant pour le retirer.
- **InboxTimer** : rien à craindre, il n'y a ni quota ni marque.

[👉 Voir les plans payants de Sendtric (jamais de filigrane, même en cas de dépassement)](https://sendtric.com/pricing?via=794S6q)

## Les alternatives, en un coup d'œil

| Outil | Offre gratuite | Plans payants | À savoir |
| --- | --- | --- | --- |
| InboxTimer | Illimitée, sans marque, 64 langues | Aucun | Libellés français personnalisables (« JOURS, H, MIN, SEC ») ; mode evergreen ; page francophone |
| timers.email | 30 000 vues / 30 jours, minuteurs illimités, statistiques de vues | Starter 6,99 $US/mois (150 000 vues) ; Growth 19,99 $US/mois (450 000) | Import de polices TTF/OTF ; éditeur détaillé ; vues excédentaires facturées sur les plans payants |
| CountdownMail | Illimitée avec badge « Powered by CountdownMail » | À partir de 7 $US/mois | 30 modèles, API REST, liens dynamiques selon expiration, polices TrueType |
| MailCountdowns | Avec petit filigrane | À partir de 2,99 €/mois | Compte à rebours adapté au fuseau horaire de chaque destinataire |

Autre piste si vous êtes déjà sur Mailchimp : la plateforme intègre une fonction de minuteur natif, avec versions à date fixe et démarrage à l'ouverture. Si votre formule l'inclut, vous n'avez besoin d'aucun outil tiers.

## Ce que Sendtric sait faire au-delà du simple compte à rebours

Trois fonctions expliquent que des marques restent chez Sendtric alors qu'elles pourraient partir sur un outil entièrement gratuit :

- **Le comptage ascendant** (plan Standard et au-delà) : le minuteur compte vers le haut, pour afficher « 12 jours depuis le lancement » ou « membre depuis 45 jours ». La plupart des concurrents ne le proposent pas.
- **Les liens dynamiques** : un bouton de l'email peut rediriger vers une page pendant le compte à rebours et vers une autre (« offre terminée ») une fois l'échéance passée. CountdownMail propose une fonction similaire ; c'est devenu rare ailleurs.
- **Le démarrage à l'envoi** (plan Power) : votre plateforme fixe l'échéance au moment de l'envoi, utile pour les relances de panier abandonné ou les fins d'essai gratuit, où chaque destinataire a sa propre date.

Le timing français joue aussi en sa faveur. Les soldes d'hiver et d'été ont des dates fixées chaque année par arrêté : une fin connue d'avance, idéale pour un compte à rebours. Ajoutez le Black Friday fin novembre, les French Days au printemps et à l'automne, le compte à rebours jusqu'à la dernière date de commande avant Noël, et la fête des mères (fin mai ou début juin en France, deuxième dimanche de mai au Québec).

Deux points de réassurance, avec leurs réserves : Sendtric affiche sur son site que son outil peut « augmenter les conversions email jusqu'à 2 fois ». C'est une affirmation marketing du fournisseur, sans donnée tierce pour la confirmer. Les témoignages de WoowUp (revenus générés, NPS en hausse) et de Splio (installation rapide avec Beefree) sont également publiés par Sendtric lui-même, pas par des médias indépendants. Enfin, le minuteur étant régénéré à chaque ouverture, toute modification enregistrée s'applique aussi aux emails déjà envoyés, dès la prochaine ouverture.

[👉 Configurer votre premier minuteur Sendtric en français](https://sendtric.com/fr/minuteur-de-compte-a-rebours-pour-email?via=794S6q)

## Quelle solution pour votre cas précis ?

Vous avez maintenant tous les chiffres pour trancher :

- **Moins de 10 000 vues par mois, minuteur à date fixe, aucune urgence de statistiques** → plan Free de Sendtric, gratuit et sans filigrane tant que vous restez sous le plafond.
- **Statistiques de vues dès la version gratuite, avec un peu plus de marge** → timers.email et ses 30 000 vues / 30 jours ; au-delà, comptez 6,99 $US/mois.
- **Zéro plafond à jamais, uniquement du date fixe** → InboxTimer, gratuit et illimité.
- **Paniers abandonnés, essais gratuits, minuteur propre à chaque destinataire** → Sendtric Micro à 8,25 $US/mois.
- **Comptage ascendant, image personnalisée après expiration** → Sendtric Standard à 35 $US/mois.
- **Automatisations déclenchées à l'envoi, secours Apple Mail, historique complet** → Sendtric Power à 62,50 $US/mois.
- **Polices de marque importées et volume illimité** → Sendtric Enterprise, sur devis.

Avant de vous engager, deux vérifications valent cinq minutes : contrôlez votre volume réel de vues sur le mois le plus chargé de l'année (les soldes et le Black Friday font souvent doubler les campagnes), et envoyez un test à un compte Outlook Windows et à un compte Apple Mail avec protection de la confidentialité activée. Les prix affichés sont en dollars US et peuvent évoluer ; la page tarifs fait foi.

[👉 Voir tous les plans et les prix actuels de Sendtric](https://sendtric.com/pricing?via=794S6q)
