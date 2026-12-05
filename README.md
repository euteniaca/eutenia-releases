# Eutenia — téléchargements

Ce dépôt ne contient que les installateurs d'**Eutenia** pour Windows. Le code n'est pas ici.

## Télécharger

Le téléchargement se fait depuis votre espace client, sur **[eutenia.ca/telecharger](https://eutenia.ca/telecharger)**, qui explique aussi chaque étape avec des illustrations.
Eutenia exige un compte de la bêta : sans compte, l'application ne démarre pas.

Windows 10 ou 11 (64 bits). Aucun droit d'administrateur requis.

## Windows va afficher un avertissement — c'est normal

Eutenia est un nouveau logiciel, pas encore signé numériquement. Windows et votre navigateur demandent donc une confirmation :

1. **Navigateur** — « Eutenia-Setup.exe n'est pas fréquemment téléchargé » :
   - Edge : `…` → **Conserver** → si nécessaire **Afficher plus** → **Conserver quand même**.
   - Chrome : **Conserver**.
2. **« Windows a protégé votre ordinateur »** : cliquez sur **Informations complémentaires**, puis **Exécuter quand même**.
3. **Installation** : Suivant → Installer. Eutenia s'installe dans `%LOCALAPPDATA%\Programs\Eutenia`.

## Si Windows bloque Eutenia plus tard

Microsoft Defender peut, après quelques jours, mettre Eutenia en quarantaine (faux positif fréquent avec les logiciels récents) :

1. **Sécurité Windows** → **Protection contre les virus et menaces** → **Historique de protection**.
2. Entrée qui mentionne Eutenia → **Actions** → **Restaurer** ou **Autoriser sur l'appareil**.
3. Pour éviter que ça revienne : **Gérer les paramètres** → **Ajouter ou supprimer des exclusions** → **Dossier** → `%LOCALAPPDATA%\Programs\Eutenia`.
   N'excluez que ce dossier.

## Mise à jour

Installez la nouvelle version par-dessus l'ancienne : vos réglages, votre journal et votre connexion sont conservés.

## Aide

support@eutenia.ca

---
Éducation financière et outils d'analyse. Eutenia n'est pas un conseiller financier ni un courtier inscrit, et ne donne aucun conseil financier, fiscal ou juridique personnalisé.
