# Système d'authentification "passwordless"

Afin d'améliorer l'expérience utilisateur, l'application utilisera un login sans mot de passe, c'est-à-dire

* L'utilisateur arrive sur le formulaire de connexion, il entre uniquement son email
* Un lien de connexion (Temporaire) est envoyé à son adresse email, il suffit juste d'y clicker pour s'identifier

De cette manière aucun mot de passe n'est à retenir pour l'utilisateur. Une personne invitée sur un event n'aura que son email à entrer (Reste à voir si on oblige d'aller consulter la boite mail lorsqu'on est seulement invité).

Comme beaucoup d'utilisateurs ont leurs boîtes mails configurés sur mobile, cette manière de faire ne devrait pas embêter les utilisateurs mobiles.

[Article intéressant sur ce système de plus en plus utilisé](https://www.sitepoint.com/implement-passwordless-login/)

[Passwords are obselete](https://medium.com/@ninjudd/passwords-are-obsolete-9ed56d483eb#.q4vubkjpx)

[Tutoriel pour implémenter cela sur laravel](https://blog.tighten.co/creating-a-password-less-medium-style-email-only-authentication-system-in-laravel)