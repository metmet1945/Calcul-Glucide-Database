# Calcul-Glucide-Database — 0.1.0
Catalogue initial pour Android et iPhone. Les glucides CIQUAL sont exprimés pour 100 g, jamais automatiquement pour 100 ml. Ne pas utiliser une valeur générique à la place de l'étiquette d'un produit identifié. Les valeurs inconnues, traces et seuils sont isolés dans excluded.json et ne doivent pas servir au calcul.

ciqual.json : catalogue numérique ; produits.json : catalogue de marque encore vide ; portions.json : vide, aucune portion non vérifiée ; categories.json : catégories et effectifs ; synonymes.json : premiers alias ; version.json : version et empreintes SHA-256. images/ : emplacement réservé. scripts/ : préparation et validation. Le workflow vérifie les fichiers à chaque push, sans importer automatiquement de produits.

Installation GitHub : extraire le ZIP, transférer les fichiers et dossiers à la racine du dépôt public Calcul-Glucide-Database. Vérifier la présence de .github (dossier masqué). Aucun fichier personnel ne doit être publié.

Maintenance : python3 scripts/prepare.py chemin/ciqual.txt ; python3 scripts/manifest.py 0.1.1 ; python3 scripts/validate.py. Le fichier source ciqual.txt est nécessaire pour reconstruire le catalogue. L'application V1.9 doit encore être adaptée pour télécharger et vérifier ce catalogue distant ; le dépôt seul ne change pas l'application.
