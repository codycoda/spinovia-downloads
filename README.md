# Spinovia

**Train smart -- Progress further**

Spinovia est une application Android dédiée au suivi et à l'analyse des activités sportives. Elle permet de suivre une activité en direct, de comparer sa progression à un parcours de référence, de structurer des entraînements et de conserver un historique personnel.

Spinovia peut exploiter les capteurs Bluetooth compatibles, certains home trainers et certaines machines de fitness connectées. Selon les capacités de l'équipement et après vérification de sa compatibilité, l'application peut également piloter une résistance ou appliquer une puissance cible en mode ERG.

## Télécharger Spinovia

Les versions Android officielles sont publiées dans les [Releases de ce dépôt GitHub](https://github.com/codycoda/spinovia-downloads/releases).

Téléchargez l'APK de la version souhaitée depuis une publication. Privilégiez toujours ce dépôt officiel et évitez les APK provenant de sites tiers.

## Installer l'APK sur Android

Un APK téléchargé depuis GitHub s'installe manuellement. La procédure est un peu différente de l'installation depuis Google Play, mais elle ne nécessite ni ordinateur ni outil technique.

### 1. Télécharger le fichier

1. Ouvrez cette page GitHub sur votre téléphone Android : [Versions de Spinovia](https://github.com/codycoda/spinovia-downloads/releases).
2. Ouvrez la publication correspondant à la version que vous souhaitez installer.
3. Dans la rubrique **Assets** (Fichiers), appuyez sur le fichier se terminant par `.apk`.
4. Si Android affiche un avertissement indiquant que le fichier peut être dangereux, vérifiez que vous êtes bien sur le dépôt officiel `codycoda/spinovia-downloads` et confirmez le téléchargement.


### 2. Autoriser l'installation depuis la source utilisée

Android bloque par défaut l'installation d'applications téléchargées en dehors d'un magasin d'applications. Il faut autoriser temporairement l'application qui a téléchargé le fichier à installer des applications inconnues.

1. À la fin du téléchargement, ouvrez le fichier APK depuis la notification de téléchargement ou depuis l'application **Fichiers**/ **Téléchargements**.
2. Android affiche normalement un message demandant l'autorisation d'installer des applications inconnues.
3. Appuyez sur **Paramètres** dans ce message.
4. Activez **Autoriser depuis cette source** pour votre navigateur(Chrome, Firefox...) ou pour l'application de fichiers utilisée.
5. Revenez à l'écran précédent.


Le nom exact des menus varie selon la version d'Android et le fabricant du téléphone. Si nécessaire, recherchez « Installer applis inconnues » dans les paramètres Android. Cette autorisation concerne la source choisie ; elle ne désactive pas globalement la sécurité Android.

### 3. Installer Spinovia

1. Revenez au fichier `.apk` téléchargé.
2. Appuyez sur **Installer**.
3. Attendez la fin de l'installation, puis appuyez sur **Ouvrir**.


Pour mettre à jour Spinovia, utilisez une APK officielle signée par le même éditeur. Ne désinstallez pas l'application avant une mise à jour normale : la désinstallation peut supprimer les données locales de l'application.

### 4. Accorder les autorisations nécessaires

Certaines fonctions ne peuvent pas fonctionner correctement sans les autorisations Android correspondantes. Vous pouvez les accorder au premier lancement ou plus tard dans **Paramètres Android → Applications→ Spinovia → Autorisations**. Les intitulés varient légèrement selon le téléphone.

- **Localisation :** autorisez l'accès à la position précise. Pour enregistrer une activité lorsque l'écran est éteint ou que Spinovia passe en arrière-plan, choisissez l'autorisation de localisation **Tout le temps** lorsque Android la propose. Sur certaines versions, Android demande d'abord d'autoriser la localisation «Lorsque l'application est utilisée », puis de revenir dans les paramètres pour choisir « Tout le temps ».
- **Activité en arrière-plan :** autorisez Spinovia à poursuivre son activité en arrière-plan. Selon le fabricant, il peut être nécessaire de désactiver pour Spinovia une optimisation de batterie trop restrictive ou de choisir un mode de batterie **Sans restriction**.
- **Notifications :** autorisez les notifications de Spinovia. Vérifiez également que les notifications ne sont pas silencieuses et que leur son est activé si vous souhaitez entendre les alertes sonores pendant l'activité.
- **Appareil photo :** autorisez l'accès à l'appareil photo lorsque vous souhaitez prendre des photos depuis Spinovia.

Ces autorisations ont des finalités fonctionnelles : la localisation sert à enregistrer le trajet, le fonctionnement en arrière-plan permet de poursuivre l'enregistrement écran éteint, les notifications permettent notamment les alertes et l'appareil photo permet d'ajouter des photos à une activité. Vous pouvez modifier ou retirer ces autorisations à tout moment dans les paramètres Android ; la fonction correspondante ne sera alors plus disponible ou pourra être dégradée.

**Conseil :** avant une sortie importante, effectuez un court enregistrement de test, écran éteint, pour vérifier que votre téléphone ne suspend pas Spinovia et que la trace GPS est correctement enregistrée.

## Vos données et votre vie privée

Spinovia est conçue pour conserver vos activités et vos informations personnelles sur votre téléphone. Les données d'activité, les mesures, les notes et les photos restent dans le stockage local de l'application et demeurent sous votre contrôle. Elles ne sont pas exploitées à des fins commerciales ni revendues à des tiers.

L'adresse e-mail constitue une exception limitée : elle peut être utilisée dans le cadre de la gestion d'une licence Spinovia (par exemple pour l'identification ou le suivi de la licence). Elle n'a pas vocation à servir à la commercialisation de vos données sportives.

Spinovia ne nécessite pas de transférer vos activités vers un service en ligne pour les consulter dans l'application. Pensez néanmoins à effectuer régulièrement vos propres sauvegardes : en cas de perte, de panne ou de réinitialisation du téléphone, les données conservées uniquement sur celui-ci peuvent être perdues.

Pour plus de détails, consultez la [notice de confidentialité Spinovia](https://spinovia.netlify.app/privacy).

## Exporter et sauvegarder ses activités

Spinovia privilégie l'ouverture et la portabilité des données. Vous pouvez exporter vos activités dans plusieurs formats, selon les possibilités proposées par l'écran d'export :

- **GPX** : parcours et données géographiques, pour échanger une trace avec d'autres outils.
- **FIT** : format sportif largement utilisé pour les activités et les mesures.
- **Excel** : tableur pour consulter et exploiter les données.
- **OpenDocument** : format ouvert de tableur (ODS).
- **CSV** : données tabulaires facilement réutilisables dans de nombreux logiciels.

Ces exports vous permettent de conserver une copie indépendante de vos activités et de les utiliser avec d'autres applications. Les informations effectivement présentes dans un export dépendent des données disponibles pour l'activité et du format choisi.

## Fonctionnalités principales

- Enregistrement et suivi des activités sportives.
- Affichage des mesures issues des capteurs et équipements compatibles.
- Comparaison en temps réel avec un parcours de référence.
- Création et suivi d'entraînements structurés.
- Pilotage de certains équipements compatibles, après qualification de leurs capacités.
- Historique, analyse, notes et photos associées aux activités.
- Export des activités dans des formats ouverts ou largement utilisés.

Pour découvrir l'application et consulter le guide utilisateur, rendez-vous sur [le site Spinovia](https://spinovia.netlify.app/).

## Connecteur Spinovia Gateway

Spinovia Gateway relie Spinovia Android à un dossier de votre PC, sur votre réseau local. Il fonctionne sans compte Spinovia et sans service Internet. 
GoldenCheetah est facultatif : il n'est nécessaire que si vous souhaitez importer des activités depuis sa bibliothèque.

Il permet également d'importer dans Spinovia Android des activités conservées dans [GoldenCheetah](https://www.goldencheetah.org/). Il établit alors une liaison locale entre GoldenCheetah sur un PC Windows et Spinovia sur le téléphone via le même réseau Wi-Fi. L'import est déclenché manuellement depuis Spinovia.
Cette partie du connecteur est un logiciel tiers indépendant. Il n'est ni affilié au projet GoldenCheetah, ni approuvé ou pris en charge par ses développeurs.

Le connecteur et ses instructions sont présentés dans le dépôt dédié : [Spinovia Gateway](https://github.com/codycoda/spinovia-gateway).

## Aide et retours

Pour signaler un problème ou poser une question, utilisez l'onglet **Issues** du dépôt GitHub lorsque celui-ci est ouvert aux signalements, en évitant de publier des données personnelles, des fichiers d'activité privés ou des informations sensibles.

 
