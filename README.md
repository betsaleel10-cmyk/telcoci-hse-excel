# Suivi HSE des sous-traitants télécom — Tableaux de bord Excel

Pilotage de la **sécurité routière** et du **travail en hauteur** de 10 sous-traitants d'un opérateur télécom
à Abidjan : audit d'un classeur de suivi existant, correction de ses formules, tableaux de bord Excel et
recommandations pour la direction.

**▶ [Voir le bilan sécurité en ligne](https://betsaleel10-cmyk.github.io/telcoci-hse-excel/dashboard-analyse.html)** ·
**[Voir le registre des non-conformités](https://betsaleel10-cmyk.github.io/telcoci-hse-excel/audit-report.html)**

📊 **[Ouvrir le classeur `HSE_Analyse_Complete.xlsx` sur Google Drive](https://drive.google.com/file/d/1dr45jMlp1Ec0xYluenoLhXBwPS6SzJoY/view)** — consultable dans le navigateur, sans Excel.

> 🔒 **Données anonymisées.** Ce projet s'appuie sur un cas réel. Le client est renommé « TelcoCI », les
> sous-traitants « Fournisseur A » à « Fournisseur R », et les noms de personnes, chemins de fichiers et
> métadonnées ont été retirés. Les indicateurs et les formules sont conservés à l'identique.

## Ce que montre ce projet

- **Excel avancé** : plus de 21 000 formules (`SOMME.SI`, `NB.SI.ENS`, `MOYENNE.SI.ENS`, `MAX.SI.ENS`,
  `MIN.SI.ENS`, `RECHERCHEV` + `EQUIV`, `SIERREUR`), 24 graphiques, tableaux de bord par thème.
- **Audit de qualité des données** : contrôle des formules, de la cohérence temporelle et de la complétude
  d'un classeur hérité — **13 non-conformités** relevées (4 critiques, 4 majeures, 5 structurelles), dont
  3 erreurs de formule corrigées (facteur ×100 en trop ou manquant, référence de date décalée).
- **Analyse orientée décision** : score composite par fournisseur, classements, tendance hebdomadaire et
  recommandations priorisées.

## Fichiers

| Fichier | Contenu |
|---|---|
| `HSE_Dashboard_corrige.xlsx` | Classeur de suivi corrigé : données hebdomadaires et 2 tableaux de bord (sécurité routière, travail en hauteur), 20 graphiques |
| `HSE_Analyse_Complete.xlsx` | Analyse : tableau de bord de synthèse, risques et recommandations, classements, tendance hebdomadaire, notes méthodologiques |
| `dashboard-analyse.html` | Bilan sécurité S23–S35 pour la direction (page web, s'ouvre dans un navigateur) |
| `audit-report.html` | Registre des 13 non-conformités relevées dans le classeur d'origine |

`HSE_Analyse_Complete.xlsx` lit certaines valeurs dans `HSE_Dashboard_corrige.xlsx` : garder les deux
fichiers dans le même dossier.

## Principaux constats

- **Couverture des données : 13 semaines sur 22 (59 %).** Le reporting s'est arrêté pour tous les
  fournisseurs après le 31 août : la direction n'a plus de visibilité au-delà.
- **Conformité conducteurs : 82,0 %** en moyenne ; conformité véhicules 51,2 % (indicateur partiel : un des
  champs qui entre dans son calcul n'a jamais été renseigné).
- **Formation secours en hauteur absente chez 3 fournisseurs sur 9** (D, E et A), alors qu'ils mènent des
  activités de levage et de travail en hauteur chaque semaine.
- **Fatigue au volant** : 57,8 % des trajets du Fournisseur C et 58,5 % de ceux du Fournisseur D dépassent
  200 km, contre 0 à 15 % ailleurs.
- **Fournisseur A**, score composite le plus bas (54,0) : formation aux règles de sécurité routière du
  client à 34,8 % et aptitude médicale à 25,8 %.

## Recommandations à la direction

1. **Suspendre le travail en hauteur** chez les Fournisseurs D, E et A tant qu'un rigger formé au secours
   n'est pas présent sur site.
2. **Relancer immédiatement la remontée hebdomadaire** des données.
3. **Encadrer les trajets longue distance** (repos obligatoire ou relais conducteur au-delà de 200 km).
4. **Ouvrir un plan de mise à niveau** pour le Fournisseur A.
5. **Fiabiliser l'indicateur de conformité véhicules** en rendant obligatoire le champ d'inspection.

## Méthode

Moyennes par fournisseur calculées uniquement sur les **semaines actives** (au moins un véhicule ou un
rigger déclaré), pour ne pas tirer les taux vers le bas avec des semaines sans activité. Les fournisseurs
avec moins de 3 semaines de données sont signalés comme échantillon limité. Le détail figure dans la
feuille `Notes_Methodologiques`.
