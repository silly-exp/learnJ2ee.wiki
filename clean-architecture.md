L'injection de dépendance c'est permettre à un code d'utiliser des fonctions dont il ne connait pas l'implémentation.
Pour cela il faut lui passer en paramètre la fonction ou l'objet qui répond aux contrat d'interface que connaît notre code.

L'objet ou la fonction injecté est passé en paramètre de la fonction ou du constructeur de l'objet ou dans un setter de l'objet. Notre code ne dépend pas du système d'injection.

L'objet ou la fonction injecté est fourni a notre code par l'intermédiaire d'une factory. Pas besoin de paramètres un peu encombrant dans les signatures mais une dépendance à la factory même si elle peut être acceptable et un code qui doit réclamer lui même ses dépendances.