# Horaires de prière Maroc — Home Assistant

🌐 [English](README.md) · **Français** · [العربية](README.ar.md)

Les horaires de prière du Maroc dans Home Assistant : les cinq prières (Fajr, Dhuhr, Asr, Maghrib, Isha) et le lever du soleil pour votre logement, des zones supplémentaires et **les personnes selon l'endroit où elles se trouvent**. L'intégration crée des capteurs horodatés et un capteur « Prochaine prière » pour déclencher des **notifications** ou l'**adhan sur vos enceintes** (Music Assistant). Les horaires viennent des tableaux du Ministère des Habous et des Affaires islamiques, ou sont calculés localement au besoin.

> **Non officiel.** Ce projet n'est pas affilié au Ministère des Habous et des Affaires islamiques. Les horaires publiés sur https://www.habous.gov.ma font foi.

L'interface existe en anglais, français et arabe (selon la langue de Home Assistant). D'autres langues peuvent être ajoutées : voir [Traductions](#traductions).

## Deux sources d'horaires

| | Dépôt de données (défaut) | Calcul local |
|---|---|---|
| Principe | Fichiers JSON du dépôt [habous-prayer-times-data](https://github.com/schawki/habous-prayer-times-data) (adresse modifiable dans les options) : les horaires publiés par les Habous pour 191 villes. Ville la plus proche, distance affichée. | Calculé par Home Assistant (méthode Maroc : Fajr 19°, Isha 17°), sans connexion, pour les coordonnées exactes. Ajustement possible en minutes par prière. |

**Option « Comparer avec les horaires des Habous »** (activée par défaut, quelle que soit la source). Avec la source *Dépôt de données*, les heures sont celles des Habous et le calcul sert de comparaison. Avec *Calcul local*, c'est l'inverse : les heures affichées sont calculées (avec vos ajustements) et les horaires des Habous ne servent qu'à mesurer l'écart (`repository_time`, `calculated_time`, `difference_min`, `repository_role: comparison`). Décochée, aucune comparaison n'est affichée ; avec *Calcul local*, rien n'est alors téléchargé depuis le dépôt.

**Le calcul local sert aussi de repli** (option, activée par défaut) quand le fichier du dépôt est absent ou périmé. Le dépôt de données se met à jour automatiquement : un passage quotidien ne lit le site des Habous que si les données ne couvrent plus aujourd'hui. La page des Habous ne publie que le mois hijri en cours : juste après un changement de mois, il y a donc une courte fenêtre sans données (voir [Limites connues](#limites-connues)).

**Précision du calcul local, mesurée** sur Casablanca du 13/09 au 12/10/2026 (30 jours, comparé aux horaires des Habous) : écart de −1 à +1 minute pour Fajr, Dhuhr, Asr, Maghrib et Isha ; le lever du soleil est calculé 3 à 4 minutes trop tard, d'où un ajustement par défaut de **−3 min** sur le Chourouk (modifiable). Une seule ville et un seul mois : à vérifier chez vous. Pour comparer vous-même, activez `show_comparison` sur la carte.

## Fonctionnalités

- Ville la plus proche du logement avec sa **distance** (source dépôt).
- **Zones supplémentaires** et **personnes** : les horaires suivent leur position et se mettent à jour quand elles se déplacent (date de dernière mise à jour en attribut).
- **Horaires d'une personne :** dans une zone connue (logement ou zone supplémentaire), elle reçoit les horaires de la zone ; hors zone, ceux de la ville Habous la plus proche **si elle est à moins de _N_ km** (option, 30 km par défaut) ; sinon les horaires **calculés** à sa position. Un calcul n'est refait que si la personne s'est éloignée de plus de _M_ km du point du dernier calcul (option, 5 km par défaut) ou si le jour a changé. La carte indique l'heure du calcul et propose une icône « Actualiser » ; à l'ouverture de la page elle appelle le service `habous_prayer_times.recalculate`, qui ne recalcule que si nécessaire (`force: true` pour forcer, par exemple dans une automatisation). Le recalcul utilise la dernière position connue par Home Assistant.
- **Une personne a toujours des horaires.** Si l'entité d'une personne n'a pas de coordonnées (par exemple un traceur qui ne remonte que « home »), l'intégration utilise, dans l'ordre : les coordonnées de la zone Home Assistant correspondant à son état (n'importe quelle zone, pas seulement les zones supplémentaires ajoutées ici) ; sinon sa **dernière position connue**, mémorisée par l'intégration y compris après un redémarrage ; sinon l'**emplacement du logement** défini dans Home Assistant. Les capteurs ne deviennent donc jamais indisponibles à cause d'une position. Les attributs `position_source` (`gps`, `zone`, `last_known` ou `home_default`) et `position_updated` indiquent d'où vient la position.
- Fréquence de mise à jour du dépôt : mensuelle (défaut), hebdomadaire, quotidienne ou manuelle, plus un bouton « Mettre à jour ».
- Capteurs par lieu : Fajr, Chourouk, Dhuhr, Asr, Maghrib, Isha, Prochaine prière. Attributs : `place`, `source`, `last_update`, `mode` (`zone`, `repository` ou `calculated`), `utc_offset` (décalage de l'heure légale du jour dans les données des Habous, par exemple `+00:00` ; utilisé par le blueprint de notification pour écrire l'heure sans dépendre de la base de fuseaux de Home Assistant), `hijri_date` (par exemple `1 Jumada al-Awwal 1448`) avec `hijri_year`, `hijri_month`, `hijri_day`, `hijri_month_name` et `hijri_source` (voir *Date hijri* ci-dessous), `calculated_at` (heure du calcul, quand les horaires sont calculés) et — quand le dépôt couvre le jour — `repository_time` (heure Habous), `calculated_time` (heure calculée) et `difference_min` (calculée − Habous). Les heures du dépôt sont lues avec le `utc_offset` du fichier : elles ne dépendent pas de la base de fuseaux de Home Assistant.

## Date hijri

La date hijri s'affiche en haut de la carte et est exposée en attributs des capteurs. L'option **« Source de la date hijri »** permet de choisir :

- **Dépôt de données (calendrier marocain officiel)**, par défaut : la date publiée par les Habous, qui suit les décisions marocaines d'observation du croissant. Quand le dépôt ne l'a pas (fichiers anciens), le calcul est utilisé à la place.
- **Calcul (Umm al-Qura)** : calculée localement avec la bibliothèque `hijridate` ; elle peut différer d'un jour du calendrier marocain. L'option **« Ajustement de la date hijri »** (−2 à +2 jours) décale la date calculée, y compris le repli du premier choix.

`hijri_source` indique laquelle est affichée (`repository` ou `calculated`). La date change à minuit.

## Blueprints (installés automatiquement)

Au démarrage, l'intégration copie ses blueprints dans `config/blueprints/automation/habous_prayer_times/` (dossier géré par l'intégration : dupliquez un blueprint pour le personnaliser). Les textes des blueprints sont en anglais ; le message de la notification peut être en anglais, français ou arabe.

1. **Prayer notification (notification de prière)** — choisissez la personne (ou la zone), **les prières** voulues, l'heure ou 5/10/15/30 min avant, la langue du message (EN/FR/**AR**) et **n'importe quelle action de notification** (appli mobile, Telegram, persistante…). Variables : `prayer`, `prayer_name`, `prayer_time`, `place`, `message`.
2. **Announce prayer (Music Assistant)** — enceintes, volume, adhan spécial Fajr, uniquement si quelqu'un est à la maison.

## Carte Lovelace

L'intégration livre sa propre carte, **chargée automatiquement** (aucune ressource à ajouter) : *Modifier le tableau de bord → Ajouter une carte → « Prayer times Morocco »*, puis choisissez n'importe quel capteur du lieu (maison, zone ou personne). Elle affiche les six horaires et le temps relatif, met la prochaine prière en évidence et indique ville Habous, distance, source et date de mise à jour. En arabe, elle s'affiche de droite à gauche. Heures affichées dans le fuseau de votre navigateur.

```yaml
type: custom:habous-prayer-card
entity: sensor.prayer_times_maison_prochaine_priere
title: Horaires des prières   # facultatif
show_sunrise: true            # facultatif
show_details: true            # facultatif
relative_style: compact       # compact (+14h25 / −0h14, défaut ; +14:25 en anglais) ou long
show_comparison: false        # true : « Habous 05:01 · calcul 05:02 (+1) » sous chaque prière
show_hijri: true              # date hijri au-dessus du tableau (par défaut true)
hijri_language: card          # card (langue de la carte, noms de mois translittérés), ar (arabe) ou both
follow_viewer: false          # true : les horaires de la personne connectée, là où elle se trouve (depuis 0.8.0)
```

Avec `follow_viewer: true`, la carte affiche les capteurs de la personne liée au compte connecté : chaque membre du foyer voit ses propres horaires, où qu'il soit. Si ce compte n'a pas de personne, ou si la personne n'a pas de capteur dans l'intégration, la carte affiche `entity`.

## Installation via HACS

1. HACS → ⋮ → *Dépôts personnalisés* → collez `https://github.com/schawki/habous-prayer-times-ha` → catégorie **Intégration**.
2. Installez, redémarrez Home Assistant, puis *Paramètres → Appareils et services → Ajouter une intégration → Prayer times Morocco*.
3. Choisissez la source (« Dépôt de données » par défaut ; « Calcul local » ne demande aucune connexion).

## Limites connues

- Les capteurs sont des instants absolus (UTC) et ne dépendent pas de la base de fuseaux de Home Assistant : les heures du dépôt sont lues avec le décalage de l'heure légale de chaque jour, que le dépôt de données déduit des heures publiées (un changement d'heure légale du Maroc est donc pris en compte sans réglage), et le calcul local n'utilise aucune base de fuseaux. Seul ce que Home Assistant écrit lui-même en « heure locale » suit son réglage de fuseau.
- **Changement de mois hijri : une courte fenêtre sans données du jour.** La page des Habous ne montre que le mois en cours. Le dépôt de données se met à jour automatiquement (un passage quotidien, et une passe complète seulement quand le mois change), mais les horaires du nouveau mois n'apparaissent qu'après minuit, une fois que la page des Habous les affiche (traitement d'environ 15 à 30 minutes). L'intégration récupère ensuite les nouveaux fichiers lors de sa vérification horaire : au pire, **environ une heure et demie** sans données du jour ; le bouton « Mettre à jour » raccourcit l'attente. Pendant ce temps, si l'option « Calcul local si le fichier du dépôt est absent ou périmé » est cochée (par défaut), les horaires sont **calculés localement** (écart de quelques minutes au maximum) et la carte indique « Calcul local » ; sinon les capteurs restent sans valeur. Si le site des Habous n'a pas changé de mois ou est inaccessible, la mise à jour est retentée le lendemain.
- Mosquées (Mawaqit) : non pris en charge pour l'instant.

## Traductions

Les textes de l'interface (installation, options, service) sont dans `custom_components/habous_prayer_times/translations/` : `en.json` sert de référence, avec `fr.json` et `ar.json`. Pour ajouter une langue, copiez `en.json` en `<code de langue>.json` (par exemple `es.json`) et traduisez les valeurs. La carte a ses propres textes en tête de `frontend/habous-prayer-card.js` (tableau `TEXT`, anglais par défaut). Pour le README, ajoutez un `README.<code>.md` et un lien en haut des autres.

## Tests

```
pip install prayer-times-calculator-offline pyyaml
python -m unittest discover -s tests -v
```
