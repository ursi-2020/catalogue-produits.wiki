Bienvenu sur le wiki du catalogue-produits !

La catalogue produit est un maillon essentiel de notre projet. En effet, les informations reçues des fournisseurs sont traitées par le catalogue produit afin d'être redistribuées aux autres applications dans leur totalité ou à l'unité.

Pour cela, le fournisseur envoie la liste des produits dans un fichier Json que nous traitons via un bouton de traitement après sélection de ce dernier. les informations sont ensuite stockées dans notre base de donnée en fournissant à chaque produit un identifiant unique qui n'était par fourni.

Les autres applications peuvent nous demander la liste complète des produits ou alors uniquement les informations sur un produit.

Attention toutefois au prix qui est un entier que nous avons multiplié par 100 afin d''éviter de devoir transporter des valeurs décimales. Pensez donc à diviser tous les prix par 100.

Pour la liste, il faut utiliser le WebService suivant : https://catalogueproduit/api/data

Pour un produit précis, il faut utiliser le WebService suivant : https://catalogueproduit/api/data?id=1

Toutes les informations sont renvoyées via un fichier Json en suivant le format initial du fournisseur. Dans le cas ou le produit demandé n'existe pas dans notre base de données, nous envoyons une erreur 404 avec un message d'erreur.