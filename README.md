<!-- Modèle d'une entrée du journal de veille : copiez ce bloc en haut de README.md à chaque veille. -->
# MON JOURNAL DE VEILLE
[google](https://www.google.com)
[yahoo](https://www.yahoo.com)
[mdn](https://www.mdn.com)
## 30/10/2026 - Les mots de passe

 **Source** : [CNIL](https://www.cnil.fr/fr/mots-de-passe-recommandations-pour-maitriser-sa-securite)
- **Ce que j'ai appris** D'apres l'acnil les fuites ou hacks de bases de donees se multiplient, donc par consequence il y a de plus en plus de fuite de mot de passe des utilisateurs. suite a cela la CNIL a mis a jour sa recommendation pour permetre au entreprises de mieux securiser leurs mots de passe ou d'elaborer des mots de passe plus solides et moins a risque d'etre compromis.
- **Pourquoi c'est utile pour un développeur web** Dans le cadre du developement web il faut faire attention a la securisation des base de donees (bien securiser ses mot de passe et autres donees sensibles)
- **Ce que je vais faire ou vérifier** il faut regulierement verifier si il y a eu des fuites de donnees liee a son adresse mail et utiliser un gestionaire de mot de passe permetant d'utiliser des long mots de passes aleatoires sans avoir a les retenir


## 13/11/2026 — Baseline (compatibility)

- **Source** : [MDN](https://developer.mozilla.org/en-US/docs/Glossary/Baseline/Compatibility) 
- **Ce que j'ai appris** : les navigateurs permettent differentes fonctions en fonction des versions et des types de plug-in ect supportées par chaque navigateur.
- **Pourquoi c'est utile pour un développeur web** : cela regroupe le developement web a travers differents navigateurs populaires, dont des API, CSS et JavaScript
- **Ce que je vais faire ou vérifier** : continuer a utliser et a me renseigner sur la baseline accesibility

## 20/11/2026 — TC39


- **Source** : [Specifying JavaScriptTC39](https://tc39.es/)
- **Source** : [proposal-defer-import-eval](https://github.com/tc39/proposal-defer-import-eval/blob/main/alternatives.md) 
- **Ce que j'ai appris** : Rather than introduce a new form of module import, we could expose the steps of dynamic import. This would allow developers to write their own libraries specific to their needs. For example, if a developer wishes to only load the file asynchronously, but evaluate the module synchronously later.
- **Pourquoi c'est utile pour un développeur web** : si un developeur (nous) pouvons ecrire nos propres fonctions nous pourrions nous faciliter le travail avec les fonctions regulierement utilisees.
- **Ce que je vais faire ou vérifier** : il faudrait apporofondir les exemples de nouvelles fonctions crees, et lire la documentation corellée au fonctions crees par des developeurs pour savoir si l'on souhaite l'integrer a nos librarys.


## 30/11/2026 — Injection xss

- **Source** : [A05 - Injection ](https://top10.owasp.org/2025/A05_2025-Injection/) — OWASP
- **Ce que j'ai appris** : une injection, c’est une donnée envoyée par l’utilisateur qui est interprétée comme une commande (SQL, système, HTML ou JavaScript) ; le XSS en est une forme, dans le navigateur.
- **Pourquoi c'est utile pour un développeur web** : c'est utile pour eviter des failles de securité si un champ se transforme en interpretateur de commande suite a une saisie executant un code malveillant.
- **Ce que je vais faire ou vérifier** : suivre les conseils de l'owasp, clarifier et filtrer les donees entrees sur des sites ou application.


## JJ/MM/AAAA — Titre court du sujet

- **Source** : [HTML5 Security Cheat Sheet - Local Storage](https://cheatsheetseries.owasp.org/cheatsheets/HTML5_Security_Cheat_Sheet.html#local-storage) — OWASP
- **Ce que j'ai appris** : nos donees sensibles lors ce qu'on surf sur internet etait stockees sur le cotee server, et etait vulnerables et accesibles par une personne tierce. depuis la plus part des navigateurs internets ont changees le lieu de stockage des informations sensisbles et les ont mis cotee client pour que le client gere lui meme ses informations sensibles, meme si certains sites web continuent a stocker cotee cloud les informations senisbles.
- **Pourquoi c'est utile pour un développeur web** : le site indique des moyens de gerer ces informations et de les stocker en lieu sur lors d'une session.
- **Ce que je vais faire ou vérifier** : utiliser les bonnes balises, stocker les informations client sur sa propre machine, minimiser les risques du vol d'informations personnelles