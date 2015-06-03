**# CECI EST UN BROUILLON !!!**


# Atelier T7.A2 - JDEV 2015

En guise d'introduction au TP, quelques questions/réponses pour se faire une première idée de GWT.

## Quelques questions/réponses sur GWT

### Qu'est ce qu'une application Ajaxifiée (ou Ajaxisée) ?
Une application Ajaxifiée est une application Web qui suit les principes de la technologie AJAX afin d'utiliser au maximum les ressources du navigateur et de limiter les allers-retours entre celui-ci et le serveur Web.

Cette philosophie s'oppose aux anciennes applications où la plupart des actions de l'utilisateur menaient à un envoi de requête au serveur et un rafraîchissement complet de la page au sein du navigateur.

### Pourquoi les applications Ajaxifiées sont-elles populaires ?
Les navigateurs modernes implémentent désormais d'une manière plus fiable les normes HTML5/CSS3/Javascript. Ceci permet d'envisager techniquement de concevoir des applications reposant fortement sur ces briques logicielles et étant utilisables quasiment sur tous les supports (ordinateur, téléphone, tablette...). 

La mise en oeuvre d'AJAX permet d'une part d'obtenir des applications plus ergonomiques pour l'utilisateur mais permet également d'obtenir des fonctionnalités nouvelles sans installer de composants spécifiques. 

Ainsi, par exemple, la norme HTML5 permet d'utiliser des applications Web sans être connecté à Internet et de stocker localement des informations. Elle constitue une solution idéale à la problématique de la mobilité.  

### Qu'est ce que GWT ?
Ecrire une application Ajaxifiée à partir de rien est une tâche complexe. Ainsi plusieurs framework sont apparus pour faciliter cette opération, chacun ayant sa propre vision. Par exemple on peut citer AngularJS également présenté lors des JDEV et bien sûr GWT.
 
GWT présente une stratégie assez différente des autres frameworks. Il propose que toute l'application soit codée uniquement en langage **Java**. Au compilateur Java traditionnel, GWT adjoint un compilateur Java vers Javascript. Ainsi toute la partie cliente va être traduite automatiquement en javascript.

### Quels sont les avantages de GWT ?

### Est-ce-que GWT est compliqué ?
GWT comporte une certaine difficulté d'apprentissage : 

* D'une part **si vous n'êtes pas développeur Java**, il y aura le coût d'apprentissage de ce langage, de ses classes de bases (List, Map, ...), de la programmation objet...
* D'autre part **si vous êtes habitué à la cinématique traditionnelles des applications JSP, PHP**... il y aura une phase d'apprentissage pour s'adapter à la philosophie des applications Ajax.

Par contre **si vous êtes développeur Java** et si par exemple vous avez fait du SWING, GWT va vous sembler très naturel, vous allez pouvoir réutiliser et partager vos classes, vos outils, vos processus de développement quasiment sans modifications.

### Dois-je l'utiliser dans mon application ?
Du fait de la phase d'apprentissage qu'implique GWT il peut sembler moins adapté que certains frameworks qui vous permettront d'avoir des premiers résultats plus rapidement.

Par contre la force de GWT devient très nette sur le moyen et long terme car il permet un code plus structuré et donc plus facilement maintenable et évolutif. Il est donc particulièrement adapté aux projets de taille conséquente.

Ainsi, parmi les critères qui plaident en faveur de l’utilisation de GWT on peut citer : 

* L'application que vous souhaitez réaliser est assez conséquente (plus de 10 pages) et/ou comporte des composants complexes (cartes, listes,...).
* Vous voulez un framework qui structure votre code et le rend donc maintenable et évolutif
* Vous voulez partager du code entre la partie cliente et la partie java (par exemple des méthodes de validation...)
* Vous souhaitez limiter le nombre de technologies 
* Vous voulez ajouter une interface web Ajaxisée à une application se basant déjà sur des technologies Java
* Vous voulez mettre en place toute une famille d'applications qui vont partager des objets en les enrichissant localement.
* Vous avez déjà réalisé des applications en GWT
