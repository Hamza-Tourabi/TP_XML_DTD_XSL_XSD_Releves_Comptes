# TP XML — Relevé de comptes

## Objectif

Modéliser un relevé bancaire et répondre aux cinq travaux demandés : représenter l'arbre XML, créer une DTD et un exemple valide, créer un schéma XSD et un exemple valide, afficher toutes les opérations avec les totaux, puis afficher uniquement les opérations de type `CREDIT`.

## Arborescence XML

```text
releve [RIB]
├── dateReleve
├── solde
└── operations [dateDebut, dateFin]
    └── operation [type, date, montant, description] *
```

Chaque opération est vide et porte quatre attributs : son type (`CREDIT` ou `DEBIT`), sa date, son montant et sa description.

## Fichiers

| Fichier | Rôle |
|---|---|
| [`arbre.txt`](arbre.txt) | Représentation textuelle de l'arbre XML |
| [`arbre.svg`](arbre.svg) | Représentation graphique de l'arbre XML |
| [`releve.dtd`](releve.dtd) | Définition DTD du relevé bancaire |
| [`releve_dtd.xml`](releve_dtd.xml) | Exemple XML lié à la DTD |
| [`releve.xsd`](releve.xsd) | Schéma XML avec types et contraintes |
| [`releve_xsd.xml`](releve_xsd.xml) | Exemple XML lié au schéma XSD |
| [`releve_toutes_operations.xsl`](releve_toutes_operations.xsl) | XSLT affichant toutes les opérations et les totaux |
| [`releve_toutes_operations.html`](releve_toutes_operations.html) | Résultat HTML complet |
| [`releve_credits.xsl`](releve_credits.xsl) | XSLT filtrant les opérations `CREDIT` |
| [`releve_credits.html`](releve_credits.html) | Résultat HTML des crédits uniquement |

## Fonctionnalités et résultats

- RIB contrôlé sur 24 chiffres par le XSD ;
- dates déclarées en `xs:date` ;
- montant décimal positif ou nul ;
- type d'opération limité à `CREDIT` ou `DEBIT` ;
- liste HTML de toutes les opérations ;
- filtre XPath sur les crédits ;
- **total des débits : 3 520 MAD** ;
- **total des crédits : 79 000 MAD** ;
- **deux opérations de type `CREDIT`**.

## Ouvrir la partie

- Ouvrir [`releve_toutes_operations.html`](releve_toutes_operations.html) pour voir toutes les opérations et les deux totaux.
- Ouvrir [`releve_credits.html`](releve_credits.html) pour voir uniquement les crédits.
- Ouvrir [`arbre.svg`](arbre.svg) pour consulter l'arborescence graphique.

## Tester

Depuis ce dossier :

```bash
xmllint --noout --valid releve_dtd.xml
xmllint --noout --schema releve.xsd releve_xsd.xml
xsltproc releve_toutes_operations.xsl releve_dtd.xml > releve_toutes_operations_test.html
xsltproc releve_credits.xsl releve_dtd.xml > releve_credits_test.html
```

Ouvrir ensuite les deux fichiers `*_test.html` dans un navigateur. Les commandes nécessitent `xmllint` et `xsltproc`.
