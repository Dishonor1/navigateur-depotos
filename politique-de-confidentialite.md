# Politique de confidentialité — Navigateur DepotOS

*Dernière mise à jour : 11 décembre 2026*

Le Navigateur DepotOS est fait pour **ne pas te suivre**. Cette page explique, simplement, ce qui reste sur ton PC et ce qui passe par internet.

## Ce que nous ne faisons pas
- Nous ne collectons **aucune donnée personnelle**. Il n'y a ni compte DepotOS, ni statistiques, ni publicité, ni pistage.
- Nous ne vendons et ne partageons **rien**, puisque nous ne recevons rien.

## Ce qui reste sur ton PC
Ton historique, tes favoris, tes réglages, tes onglets, tes téléchargements et tes profils restent uniquement sur ton ordinateur, dans ton dossier Windows.
Ton **coffre à mots de passe** est chiffré par Windows (DPAPI) : il ne peut être lu que par ton compte Windows, sur ce PC.

## Ce qui passe par internet, et pourquoi
- **Les sites que tu visites** reçoivent ce que reçoit n'importe quel navigateur (ton adresse IP, la page demandée). Le navigateur bloque les traqueurs et brouille l'empreinte de ton appareil pour limiter ce qu'ils apprennent.
- **Le moteur de recherche que tu choisis** (DuckDuckGo par défaut) reçoit ce que tu tapes dans la barre d'adresse quand c'est une recherche.
- **Les listes du bloqueur de pubs** sont téléchargées depuis leurs auteurs (EasyList, uBlock Origin, Liste FR, Peter Lowe) environ tous les 4 jours. Rien ne te concerne dans ces téléchargements.
- **L'alerte de fuite du coffre** interroge Have I Been Pwned (api.pwnedpasswords.com) en envoyant seulement les 5 premiers caractères de l'empreinte SHA-1 d'un mot de passe (méthode « k-anonymity »). Ni ton mot de passe ni son empreinte complète ne quittent ton PC. Tu peux désactiver cette alerte dans les réglages.
- **Microsoft Edge WebView2** (le moteur fourni par Windows) et **Microsoft Defender SmartScreen** (protection contre les sites et fichiers dangereux) peuvent échanger des informations avec Microsoft selon tes réglages Windows et la [déclaration de confidentialité de Microsoft](https://privacy.microsoft.com/fr-fr/privacystatement).
- Dans la version téléchargée depuis GitHub (pas celle du Microsoft Store), le navigateur vérifie les mises à jour sur GitHub.

## Tes choix
Tu peux tout effacer à tout moment (Menu → Réglages → données), effacer automatiquement en quittant, utiliser une fenêtre privée, ou supprimer un profil entier.

## Contact
Pour toute question : ouvre une discussion sur https://github.com/Dishonor1/navigateur-depotos
