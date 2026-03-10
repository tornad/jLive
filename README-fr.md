# Concept

Le principe de jLive repose sur le triplet **écran** / **action** / **événement**.

Cela crée un fonctionnement unifié de l'application.
On observe l'affichage, une action modifie un objet (modèle), un événement est émis pour signaler le changement de contenu / valeur de l'objet. L'affichage est ensuite reconstruit avec les nouvelles valeurs.

Contrairement à un fonctionnement classique, l'appel à une action ne retourne pas de résultat ou de valeur qui serait utilisé dans l'affichage. L'appel à une action provoque un changement dans le modèle, et ce changement se répercute dans l'affichage via la réception d'un événement émis par le serveur.

C'est ce que l'on appelle le **flux unidirectionnel** (one way workflow).

# Flux unidirectionnel

![](docs/jlive-schema-fr.png)

# Exemple d'utilisation

      var gitList = new jLive('https://api.github.com/events')
        .setTemplate('.template_GitList')
        .setLayout('.viewRenderGitList');

ou

      var gitList = new jLive({
          url: 'https://api.github.com/events'
          ,template: '.template_GitList'
          ,layout:'.viewRenderGitList'
      });

