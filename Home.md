# Atelier T7.A2 - JDEV 2015

En guise d'introduction au TP, quelques questions/réponses pour se faire une première idée de GWT.

## Quelques questions/réponses sur GWT

### Qu'est ce qu'une application Ajaxifiée (ou Ajaxisée) ?
Une application Ajaxifiée est une application Web qui suit les principes de la technologie AJAX afin d'utiliser au maximum les ressources du navigateur et de limiter les allers-retours entre celui-ci et le serveur Web.

Cette philosophie s'oppose aux anciennes applications où la plupart des actions de l'utilisateur menaient à un envoi de requête au serveur et un rafraîchissement complet de la page au sein du navigateur.

### Pourquoi les applications Ajaxifiées sont populaires ?
Les navigateurs modernes implémentent désormais d'une manière plus fiable les normes HTML5/CSS3/Javascript. Ceci permet d'envisager techniquement de concevoir des applications reposant fortement sur ces briques logicielles et étant utilisables quasiment sur tous les supports (ordinateur, téléphone, tablette...). 

La mise en oeuvre d'AJAX permet d'une part d'obtenir des applications plus ergonomiques pour l'utilisateur mais permet également d'obtenir des fonctionnalités nouvelles sans installer de composants spécifiques. 

Ainsi, par exemple, la norme HTML5 permet d'utiliser des applications Web sans être connecté à Internet et de stocker localement des informations. Elle constitue une solution idéale à la problématique de la mobilité.  

### Qu'est ce que GWT ?
Ecrire une application Ajaxifiée à partir de rien est une tâche complexe. Ainsi plusieurs framework sont apparus pour faciliter cette opération, chacun ayant sa propre vision. Par exemple on peut citer AngularJS également présenté lors des JDEV et bien sûr GWT.
 
GWT présente une stratégie assez différente des autres frameworks. Il propose que toute l'application soit codée uniquement en langage **Java**. Au compilateur Java traditionnel, GWT adjoint un compilateur Java vers Javascript. Ainsi toute la partie cliente va être traduite automatiquement en javascript.

### Est-ce que GWT est compliqué ?

### Dois-je l'utiliser dans mon application ?
