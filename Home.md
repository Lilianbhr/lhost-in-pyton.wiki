# Introduction
Ce wiki a pour but de détailler le fonctionnement du code.
Si vous vous interrogez sur la structure du projet ou le rôle des différents éléments structurels du projets, vous devriez pouvoir trouver ici ce qui vous intéresse.
Bonne lecture.

## structure simplifiée du projet
Voici un résumé de la structure du code, avec les différents éléments et leur rôle dans le code.
On la décrit ici sous forme de couches logicielles, un composant indenté signifie qu'il est utilisé par le composant qui le contient.
Par exemple, `Core`, qui utilise `Game`, ne va pas directement toucher à la carte ou au joueur, il donnera les information à `Game` et le laissera faire le travail.

<img width="1025" height="828" alt="image" src="https://github.com/user-attachments/assets/8c6bbf63-186c-4955-a377-8fc739ce2e8d" />


***

Lecture dans l'ordre : [point d'entrée du programme](https://github.com/Lilianbhr/lhost-in-pyton/wiki/Point-d'entr%C3%A9e-du-programme)