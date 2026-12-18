<!-- Modèle d'une entrée du journal de veille : copiez ce bloc en haut de README.md à chaque veille. -->
# Mon journal de veille
 [google](https://www.google.com)
[yahoo](https://www.yahoo.com)
[mdn](https://www.mdn.com)

## 18/12/2026 Les versions de Node.js : que veut dire LTS ?


**Source** : [Node.js Releases](https://nodejs.org/en/about/previous-releases)site ou auteur (Node.js)
 Node.js
**Ce que j'ai appris** : « Major Node.js versions enter Current release status for six months » ; une version LTS « typically guarantees that critical bugs will be fixed for a total of 30 months » ; « Production applications should only use Active LTS or Maintenance LTS releases » (OpenJS Foundation, s. d.-c). Dans le tableau, la v24 (Krypton) est LTS, comme la v22 et la v26 ; la v20 est EOL. Attention : la colonne du tableau s’appelle Last updated ; elle ne donne pas une date de fin de support, ne la faites pas lire comme telle.
**Ce que je vais faire ou vérifier** : Je vais vérifier régulièrement la version de Node.js que j'utilise et privilégier une version LTS pour mes projets, afin de bénéficier des mises à jour et des correctifs de sécurité.



## 11/12/2026 — Journal de veille

- **Source** : [titre de la page]([adresse](https://cert.cyber.gouv.fr/avis/CERTFR-2026-AVI-1696/)) — site ou auteur (en anglais si possible)
- **Ce que j'ai appris** : deux ou trois phrases, avec vos mots.
- **Pourquoi c'est utile pour un développeur web** : une phrase.
- **Ce que je vais faire ou vérifier** : une action concrète (réglage, habitude, lecture).



## 04/12/2026 — Journal de veille

- **Source** : [Multiples vulnérabilités dans Google Chrome]([https://top10.owasp.org/2025/A05_2025-Injection/](https://cheatsheetseries.owasp.org/cheatsheets/HTML5_Security_Cheat_Sheet.html)) — site ou auteur (République française)
- **Ce que j'ai appris** :Résumé
De multiples vulnérabilités ont été découvertes dans Google Chrome. Elles permettent à un attaquant de provoquer un problème de sécurité non spécifié par l'éditeur.

Solutions
Se référer au bulletin de sécurité de l'éditeur pour l'obtention des correctifs (cf. section Documentation).

- **Pourquoi c'est utile pour un développeur web** : car cela permet de savoir quelles vulnérabilités peuvent être confronté les navigateurs internet  
- **Ce que je vais faire ou vérifier** : lire régulièrement les sites ou il y a des journal de vulnérabilités pour s'y renseigner.





## 30/11/2026 — Journal de veille

- **Source** : [A05:2025 Injection](https://top10.owasp.org/2025/A05_2025-Injection/) — site ou auteur (OWASP Top 10:2025)
- **Ce que j'ai appris** : Une vulnérabilité d'injection est une faille d'application qui permet à des entrées utilisateur non fiables d'être envoyées à un interpréteur (par exemple un navigateur, une base de données, la ligne de commande) et amène l'interpréteur à exécuter des parties de ces entrées comme des commandes.  

Une application est vulnérable aux attaques lorsque :

Les données fournies par l'utilisateur ne sont ni validées, ni filtrées, ni nettoyées par l'application.
Les requêtes dynamiques ou les appels non paramétrés sans échappement contextuel sont utilisés directement dans l'interpréteur.
Les données non nettoyées sont utilisées dans les paramètres de recherche de mappage objet-relationnel (ORM) pour extraire des enregistrements supplémentaires et sensibles.
Des données potentiellement malveillantes sont utilisées directement ou concaténées. La requête SQL ou la commande contient la structure et les données malveillantes dans des requêtes dynamiques, des commandes ou des procédures stockées.

- **Pourquoi c'est utile pour un développeur web** : car cela permet de savoir les dangers qui peuvent arriver lorsqu'on crée une application mobile.
- **Ce que je vais faire ou vérifier** : protéger mes donnés





## 20/10/2026 — Journal de veille

- **Source** : [ le comité qui fait évoluer la norme ECMAScript, le nom officiel de JavaScript](https://tc39.es/) — site ou auteur (TC39)


- **Ce que j'ai appris** : J'ai appris que c'est le groupe TC39 d'ecma et plusieurs autres membres de la communauté Javascript qui maintiennent ce language.
- Les modifications apportées au langage sont développées selon un processus qui définit des directives pour faire évoluer une idée d'ajout jusqu'à une fonctionnalité entièrement spécifiée, incluant des tests d'acceptation et de multiples implémentations.




- **Pourquoi c'est utile pour un développeur web** : car ça permet de savoir qui s'occupe du language qu'on utilise quotidiennement 


- **Ce que je vais faire ou vérifier** : rien



## 13/11/2026 — Journal de veille

- **Source** : [Baseline (compatibility)](https://developer.mozilla.org/en-US/docs/Glossary/Baseline/Compatibility) — site ou auteur (Mmdn_)


- **Ce que j'ai appris** : Baseline évalue la disponibilité des fonctionnalités des plateformes web sur les navigateurs les plus courants, notamment les API, les propriétés CSS et la syntaxe JavaScript.  Baseline qualifie les fonctionnalités web de largement disponibles ou récemment disponibles. Les fonctionnalités ne répondant pas aux critères de Baseline sont considérées comme ayant une disponibilité limitée. :

Baseline prend en charge les navigateurs suivants :

Apple Safari (iOS)
Apple Safari (macOS)
Google Chrome (Android)
Google Chrome (ordinateur de bureau)
Microsoft Edge (ordinateur de bureau)
Mozilla Firefox (Android)
Mozilla Firefox (ordinateur de bureau)


- **Pourquoi c'est utile pour un développeur web** : car c'est utile pour voir la compatibilité de notre site avec les navigateurs.


- **Ce que je vais faire ou vérifier** : verifier mon site pour mettre la compatibilité avec les autres navigateurs





## 30/10/2026 — Journal de veille

- **Source** : [Mots de passe : recommandations pour maîtriser sa sécurité](https://www.cnil.fr/fr/mots-de-passe-recommandations-pour-maitriser-sa-securite) — site ou auteur (Cnil)


- **Ce que j'ai appris** : Les solutions d’authentification forte ou à plusieurs facteurs fournissent une meilleure protection,
Une mauvaise gestion des mots de passe fait courir des risques aux utilisateurs sur leurs données personnelles.
Quatre facteurs de risque sont à prendre en compte :

la simplicité du mot de passe ;
l’écoute sur le réseau afin de collecter les mots de passe transmis ;
la conservation en clair du mot de passe ;
la faiblesse des modalités de renouvellement du mot de passe en cas d’oubli (cas des questions « secrètes »).


- **Pourquoi c'est utile pour un développeur web** : car c'est utile pour garder vos comptes en sécurité 


- **Ce que je vais faire ou vérifier** : j'ai déja un mots de passe complexe pour mes comptes


