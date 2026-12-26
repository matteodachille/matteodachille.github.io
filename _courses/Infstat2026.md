---
layout: course
title: Statistique inférentielle
year: 	25/26
semester: S8
hours: 23.5
lang: French
role: CM+TD+TP
nostudents:
level: M1
studtype: Mathematics students of UFR Mathématiques Informatique Mécanique
etab: université de Lorraine
classnumber: 11
results_pdf: /downloads/Notes-StatInf-M1Math25_26.pdf
results_label: "Notes : examen terminal et rattrapage"
#groupnumber : 1
---

<br/>

<a style="color: red; font-weight: bold;">News</a> : [Notes de l'examen terminal du 10/04/26 et du rattrapage du 7/05/2026](/downloads/Notes-StatInf-M1Math25_26.pdf){:target="_blank" rel="noopener noreferrer"} <br/>


Les étudiant.e.s souhaitant consulter leur copie sont invité.e.s à prendre rendez-vous par e-mail.



<a style="color: red; font-weight: bold;">TD</a> : [Feuille 1](https://filesender.renater.fr/?s=download&token=32d916ae-8192-49f9-a3f4-d5f1dec077e8){:target="_blank" rel="noopener noreferrer"}, [Feuille 2](https://filesender.renater.fr/?s=download&token=3c4ad9fa-30e9-4fcc-b488-efc15ce5fb91){:target="_blank" rel="noopener noreferrer"}<br/>
<a style="color: red; font-weight: bold;">TP</a> 27.03.2026 : [Dataset 1](https://filesender.renater.fr/?s=download&token=f126f722-af61-47da-a09c-ae0958db0169){:target="_blank" rel="noopener noreferrer"}, [Dataset 2](https://filesender.renater.fr/?s=download&token=2cde527d-e5cc-4360-8acc-819946a087a1){:target="_blank" rel="noopener noreferrer"}, [Dataset 3](https://filesender.renater.fr/?s=download&token=336969c9-5aa9-477a-b09d-9c141ac88f57){:target="_blank" rel="noopener noreferrer"}<br/>
<a style="color: red; font-weight: bold;">TP</a> 27.04.2026 : [Dataset](https://filesender.renater.fr/?s=download&token=87f3dc72-125a-4ab3-8ae2-9bc5edb4418f){:target="_blank" rel="noopener noreferrer"}

<!--
#### Consultation des copies du partiel du 15.11.2025

Uniquement sur rendez-vous, s'inscrire via le bouton vert en bas à droite.

<!-- Calendly badge widget begin
<link href="https://assets.calendly.com/assets/external/widget.css" rel="stylesheet">
<script src="https://assets.calendly.com/assets/external/widget.js" type="text/javascript" async></script>
<script type="text/javascript">window.onload = function() { Calendly.initBadgeWidget({ url: 'https://calendly.com/matteopdachille/consultation-des-copies-partiel-15-11-2025', text: 'Consultation des copies du partiel | 2.12.2025 - réservation', color: '#008000', textColor: '#ffffff', branding: false}); }</script>
<!-- Calendly badge widget end
-->
<!--
<br/>
Pour le materiel de cours ainsi que les annonces communs voir : <br/> [#](https://arche.univ-lorraine.fr/course/view.php?id=81800){:target="_blank" rel="noopener noreferrer"}


### Programme (très) synthétique
<!--
1. Vocabulaire élémentaire pour l’étude de fonctions réelles de variable réelle
2. Applications usuelles
3. Primitives usuelles
4. Equations différentielles linéaires

-->


### Textes de référence


+ P-A. Cornillon, N. Hengartner, E. Matzner-Løber, L. Rouvière, _Régression avec R_, edpsciences, [lien](https://regression-avec-r.github.io/){:target="_blank" rel="noopener noreferrer"}
+ A. Guyader, _Statistique mathématique_, notes de cours, Master Mathématiques et Applications, Sorbonne Université, [pdf](https://perso.lpsm.paris/~aguyader/files/teaching/StatMath.pdf){:target="_blank" rel="noopener noreferrer"}
+ A. Monfort, _Cours de statistique mathématique_, Economica, Paris.
+ L. Wasserman, _All of nonparametric statistics_, Springer New York, [lien](https://link.springer.com/book/10.1007/0-387-30623-4
){:target="_blank" rel="noopener noreferrer"}
<br/>

### Tableau de bord

| Leçon n&deg; | Date | Sujet |
|:-: | :---: | :---: |
| 1 | 30.01 | Introduction au modèle de régression linéaire simple. Motivations, définition, hypothèses sur la perturbation. Écriture vectorielle et interprétation géométrique. Méthode d'estimation des moindres carrés ordinaires : forme quadratique des moindres carrés, déduction des estimateurs $$( \hat{a}, \hat{b})$$, leurs propriétés : centre de gravité, absence de biais, variances et covariance. Théorème de Gauss-Markov (énoncé). Rappels sur la loi normale en dimension 1. |
| 2 | 06.02 | Conséquences du Théorème de Gauss-Markov. Coefficient de détermination $$R^2 $$ et caveat sur son interprétation. Modèle de régression linéaire simple avec perturbation normale. Propriétés de ses estimateurs du maximum de vraisemblance : comparaison avec les estimateurs MCO. Rappel sur les gaussiennes multivariées : méthodes d'échantillonnage, projection orthogonale sur un sous-espace (loi de la norme au carré du projeté), loi jointe des projections orthogonales sur deux sous-espaces, loi sous l'action d'une matrice symétrique définie positive générale.  Application : loi du triplet $$( \hat{a}, \hat{b},\hat{\sigma}^2)$$.
| 3 | 13.02 | Prévision dans la régression linéaire simple. Trois exercices sur la régression linéaire simple : calculs de $$\hat{a}, \hat{b}, R^2$$ (à la main), interprétation géométrique du produit des pentes dans les deux régressions possibles. Introduction au modèle de régression multiple : définition et interprétation géométrique. Moindres carrés ordinaires (début).|
| 4 | 20.02 | Propriétés des estimateurs MCO. Théorème de Gauss-Markov (avec démonstration). Application : estimateurs affines sans biais de variance minimale. Coefficient de détermination et son interprétation géométrique. Modèle de régression linéaire multiple avec perturbation gaussienne : MCO vs MV, exhaustivité, minimalité et totalité de $$( \hat{b}^t,\hat{\sigma}^2)$$ et sa loi. Prévision (début).|
| 5 | 06.03 | Prévision (suite), loi de $$\frac{y-\hat{y}_0}{\sqrt{\sigma^2 \left(1+x^t_0(X^t X)^{-1}x_0 \right)}}$$. Théorème de Frisch-Waugh (avec preuve). Rappels d'algèbre linéaire : norme d'un opérateur linéaire, formes quadratiques et intégrales gaussiennes. Convergence de $$\hat{b}$$ vers $$b$$ en moyenne quadratique et p.s. (avec preuve), convergence vers une matrice régulière (avec preuve). Normalité asymptotique de $$\hat{b}$$ (avec preuve). Convergence en proba de $$\hat{\sigma}^2$$ vers $$\sigma^2$$.|
| 6 | 13.03 | [Feuille TD1](https://filesender.renater.fr/?s=download&token=32d916ae-8192-49f9-a3f4-d5f1dec077e8){:target="_blank" rel="noopener noreferrer"} : Question 1, 2, 3. Exercice 1, interprétation géométrique du niveau de risque de $$5$$% comme région autour de la droite de régression|
| 7 | 20.03 | [Feuille TD1](https://filesender.renater.fr/?s=download&token=32d916ae-8192-49f9-a3f4-d5f1dec077e8){:target="_blank" rel="noopener noreferrer"} : Exercice 2. [Feuille TD2](https://filesender.renater.fr/?s=download&token=3c4ad9fa-30e9-4fcc-b488-efc15ce5fb91){:target="_blank" rel="noopener noreferrer"} : Question 1, rappels sur la loi de Fisher avec deux exos (+ DM), exercice 1, exercice 2 (début).|
| 8 | 27.03 | TP : [Dataset 1](https://filesender.renater.fr/?s=download&token=f126f722-af61-47da-a09c-ae0958db0169){:target="_blank" rel="noopener noreferrer"} : importation des données, régression de A à Z, nuage de points et estimation des intervalles de confiance. [Dataset 2](https://filesender.renater.fr/?s=download&token=2cde527d-e5cc-4360-8acc-819946a087a1){:target="_blank" rel="noopener noreferrer"} : (début)|
| 9 | 10.04 | Examen (Amphi Sophie Germain) |
| 10 | 27.04 | Test exact de Fisher : définition, propriétés (symétries du tableau de contingence), exemple. Exercice. Test de Kolmogorov-Smirnov : définition, propriétés. TP à partir de [ce dataset](https://filesender.renater.fr/?s=download&token=87f3dc72-125a-4ab3-8ae2-9bc5edb4418f){:target="_blank" rel="noopener noreferrer"}  |
