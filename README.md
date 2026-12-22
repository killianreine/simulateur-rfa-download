<div align="center">

<img src="logo.svg" alt="Logo du Simulateur RFA" width="110">

# Simulateur RFA

**Dessinez un réseau de files d'attente, simulez-le et comparez avec la théorie de Jackson.**

[**⬇️ Télécharger la dernière version**](https://github.com/killianreine/simulateur-rfa-download/releases/latest)

</div>

---

## Fonctionnalités

- **Dessin du réseau** : ajoutez des files, reliez-les et réglez le temps de service, le nombre de serveurs, les arrivées (λ) et les probabilités de routage.
- **Import** d'un réseau depuis un fichier `.txt`.
- **Animation** du réseau, avec pause et vitesse réglable.
- **Résultats** : temps moyen W et nombre de requêtes présentes L, comparés aux valeurs théoriques de Jackson.
- **Stabilité et occupation** de chaque file.
- **Courbes** : N(t), temps par requête, histogramme et W selon λ.

## Installation

Aucune installation de Java n'est nécessaire.

| Système | Fichier à télécharger | À lancer après extraction |
|---|---|---|
| Windows | `SimulateurRFA-Windows.zip` | `SimulateurRFA\SimulateurRFA.exe` |
| Linux | `SimulateurRFA-Linux.tar.gz` | `SimulateurRFA/bin/SimulateurRFA` |
| Mac (puce Apple) | `SimulateurRFA-macOS.tar.gz` | `SimulateurRFA.app` |

Extrayez **toute** l'archive avant de lancer l'application.

### Premier lancement

- **Windows** : si un avertissement apparaît, cliquez sur « Informations complémentaires », puis « Exécuter quand même ».
- **Mac** : autorisez l'application dans Réglages Système > Confidentialité et sécurité.

## Utilisation

1. Ajoutez des files avec **+ Ajouter une file**, ou importez un réseau.
2. Pour relier deux files, cliquez sur la première, puis tirez le bouton bleu **+**.
3. Double-cliquez sur une file ou une arête pour la modifier.
4. Choisissez la durée **T**, puis cliquez sur **▶ Simuler**.

## Quitter l'application

- **Windows** : fermez la console ouverte avec l'application.
- **Mac et Linux** : arrêtez le processus `SimulateurRFA` depuis le moniteur d'activité ou le gestionnaire des tâches.

L'application fonctionne sur votre ordinateur et utilise le port `8080`, qui doit être libre.

---

<div align="center">

© Killian Reine

</div>
