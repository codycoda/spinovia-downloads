# Spinovia

**Train smart -- Progress further**

Spinovia est une application Android dédiée au suivi et à l'analyse desactivités sportives. Elle permet de suivre une activité en direct, decomparer sa progression à un parcours de référence, de structurer desentraînements et de conserver un historique personnel.

Spinovia peut exploiter les capteurs Bluetooth compatibles, certainshome trainers et certaines machines de fitness connectées. Selon lescapacités de l'équipement et après vérification de sa compatibilité,l'application peut également piloter une résistance ou appliquer unepuissance cible en mode ERG.

## Télécharger Spinovia

Les versions Android officielles sont publiées dans les [Releases de cedépôt GitHub](https://github.com/codycoda/spinovia-downloads/releases).

Téléchargez l'APK de la version souhaitée depuis une publication.Privilégiez toujours ce dépôt officiel et évitez les APK provenant desites tiers.

## Installer l'APK sur Android

Un APK téléchargé depuis GitHub s'installe manuellement. La procédureest un peu différente de l'installation depuis Google Play, mais elle nenécessite ni ordinateur ni outil technique.

### 1. Télécharger le fichier

1. Ouvrez cette page GitHub sur votre téléphone Android : [Versions deSpinovia](https://github.com/codycoda/spinovia-downloads/releases).
2. Ouvrez la publication correspondant à la version que vous souhaitezinstaller.
3. Dans la rubrique **Assets** (Fichiers), appuyez sur le fichier seterminant par `.apk`.
4. Si Android affiche un avertissement indiquant que le fichier peutêtre dangereux, vérifiez que vous êtes bien sur le dépôt officiel`codycoda/spinovia-downloads` et confirmez le téléchargement.


### 2. Autoriser l'installation depuis la source utilisée

Android bloque par défaut l'installation d'applications téléchargées endehors d'un magasin d'applications. Il faut autoriser temporairementl'application qui a téléchargé le fichier à installer des applicationsinconnues.

1. À la fin du téléchargement, ouvrez le fichier APK depuis lanotification de téléchargement ou depuis l'application **Fichiers**/ **Téléchargements**.
2. Android affiche normalement un message demandant l'autorisationd'installer des applications inconnues.
3. Appuyez sur **Paramètres** dans ce message.
4. Activez **Autoriser depuis cette source** pour votre navigateur(Chrome, Firefox...) ou pour l'application de fichiers utilisée.
5. Revenez à l'écran précédent.


Le nom exact des menus varie selon la version d'Android et le fabricantdu téléphone. Si nécessaire, recherchez « Installer applis inconnues »dans les paramètres Android. Cette autorisation concerne la sourcechoisie ; elle ne désactive pas globalement la sécurité Android.

### 3. Installer Spinovia

1. Revenez au fichier `.apk` téléchargé.
2. Appuyez sur **Installer**.
3. Attendez la fin de l'installation, puis appuyez sur **Ouvrir**.


Pour mettre à jour Spinovia, utilisez une APK officielle signée par lemême éditeur. Ne désinstallez pas l'application avant une mise à journormale : la désinstallation peut supprimer les données locales del'application.

### 4. Accorder les autorisations nécessaires

Certaines fonctions ne peuvent pas fonctionner correctement sans lesautorisations Android correspondantes. Vous pouvez les accorder aupremier lancement ou plus tard dans **Paramètres Android → Applications→ Spinovia → Autorisations**. Les intitulés varient légèrement selon letéléphone.

- **Localisation :** autorisez l'accès à la position précise. Pourenregistrer une activité lorsque l'écran est éteint ou que Spinoviapasse en arrière-plan, choisissez l'autorisation de localisation**Tout le temps** lorsque Android la propose. Sur certainesversions, Android demande d'abord d'autoriser la localisation «Lorsque l'application est utilisée », puis de revenir dans lesparamètres pour choisir « Tout le temps ».
- **Activité en arrière-plan :** autorisez Spinovia à poursuivre sonactivité en arrière-plan. Selon le fabricant, il peut êtrenécessaire de désactiver pour Spinovia une optimisation de batterietrop restrictive ou de choisir un mode de batterie **Sansrestriction**.
- **Notifications :** autorisez les notifications de Spinovia.Vérifiez également que les notifications ne sont pas silencieuses etque leur son est activé si vous souhaitez entendre les alertessonores pendant l'activité.
- **Appareil photo :** autorisez l'accès à l'appareil photo lorsquevous souhaitez prendre des photos depuis Spinovia.

Ces autorisations ont des finalités fonctionnelles : la localisationsert à enregistrer le trajet, le fonctionnement en arrière-plan permetde poursuivre l'enregistrement écran éteint, les notificationspermettent notamment les alertes et l'appareil photo permet d'ajouterdes photos à une activité. Vous pouvez modifier ou retirer cesautorisations à tout moment dans les paramètres Android ; la fonctioncorrespondante ne sera alors plus disponible ou pourra être dégradée.

**Conseil :** avant une sortie importante, effectuez un courtenregistrement de test, écran éteint, pour vérifier que votre téléphonene suspend pas Spinovia et que la trace GPS est correctementenregistrée.

## Vos données et votre vie privée

Spinovia est conçue pour conserver vos activités et vos informationspersonnelles sur votre téléphone. Les données d'activité, les mesures,les notes et les photos restent dans le stockage local de l'applicationet demeurent sous votre contrôle. Elles ne sont pas exploitées à desfins commerciales ni revendues à des tiers.

L'adresse e-mail constitue une exception limitée : elle peut êtreutilisée dans le cadre de la gestion d'une licence Spinovia (par exemplepour l'identification ou le suivi de la licence). Elle n'a pas vocationà servir à la commercialisation de vos données sportives.

Spinovia ne nécessite pas de transférer vos activités vers un service enligne pour les consulter dans l'application. Pensez néanmoins àeffectuer régulièrement vos propres sauvegardes : en cas de perte, depanne ou de réinitialisation du téléphone, les données conservéesuniquement sur celui-ci peuvent être perdues.

Pour plus de détails, consultez la [notice de confidentialitéSpinovia](https://spinovia.netlify.app/privacy).

## Exporter et sauvegarder ses activités

Spinovia privilégie l'ouverture et la portabilité des données. Vouspouvez exporter vos activités dans plusieurs formats, selon lespossibilités proposées par l'écran d'export :

- **GPX** : parcours et données géographiques, pour échanger une traceavec d'autres outils.
- **FIT** : format sportif largement utilisé pour les activités et lesmesures.
- **Excel** : tableur pour consulter et exploiter les données.
- **OpenDocument** : format ouvert de tableur (ODS).
- **CSV** : données tabulaires facilement réutilisables dans denombreux logiciels.

Ces exports vous permettent de conserver une copie indépendante de vosactivités et de les utiliser avec d'autres applications. Lesinformations effectivement présentes dans un export dépendent desdonnées disponibles pour l'activité et du format choisi.

## Fonctionnalités principales

- Enregistrement et suivi des activités sportives.
- Affichage des mesures issues des capteurs et équipementscompatibles.
- Comparaison en temps réel avec un parcours de référence.
- Création et suivi d'entraînements structurés.
- Pilotage de certains équipements compatibles, après qualification deleurs capacités.
- Historique, analyse, notes et photos associées aux activités.
- Export des activités dans des formats ouverts ou largement utilisés.

Pour découvrir l'application et consulter le guide utilisateur,rendez-vous sur [le site Spinovia](https://spinovia.netlify.app/).

## Connecteur Spinovia -- GoldenCheetah

Un connecteur Windows indépendant permet d'importer dans SpinoviaAndroid des activités conservées dans[GoldenCheetah](https://www.goldencheetah.org/). Il établit une liaisonlocale entre GoldenCheetah sur un PC Windows et Spinovia sur letéléphone, généralement via le même réseau Wi-Fi. L'import est déclenchémanuellement depuis Spinovia.

Le connecteur et ses instructions sont présentés dans le dépôt dédié :[Spinovia GoldenCheetahGateway](https://github.com/codycoda/spinovia-gc-gateway).

Ce connecteur est un logiciel tiers indépendant. Il n'est ni affilié auprojet GoldenCheetah, ni approuvé ou pris en charge par sesdéveloppeurs.

## Aide et retours

Pour signaler un problème ou poser une question, utilisez l'onglet**Issues** du dépôt GitHub lorsque celui-ci est ouvert aux signalements,en évitant de publier des données personnelles, des fichiers d'activitéprivés ou des informations sensibles.

 
