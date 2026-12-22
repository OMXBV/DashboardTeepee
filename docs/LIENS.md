# Liens TeePee

Ce fichier est la **source de vérité** des liens vers `safeplace.teepee.fr` utilisés
dans les pages du dépôt. Toute page publiée doit pointer vers une URL présente ici.

Quand un lien est ajouté ou remplacé, on met ce fichier à jour **dans le même commit**
que la page concernée. Un lien qui ne figure pas ici n'a rien à faire dans une page.

## Comment lire une URL TeePee

```
https://safeplace.teepee.fr/#/category/32DB80F2/50F618EA/dataList/CRMOpportunite/default_CRMOpportunite
                              |        |        |        |        |                |
                              |        |        |        |        |                filtre ou vue
                              |        |        |        |        formulaire
                              |        |        |        type d'affichage
                              |        |        sous-catégorie
                              |        catégorie racine (le menu)
                              type de route
```

Quatre routes existent :

- `#/category/<menu>` : un menu complet
- `#/category/<menu>/<sous-cat>/dataList/<formulaire>/<vue>` : une liste
- `#/viewData/<menu>/<sous-cat>/<formulaire>/<vue>/<GUID>?context=<GUID>` : une fiche
- `#/viewData/<menu>/<sous-cat>/<formulaire>/<vue>` : une saisie vierge. C'est
  l'absence du GUID de fiche qui la distingue, et le `?context=` est facultatif
- `#/homepage/view/<id>` : un rapport Power BI
- `#/home/view/<id>` : une page d'accueil TeePee, celle qui porte l'iframe

## Ce que l'URL ne porte pas

Relevé dans TeePee le 2026-09-27, sur la liste Actions commerciales.

**La recherche, le tri et le filtrage ne passent pas dans l'URL.** Ils restent dans
l'état de l'application. Impossible donc de fabriquer un lien vers une liste
pré-filtrée en bricolant l'adresse.

Le seul filtrage partageable est le **dernier segment**, qui est le nom d'une vue
définie dans TeePee : `default_CRMOpportunite` contre `CRMOpportuniteEnCours`. Pour
obtenir un lien filtré, il faut donc créer la vue côté TeePee puis pointer sur son
nom. C'est du paramétrage TeePee, pas du HTML.

**Le filtre suit l'entrée de menu, pas l'URL.** Précisé le 2026-12-15 sur le menu
External user (`1428C838`) : TeePee applique la mise en forme de l'entrée de menu, pas
celle du dernier segment. C'est le couple menu + identifiant d'entrée qui porte le
filtre, ici le filtre par entreprise du sous-traitant. Le même formulaire ouvert par un
autre menu ne l'a pas.

**Le raccourci de saisie fonctionne.** Vérifié le 2026-09-27 : ouvrir la route sans
`?context=` ouvre bien une saisie vierge, TeePee génère le contexte lui-même. Un lien
de création directe est donc constructible pour n'importe quel formulaire, en reprenant
l'URL de sa liste et en remplaçant `category` par `viewData` et `dataList/` par rien :

```
liste    #/category/32DB80F2/36086F3F/dataList/CRMActionCommerciale/default_CRMActionCommerciale
saisie   #/viewData/32DB80F2/36086F3F/CRMActionCommerciale/CRMActionCommerciale
```

Attention : le dernier segment de la saisie est le nom de la **vue du formulaire**, qui
n'est pas toujours celui du filtre de la liste. À vérifier formulaire par formulaire.

**Le contexte du projet ne passe pas non plus.** Une saisie ouverte depuis la fiche
d'un chantier donne `#/viewData/F427C2AF/D956BEFD/INPVDeLivraison/FRINPVDeLivraison`,
sans aucune trace du projet d'origine. Un lien du type « déclarer une livraison sur
Sennely » n'est donc pas constructible : la saisie s'ouvrira toujours vierge, à
rattacher à la main.

**Le nom de la vue de saisie ne se déduit pas de celui du filtre de la liste.** Sur
Actions commerciales, le filtre est `default_CRMActionCommerciale` et la vue de saisie
`CRMActionCommerciale`. Sur les livraisons, la vue est `FRINPVDeLivraison`. Aucune
règle commune : **chaque lien de saisie doit être relevé dans TeePee, jamais déduit.**

**Le compteur du formulaire avance à chaque ouverture de saisie, même annulée.** Sur
Actions commerciales, deux ouvertures annulées ont consommé les numéros 318 et 319
alors que le maximum en base était 311. Un raccourci de saisie posé sur une page
d'accueil creusera donc un trou dans la numérotation à chaque clic curieux.

**Les identifiants de catégorie ne sont pas stables.** Une réorganisation côté TeePee
les change sans prévenir et sans redirection : les liens cassent en silence. D'ou ce
fichier, et l'historique en bas.

## Menus racines

| Libellé | Identifiants | Pages | URL |
|---|---|---|---|
| Système de management | `92F82BEE` | index | https://safeplace.teepee.fr/#/category/92F82BEE |
| Installation | `0CBC7D3A` | index | https://safeplace.teepee.fr/#/category/0CBC7D3A |
| Moyen matériel | `9A294B91` | index | https://safeplace.teepee.fr/#/category/9A294B91 |
| Management de projet et des affaires / Menu MPA | `32DB80F2` | offre | https://safeplace.teepee.fr/#/category/32DB80F2 |
| Achats / Menu Achats | `67103350` | index, achats | https://safeplace.teepee.fr/#/category/67103350 |
| Ressources humaines | `D92BB7C3` | index, rh | https://safeplace.teepee.fr/#/category/D92BB7C3 |
| Construction & performance | `1EEE8D15` | index | https://safeplace.teepee.fr/#/category/1EEE8D15 |
| Recrutement / Menu recrutement | `02E2474B` | rh | https://safeplace.teepee.fr/#/category/02E2474B |
| Material & Equipment | `C602A3FD` | en | https://safeplace.teepee.fr/#/category/C602A3FD |
| Management System | `18F7F9BA` | en | https://safeplace.teepee.fr/#/category/18F7F9BA |
| Installation | `5C12180C` | en | https://safeplace.teepee.fr/#/category/5C12180C |
| External user (ex « Suivi ST »), menu des sous-traitants. Bouton d'en-tête retiré de st-en le 2026-12-15 | `1428C838` | aucune | https://safeplace.teepee.fr/#/category/1428C838 |

## Tableaux de bord Power BI

| Libellé | Identifiants | Pages | URL |
|---|---|---|---|
| Suivi fiche de contrôle | `7FFDF492` | index, offre | https://safeplace.teepee.fr/#/homepage/view/7FFDF492 |
| Tableau de bord qualité | `F4D24233` | index, offre | https://safeplace.teepee.fr/#/homepage/view/F4D24233 |
| Quart d'heure QSE | `403B7A7F` | index, offre | https://safeplace.teepee.fr/#/homepage/view/403B7A7F |
| CRM | `D35E43C6` | offre, achats | https://safeplace.teepee.fr/#/homepage/view/D35E43C6 |
| Tableau de bord RH | `924A151C` | rh | https://safeplace.teepee.fr/#/homepage/view/924A151C |
| Suivi chantier | `D877A9DE` | index, offre | https://safeplace.teepee.fr/#/homepage/view/D877A9DE |
| Site monitoring | `91A00BA1` | en | https://safeplace.teepee.fr/#/homepage/view/91A00BA1 |
| RH · Pépinière, fourni par Bastou le 2026-10-21 | `6233CFAC` | pepiniere | https://safeplace.teepee.fr/#/homepage/view/6233CFAC |
| CRM | `D35E43C6` | offre, achats | https://safeplace.teepee.fr/#/homepage/view/D35E43C6 |

## Projets France

| Libellé | Identifiants | Pages | URL |
|---|---|---|---|
| Lorris 1 | `F427C2AF` / `D956BEFD` | index, offre | https://safeplace.teepee.fr/#/viewData/F427C2AF/D956BEFD/Projets/FRWEBV3/ACD92E16-845D-472B-8980-51F9F4274178 |
| Voir tous les projets / Tous les projets | `F427C2AF` / `D956BEFD` | index, offre | https://safeplace.teepee.fr/#/category/F427C2AF/D956BEFD/dataList/Projets/default_Projets |
| Lorris 2 | `F427C2AF` / `D956BEFD` | index, offre | https://safeplace.teepee.fr/#/viewData/F427C2AF/D956BEFD/Projets/FRWEBV3/77FA5821-4992-46BE-B434-941BC3A1F169 |
| Sennely | `F427C2AF` / `D956BEFD` | index, offre | https://safeplace.teepee.fr/#/viewData/F427C2AF/D956BEFD/Projets/FRWEBV3/151959C9-2C1D-4B22-8E7C-0AAF0E75C6A9 |
| Chauvigny | `F427C2AF` / `D956BEFD` | index, offre | https://safeplace.teepee.fr/#/viewData/F427C2AF/D956BEFD/Projets/FRWEBV3/2450A316-F4B0-467D-BDD9-3A660E517E23 |
| Geloux 2 | `F427C2AF` / `D956BEFD` | index, offre | https://safeplace.teepee.fr/#/viewData/F427C2AF/D956BEFD/Projets/FRWEBV3/8AB86A1F-FF0F-4AFB-B8C0-0EECD079676D |
| Beauchêne | `F427C2AF` / `D956BEFD` | index, offre | https://safeplace.teepee.fr/#/viewData/F427C2AF/D956BEFD/Projets/FRWEBV3/909B5DEA-0E07-4CEE-A2E0-70B4C4C075C3 |
| Barlieu | `F427C2AF` / `D956BEFD` | index, offre | https://safeplace.teepee.fr/#/viewData/F427C2AF/D956BEFD/Projets/FRWEBV3/9FE56ECE-FEF0-4CE8-855C-5D540AE5E813 |
| Monts | `F427C2AF` / `D956BEFD` | index, offre | https://safeplace.teepee.fr/#/viewData/F427C2AF/D956BEFD/Projets/FRWEBV3/B089CAB9-1BF4-4FFA-BCA1-B93E3921789B |

## Projets International

| Libellé | Identifiants | Pages | URL |
|---|---|---|---|
| View all projects | `DDCDAF73` / `7ADDAB11` | en, ce | https://safeplace.teepee.fr/#/category/DDCDAF73/7ADDAB11/dataList/Projets/default_Projets |
| My projects, vue `ProjetsOSI`, remplacé sur st-en le 2026-12-15 par Projects du menu External user | `DDCDAF73` / `7ADDAB11` | aucune | https://safeplace.teepee.fr/#/category/DDCDAF73/7ADDAB11/dataList/Projets/ProjetsOSI |
| ThreeCastle | `DDCDAF73` / `7ADDAB11` | en, st, ce | https://safeplace.teepee.fr/#/viewData/DDCDAF73/7ADDAB11/Projets/ENWEBV3/98EE3433-FBE0-44E2-B1CA-39A70FC34B79 |
| Ballinknockane | `DDCDAF73` / `7ADDAB11` | en, ce | https://safeplace.teepee.fr/#/viewData/DDCDAF73/7ADDAB11/Projets/ENWEBV3/00F71013-6615-4195-A339-B004991B3CB7 |
| Garr | `DDCDAF73` / `7ADDAB11` | en, st, ce | https://safeplace.teepee.fr/#/viewData/DDCDAF73/7ADDAB11/Projets/ENWEBV3/4F9DBAFD-E998-4801-8C86-EC361E5F5006 |
| Johnstown North | `DDCDAF73` / `7ADDAB11` | en, ce | https://safeplace.teepee.fr/#/viewData/DDCDAF73/7ADDAB11/Projets/ENWEBV3/F1713C99-2928-4BAB-8E2A-9EC6BFD70761 |

## MPA · CRM

| Libellé | Identifiants | Pages | URL |
|---|---|---|---|
| Toutes les opportunités | `32DB80F2` / `50F618EA` | offre | https://safeplace.teepee.fr/#/category/32DB80F2/50F618EA/dataList/CRMOpportunite/default_CRMOpportunite |
| En cours de suivi | `32DB80F2` / `2A96401C` | offre | https://safeplace.teepee.fr/#/category/32DB80F2/2A96401C/dataList/CRMOpportunite/CRMOpportuniteEnCours |
| Panel clients | `32DB80F2` / `65B438CC` | offre | https://safeplace.teepee.fr/#/category/32DB80F2/65B438CC/dataList/TEEPEE_Entreprise/default_TEEPEE_Entreprise_CRM |
| Actions commerciales | `32DB80F2` / `36086F3F` | offre | https://safeplace.teepee.fr/#/category/32DB80F2/36086F3F/dataList/CRMActionCommerciale/default_CRMActionCommerciale |
| Enquêtes de satisfaction | `32DB80F2` / `8D8DC69D` | offre | https://safeplace.teepee.fr/#/category/32DB80F2/8D8DC69D/dataList/EnqueTeDeSatisfactionClient/default_EnqueTeDeSatisfactionClient |

## RH · Recrutement

| Libellé | Identifiants | Pages | URL |
|---|---|---|---|
| Ouvertures de poste | `02E2474B` / `8663F6A6` | rh | https://safeplace.teepee.fr/#/category/02E2474B/8663F6A6/dataList/OuvertureDePoste/default_OuvertureDePoste |
| Entretiens candidats | `02E2474B` / `E4FDB727` | rh | https://safeplace.teepee.fr/#/category/02E2474B/E4FDB727/dataList/RHEntretientCandidat/default_RHEntretienCandidat |
| Renseignements d'embauche | `02E2474B` / `0A9A7C08` | rh | https://safeplace.teepee.fr/#/category/02E2474B/0A9A7C08/dataList/RHDemandeDeRenseignementsDEmbauche/default_RHAutorisationDEmbauche |
| Autorisations d'embauche | `02E2474B` / `EBEF9E36` | rh | https://safeplace.teepee.fr/#/category/02E2474B/EBEF9E36/dataList/RHAutorisationDEmbauche/default_RHAutorisationDEmbauche |
| Entreprises Omexom | `02E2474B` / `092F1C43` | rh | https://safeplace.teepee.fr/#/category/02E2474B/092F1C43/dataList/EntrepriseOmexomRE/ToutesLesEntreprisesCREAdmin |

## RH · Pépinière

Menu `DF694CB5`, module de suivi des parcours pépinière. Listes fournies par Bastou le 2026-10-20.

| Libellé | Identifiants | Pages | URL |
|---|---|---|---|
| Suivi pépinière, vue `VueRH` du formulaire `USER`, aussi bouton d'en-tête | `DF694CB5` / `B918BD98` | pepiniere | https://safeplace.teepee.fr/#/category/DF694CB5/B918BD98/dataList/USER/VueRH |
| Suivi des jalons | `DF694CB5` / `C60825D7` | pepiniere | https://safeplace.teepee.fr/#/category/DF694CB5/C60825D7/dataList/RHPePinieReSuiviDesJalons/default_RHPePinieReSuiviDesJalons |
| Types de parcours | `DF694CB5` / `5692D69F` | pepiniere | https://safeplace.teepee.fr/#/category/DF694CB5/5692D69F/dataList/RHPePinieReTypesDeParcours/default_RHPePinieReTypesDeParcours |
| Types de jalons | `DF694CB5` / `AA3E1105` | pepiniere | https://safeplace.teepee.fr/#/category/DF694CB5/AA3E1105/dataList/RHPePinieReTypesDeJalons/default_RHPePinieReTypesDeJalons |

## QSE et Installation

| Libellé | Identifiants | Pages | URL |
|---|---|---|---|
| Plan d'action | `0CBC7D3A` / `1A268114` | index, offre, achats | https://safeplace.teepee.fr/#/category/0CBC7D3A/1A268114/dataList/PlanDActions/PlanDActionsGeNeRal |
| Non-conformités | `92F82BEE` / `E279156E` | index, offre, achats | https://safeplace.teepee.fr/#/category/92F82BEE/E279156E/dataList/FicheDeNonConformite/default_FicheDeNonConformite |
| Quart d'heures QSE | `92F82BEE` / `4231E439` | index, offre, achats | https://safeplace.teepee.fr/#/category/92F82BEE/4231E439/dataList/14DHeureQHSE/default_14DHeureQHSE |

## HA · Achats

Menu `67103350`. Listes relevées par Bastou le 2026-10-02.

| Libellé | Identifiants | Pages | URL |
|---|---|---|---|
| Évaluation prestataire, formulaire `HA023` | `67103350` / `B7DA7935` | achats | https://safeplace.teepee.fr/#/category/67103350/B7DA7935/dataList/HA023/default_HA023 |
| Panel d'entreprise | `67103350` / `321BF513` | achats | https://safeplace.teepee.fr/#/category/67103350/321BF513/dataList/TEEPEE_Entreprise/default_TEEPEE_Entreprise |
| Affaires Codex, formulaire `TEEPEE_AffairesCodex` | `67103350` / `64482975` | achats | https://safeplace.teepee.fr/#/category/67103350/64482975/dataList/TEEPEE_AffairesCodex/default_TEEPEE_AffairesCodex |

## External user · sous-traitants

Menu `1428C838`, nommé « Suivi ST » dans l'export des droits et « External user » dans
TeePee. Il porte toute la page `st-en.html` depuis sa refonte du 2026-12-15, liens
fournis avec la demande de refonte.

**Chaque lien de `st-en` passe par ce menu.** C'est lui qui filtre les listes sur
l'entreprise du sous-traitant connecté. Le même formulaire ouvert par un autre menu
(`18F7F9BA`, `2B2D892F`, `DDCDAF73`) n'a pas ce filtre.

| Libellé | Identifiants | Pages | URL |
|---|---|---|---|
| Workers, formulaire `INProfilST` | `1428C838` / `C3224BB5` | st-en | https://safeplace.teepee.fr/#/category/1428C838/C3224BB5/dataList/INProfilST/FiltreSTMonEntreprise |
| Documents, formulaire `INDocumentST` | `1428C838` / `C8E72E17` | st-en | https://safeplace.teepee.fr/#/category/1428C838/C8E72E17/dataList/INDocumentST/FiltreSTMonEntreprise |
| Site inductions, formulaire `SMSafetyInductionPublicForms` | `1428C838` / `374BE063` | st-en | https://safeplace.teepee.fr/#/category/1428C838/374BE063/dataList/SMSafetyInductionPublicForms/FiltreSTMonEntreprise |
| Induction quiz, formulaire `SMOnlinePreInductionQuizTeepee` | `1428C838` / `DE279977` | st-en | https://safeplace.teepee.fr/#/category/1428C838/DE279977/dataList/SMOnlinePreInductionQuizTeepee/FiltreSTMonEntreprise |
| HSE observations, formulaire `SMObservationsHSE` | `1428C838` / `B9A4DEF7` | st-en | https://safeplace.teepee.fr/#/category/1428C838/B9A4DEF7/dataList/SMObservationsHSE/FiltreSTMonEntreprise |
| Pick-up permits, formulaire `LOG30PickUpPermits` | `1428C838` / `D14D92A3` | st-en | https://safeplace.teepee.fr/#/category/1428C838/D14D92A3/dataList/LOG30PickUpPermits/FiltreSTMonEntreprise |
| Projects, formulaire `Projets`, vue `ProjetsOSI` | `1428C838` / `A8EE42A9` | st-en | https://safeplace.teepee.fr/#/category/1428C838/A8EE42A9/dataList/Projets/ProjetsOSI |
| Worker profiles, ancienne vue sans filtre, remplacée le 2026-12-15 | `1428C838` / `C3224BB5` | aucune | https://safeplace.teepee.fr/#/category/1428C838/C3224BB5/dataList/INProfilST/default_INProfilST |
| All documents, ancienne vue sans filtre, remplacée le 2026-12-15 | `1428C838` / `C8E72E17` | aucune | https://safeplace.teepee.fr/#/category/1428C838/C8E72E17/dataList/INDocumentST/default_INDocumentST |

Les deux saisies (Upload a document, Add a worker) sont dans « Saisies directes ».

## International · listes

| Libellé | Identifiants | Pages | URL |
|---|---|---|---|
| Pick Up Permit, ancien module TEST-GARR, plus utilisé par aucune page depuis le 2026-10-27 | `C602A3FD` / `969BDBDF` | aucune | https://safeplace.teepee.fr/#/category/C602A3FD/969BDBDF/dataList/TESTGARRPICKUPPERMIT/default_TESTGARRPICKUPPERMIT |
| Delivery, ancien module TEST-GARR, plus utilisé par aucune page depuis le 2026-10-27 | `C602A3FD` / `72956F51` | aucune | https://safeplace.teepee.fr/#/category/C602A3FD/72956F51/dataList/TESTGARRLIVRAISONS/default_TESTGARRLIVRAISONS |
| HSE Observations | `18F7F9BA` / `CC910484` | en | https://safeplace.teepee.fr/#/category/18F7F9BA/CC910484/dataList/SMObservationsHSE/default_SMObservationsHSE |
| Minor Injury Report | `18F7F9BA` / `3D8F08DD` | en | https://safeplace.teepee.fr/#/category/18F7F9BA/3D8F08DD/dataList/AccidentBeNin/default_AccidentBeNin |
| Subcontractor documents, registre des documents posés sur les profils ST | `18F7F9BA` / `323269CE` | en | https://safeplace.teepee.fr/#/category/18F7F9BA/323269CE/dataList/INDocumentST/default_INDocumentST |
| Pre-induction quiz | `18F7F9BA` / `2B56635B` | en | https://safeplace.teepee.fr/#/category/18F7F9BA/2B56635B/dataList/SMOnlinePreInductionQuizTeepee/default_SMOnlinePreInductionQuiz |

Relevés par Bastou le 2026-10-14. Les formulaires `INDocumentST`, `SMObservationsHSE` et
`SMOnlinePreInductionQuizTeepee` sont aussi posés sur `st-en`, par le menu External user
(`1428C838`) qui les filtre par entreprise : ce sont des entrées de menu distinctes vers
les mêmes formulaires, pas un remplacement.

## International · Logistique

Module logistique OSI (projets Garr et Johnstown North), menu TeePee « Logistics », porté par la page OSI `en.html` depuis le 2026-10-27 (la page dédiée `logistics.html` a été retirée le même jour). Relevé le 2026-10-27 en ouvrant chaque entrée du menu. Les saisies vierges suivent le même couple d'identifiants : `#/viewData/2B2D892F/<sous-cat>/<formulaire>/<formulaire>`, testé sur LOG 30.

**Droits ouverts le 2026-10-27.** Menu Logistics visible des 7 rôles OSI et de l'Administrateur. Les rôles OSI internes (chef d'entreprise, directeur projet, HSE site, ingénieur étude, responsable d'activité, superviseur travaux) voient, créent et modifient les 12 formulaires, sans droit de suppression. OSI · Sous-traitant ne voit dans le menu que les entrées Pick-up, Items et Site areas : il voit LOG 01, LOG 30, LOG 31 et les lieux, et ne crée ou modifie que LOG 30 et LOG 31. Commandes, factures, camions et stock lui restent fermés.

| Libellé | Identifiants | Pages | URL |
|---|---|---|---|
| Logistics, menu complet | `2B2D892F` | en | https://safeplace.teepee.fr/#/category/2B2D892F |
| Deliveries, LOG 20 · Trucks | `2B2D892F` / `566A63C2` | en | https://safeplace.teepee.fr/#/category/2B2D892F/566A63C2/dataList/LOG20Trucks/default_LOG20Trucks |
| Pick-up permits, LOG 30. st-en passe par le menu External user depuis le 2026-12-15 | `2B2D892F` / `E6ADD45E` | en | https://safeplace.teepee.fr/#/category/2B2D892F/E6ADD45E/dataList/LOG30PickUpPermits/default_LOG30PickUpPermits |
| Stock movements, LOG 50 | `2B2D892F` / `D9B327D1` | en | https://safeplace.teepee.fr/#/category/2B2D892F/D9B327D1/dataList/LOG50StockMovements/default_LOG50StockMovements |
| Stock counts, LOG 51 | `2B2D892F` / `E520B196` | en | https://safeplace.teepee.fr/#/category/2B2D892F/E520B196/dataList/LOG51StockCounts/default_LOG51StockCounts |
| Purchase orders, LOG 10 | `2B2D892F` / `1CEF1F7E` | en, import-codex | https://safeplace.teepee.fr/#/category/2B2D892F/1CEF1F7E/dataList/LOG10PurchaseOrders/default_LOG10PurchaseOrders |
| Invoices, LOG 40 | `2B2D892F` / `996112DA` | en | https://safeplace.teepee.fr/#/category/2B2D892F/996112DA/dataList/LOG40Invoices/default_LOG40Invoices |
| Items, LOG 01 | `2B2D892F` / `767883C2` | en | https://safeplace.teepee.fr/#/category/2B2D892F/767883C2/dataList/LOG01Items/default_LOG01Items |
| Site areas, CE · Lieux projet | `2B2D892F` / `B13B17EA` | en | https://safeplace.teepee.fr/#/category/2B2D892F/B13B17EA/dataList/CELieuxProjet/default_CELieuxProjet |
| PO lines, LOG 11, pas de carte (saisies dans la commande). Bouton de `import-codex` | `2B2D892F` / `92536BC8` | import-codex | https://safeplace.teepee.fr/#/category/2B2D892F/92536BC8/dataList/LOG11POLines/default_LOG11POLines |
| Truck lines, LOG 21, pas de carte (saisies dans le camion) | `2B2D892F` / `F6E45837` | aucune | https://safeplace.teepee.fr/#/category/2B2D892F/F6E45837/dataList/LOG21TruckLines/default_LOG21TruckLines |
| Pick-up lines, LOG 31, pas de carte (saisies dans le permis) | `2B2D892F` / `B357F508` | aucune | https://safeplace.teepee.fr/#/category/2B2D892F/B357F508/dataList/LOG31PickUpLines/default_LOG31PickUpLines |
| Invoice lines, LOG 41, pas de carte (saisies dans la facture) | `2B2D892F` / `7909480E` | aucune | https://safeplace.teepee.fr/#/category/2B2D892F/7909480E/dataList/LOG41InvoiceLines/default_LOG41InvoiceLines |

## CE · Conception & Études

Menu `FFF3B773`, créé le 2026-10-26 pour le bureau d'études, porté par la page `ce.html`. Relevé dans TeePee le 2026-11-01.

**Droits ouverts le 2026-11-01.** Menu CE visible de l'Administrateur, ORES · Chargé d'études, ORES · Responsable Ingénierie, OHS · Responsable Bureau d'étude et Support · Service QHSE. Chargé d'études et Responsable Ingénierie voient, créent et modifient Suivi des plans, les demandes et le référentiel, sans droit de suppression. Page d'accueil TeePee : entrée « CE · Home page » du menu Aide, dashboard « Home page · CE ». Le 2026-11-01, Chargé d'études et Responsable Ingénierie ajoutés au menu OSI « Projects » (`DDCDAF73`) : OSI n'a pas de bureau d'études propre, le BE ORES couvre ses projets. Les deux rôles voient et modifient déjà le formulaire `Projets`.

| Libellé | Identifiants | Pages | URL |
|---|---|---|---|
| CE · Conception & Études, menu complet | `FFF3B773` | aucune | https://safeplace.teepee.fr/#/category/FFF3B773 |
| Suivi des plans, formulaire `CESuiviDesPlans` | `FFF3B773` / `7FD13DF2` | ce | https://safeplace.teepee.fr/#/category/FFF3B773/7FD13DF2/dataList/CESuiviDesPlans/default_CESuiviDesPlans |
| Demandes de fiches de contrôle, formulaire `BEImpleMentationDesFichesDeControLeQualite` (ex « IN · Implémentation ou modification des fiches de contrôle qualité ») | `FFF3B773` / `BA54A806` | ce | https://safeplace.teepee.fr/#/category/FFF3B773/BA54A806/dataList/BEImpleMentationDesFichesDeControLeQualite/default_BEImpleMentationDesFichesDeControLeQualite |
| Référentiel des fiches de contrôle, formulaire `NomDesFiches`, pas de carte | `FFF3B773` / `0F383B50` | aucune | https://safeplace.teepee.fr/#/category/FFF3B773/0F383B50/dataList/NomDesFiches/default_NomDesFiches |

La page reprend aussi, depuis les sections existantes : Tous les projets et les huit projets France, les quatre projets OSI et View all projects (section Projets International, ajoutés le 2026-11-01), les tableaux de bord Suivi fiche de contrôle et Suivi chantier, Support, Plan d'action, Non-conformités et Quart d'heures QSE.

## Transverse

| Libellé | Identifiants | Pages | URL |
|---|---|---|---|
| Mon profil | `E6FE12CE` / `ED68D778` | index, rh, offre, achats | https://safeplace.teepee.fr/#/category/E6FE12CE/ED68D778/dataList/USER/FiltreLUtilisateurNeVoitQueSesTickets |
| Support | `DC3605A6` / `AE9641CE` | index, rh, offre, achats, en, st, pepiniere | https://safeplace.teepee.fr/#/category/DC3605A6/AE9641CE/dataList/TicketsSupport/FiltreLUtilisateurVoirQueSesTickets |
| Administration / Annuaire | `FA584D40` / `DED3EB21` | aucune, retiré : ouvrable par le seul administrateur | https://safeplace.teepee.fr/#/category/FA584D40/DED3EB21/dataList/USER/default_USER |

## Historique des remplacements

| Date | Ce qui a changé | Avant | Après |
|---|---|---|---|
| 2026-09-21 | Menu MPA réorganisé, tous les liens CRM cassés | `0E3BFD62` | `32DB80F2` |
| 2026-10-10 | Saisie Non-conformités passée sur la vue V3 du formulaire (accueil, offre, achats) | `FicheDeNonConformite/FicheDeNonConformite` | `FicheDeNonConformite/FicheDeNonConformiteV3` |
| 2026-10-27 | Cartes projet passées sur les vues V3, sans `?context=` (index, offre, en, st) | `Projets/FRWEBV2/…?context=…`, `Projets/ENProjetWeb/…?context=…` | `Projets/FRWEBV3/…`, `Projets/ENWEBV3/…` |
| 2026-11-01 | Demandes de fiches de contrôle rangées dans le menu CE (ce) | `2B051B24` / `57D6B28A`, vue `BEImpleMentationDesFichesDeControLeQualite` | `FFF3B773` / `BA54A806`, vue `default_BEImpleMentationDesFichesDeControLeQualite` |
| 2026-10-27 | Raccourcis Pick Up Permit et Delivery de la page OSI remplacés par le bloc Logistique complet du nouveau module (en). Les sous-traitants OSI passent sur `st-en.html`, qui reçoit Pick-up permits | `C602A3FD` / `969BDBDF` `TESTGARRPICKUPPERMIT`, `C602A3FD` / `72956F51` `TESTGARRLIVRAISONS` | `2B2D892F` / `E6ADD45E` `LOG30PickUpPermits`, `2B2D892F` / `566A63C2` `LOG20Trucks` |
| 2026-12-15 | Refonte de `st-en` : toutes ses listes passent par le menu External user et ses vues filtrées par entreprise | `1428C838` / `C3224BB5` `default_INProfilST`, `1428C838` / `C8E72E17` `default_INDocumentST`, `2B2D892F` / `E6ADD45E` `default_LOG30PickUpPermits`, `DDCDAF73` / `7ADDAB11` `ProjetsOSI` | `1428C838` / `C3224BB5` `FiltreSTMonEntreprise`, `1428C838` / `C8E72E17` `FiltreSTMonEntreprise`, `1428C838` / `D14D92A3` `FiltreSTMonEntreprise`, `1428C838` / `A8EE42A9` `ProjetsOSI` |
| 2026-12-22 | Saisie Évaluation prestataire passée sur la nouvelle vue du formulaire, en production dans le menu HA (achats) | `HA023/HA0901EvaluationDesPrestatairesSousTraitantsV2` | `HA023/HA0901EvaluationV3Test` |

Refonte du 2026-12-15 : sont aussi retirés de `st-en` le bouton d'en-tête vers le menu
`1428C838` et l'accès rapide Support. Sont ajoutés Site inductions (`374BE063`),
Induction quiz (`DE279977`) et HSE observations (`B9A4DEF7`), tous trois dans le menu
External user.

Détail du remplacement du 2026-09-21 :

| Libellé | Ancien | Nouveau |
|---|---|---|
| Menu MPA | `0E3BFD62` | `32DB80F2` |
| Toutes les opportunités | `B83A513C` | `50F618EA` |
| En cours de suivi | `E6B257D2` | `2A96401C` |
| Actions commerciales | `9ED75B57` | `36086F3F` |
| Clients / Panel clients | `DD0397AD` + filtre `Client` | `65B438CC` + filtre `default_TEEPEE_Entreprise_CRM` |
| Enquêtes de satisfaction | n'existait pas | `8D8DC69D` |
| Contacts | `46A65DBC` (`TEEPEE_Contact`) | **aucun équivalent fourni, carte retirée** |

## Liens manquants

Avant d'ajouter une carte, vérifier dans `CONTEXTE.md` que le public de la page
concernée a le droit d'ouvrir la liste visée.

Ce qu'il reste à obtenir, et pourquoi :

| Ce qu'il faut | Pour quoi faire | État |
|---|---|---|
| ~~Contacts CRM~~ | ~~carte Contacts sur la page Offre~~ | **abandonné**, voir `CONTEXTE.md` |
| URL du bouton **Saisir**, deux échantillons du même formulaire | raccourcis de création directe sur les cartes | à tester, voir plus bas |
| Saisies des raccourcis de la page OSI | Remplacés le 2026-10-27 par le bloc Logistique, qui a tous ses boutons +. Restent HSE Observations (`18F7F9BA` / `CC910484`, `SMObservationsHSE`), Minor Injury Report (`18F7F9BA` / `3D8F08DD`, `AccidentBeNin`) | à relever, demandé par Bastou |
| Listes RH hors recrutement | menu `D92BB7C3`, aujourd'hui seul le menu racine est lié. L'export nomme les quatre entrées : demande d'ouverture de poste, parcours d'intégration, fiche d'évaluation Omexom RE, grille d'évaluation de formation | à fournir |
| Page `st.html`, version française pour les sous-traitants ORES | les mêmes liens côté France, plus le menu IN `0CBC7D3A` à confirmer | plus tard |
| Second rapport Power BI de la page `achats.html` | carte « Tableau de bord achats », grisée en attendant. Nom et identifiant `homepage/view` à fournir | rapport pas encore créé |
| Saisies du module Pépinière | boutons Saisir sur Suivi des jalons, Types de parcours et Types de jalons (`DF694CB5`), à relever deux fois chacun | à relever, les cartes n'ont pour l'instant que « Ouvrir » |
| Menu racine Pépinière `DF694CB5` | lien de menu complet, non déduit de l'identifiant | à confirmer |

## Formulaires publics

Hors `safeplace.teepee.fr` : ces formulaires se remplissent sans compte, par le client.
La page ne les ouvre pas, elle copie le lien pour qu'il soit envoyé.

| Libellé | Pages | URL |
|---|---|---|
| Enquête de satisfaction client | offre, bouton « Copier le lien client » | https://public.teepee.fr/#/11093/Enqu%C3%AAte%20de%20satisfaction%20client |
| RH · Demande de renseignement | rh, bouton « Copier le lien » de Renseignements d'embauche | https://public.teepee.fr/#/11093/RH%20-%20Demande%20de%20renseignement |
| Online induction | en, bouton « Copy link » de Pre-induction quiz | https://public.teepee.fr/#/11093/Online%20induction |

La saisie interne `EnqueTeDeSatisfactionClient/EnqueTeDeSatisfactionClient` existe
toujours mais n'est plus posée : c'est le client qui répond, pas nous.

La demande de renseignement est envoyée par la RH au futur embauché. Ses réponses
arrivent dans la liste Renseignements d'embauche, `02E2474B` / `0A9A7C08`
(`RHDemandeDeRenseignementsDEmbauche`), confirmée par Bastou le 2026-10-08 avec le
lien public. Le bouton Saisir reste posé à côté, la RH pouvant remplir elle-même.

## Outils hors TeePee

Liens qui ne mènent pas à TeePee, notés ici pour qu'ils ne se perdent pas.

| Libellé | Pages | URL |
|---|---|---|
| Ancienne Power App Pépinières, lien discret en pied de page le temps de la transition vers TeePee | pepiniere | https://apps.powerapps.com/play/e/default-cae7d061-08f3-40dd-80c3-3c0b8889224a/a/e16cc434-fc01-475a-949f-496e78f3ca67 |

## Saisies directes

Relevés dans TeePee le 2026-09-27, un par un, et dépouillés de leur `?context=` qui est
facultatif. **Le dernier segment est le nom de la vue de saisie, il ne se déduit pas du
nom du formulaire** : `EntrepriseOmexomRE` ouvre la vue `RHRecrutement`,
`RHEntretientCandidat` ouvre `RHEntretienCandidat` sans le t. Toute nouvelle entrée se
relève, jamais ne se reconstruit.

| Page | Carte | URL de saisie |
|---|---|---|
| offre | Toutes les opportunités | https://safeplace.teepee.fr/#/viewData/32DB80F2/50F618EA/CRMOpportunite/CRMOpportunite |
| offre | Panel clients | https://safeplace.teepee.fr/#/viewData/32DB80F2/65B438CC/TEEPEE_Entreprise/TEEPEE_Entreprise_CRM |
| offre | Actions commerciales | https://safeplace.teepee.fr/#/viewData/32DB80F2/36086F3F/CRMActionCommerciale/CRMActionCommerciale |
| rh | Ouvertures de poste | https://safeplace.teepee.fr/#/viewData/02E2474B/8663F6A6/OuvertureDePoste/OuvertureDePoste |
| rh | Entretiens candidats | https://safeplace.teepee.fr/#/viewData/02E2474B/E4FDB727/RHEntretientCandidat/RHEntretienCandidat |
| rh | Renseignements d'embauche | https://safeplace.teepee.fr/#/viewData/02E2474B/0A9A7C08/RHDemandeDeRenseignementsDEmbauche/RHAutorisationDEmbauche |
| rh | Autorisations d'embauche | https://safeplace.teepee.fr/#/viewData/02E2474B/EBEF9E36/RHAutorisationDEmbauche/RHAutorisationDEmbauche |
| rh | Entreprises Omexom | https://safeplace.teepee.fr/#/viewData/02E2474B/092F1C43/EntrepriseOmexomRE/RHRecrutement |
| accueil, offre, achats, ce | Plan d'action | https://safeplace.teepee.fr/#/viewData/0CBC7D3A/1A268114/PlanDActions/PlanDActions |
| accueil, rh, offre, achats, en, st, pepiniere | Support | https://safeplace.teepee.fr/#/viewData/DC3605A6/AE9641CE/TicketsSupport/TicketsSupport |
| achats | Évaluation prestataire, boutons Saisir et « Copier le lien » | https://safeplace.teepee.fr/#/viewData/67103350/B7DA7935/HA023/HA0901EvaluationV3Test |
| achats | Panel d'entreprises | https://safeplace.teepee.fr/#/viewData/67103350/321BF513/TEEPEE_Entreprise/EntrepriseAchatsTest |
| st-en | Add a worker, bouton d'action principal | https://safeplace.teepee.fr/#/viewData/1428C838/C3224BB5/INProfilST/INProfilST |
| st-en | Upload a document, bouton d'action principal | https://safeplace.teepee.fr/#/viewData/1428C838/C8E72E17/INDocumentST/INDocumentST |
| en | Subcontractor documents | https://safeplace.teepee.fr/#/viewData/18F7F9BA/323269CE/INDocumentST/INDocumentST |
| accueil, offre, achats, ce | Non-conformités | https://safeplace.teepee.fr/#/viewData/92F82BEE/E279156E/FicheDeNonConformite/FicheDeNonConformiteV3 |
| ce | Suivi des plans, aussi bouton d'en-tête « Déposer un plan ». Deux échantillons identiques le 2026-11-01 | https://safeplace.teepee.fr/#/viewData/FFF3B773/7FD13DF2/CESuiviDesPlans/CESuiviDesPlans |
| ce | Demandes de fiches de contrôle, depuis le menu CE. Deux échantillons identiques le 2026-11-01 | https://safeplace.teepee.fr/#/viewData/FFF3B773/BA54A806/BEImpleMentationDesFichesDeControLeQualite/BEImpleMentationDesFichesDeControLeQualite |
| accueil, offre, achats, ce | Quart d'heures QSE | https://safeplace.teepee.fr/#/viewData/92F82BEE/4231E439/14DHeureQHSE/QuartDHeureSeCuriteEnvironnement |

Non-conformités a été relevée à nouveau par Bastou le 2026-10-10 : le formulaire est
passé sur sa vue `FicheDeNonConformiteV3`, l'ancienne vue `FicheDeNonConformite` ne sert
plus. La liste « Ouvrir » n'a pas bougé. Le `?context=` fourni a été retiré comme pour
les autres.

Non-conformités et Quart d'heures sont des registres numérotés, chaque saisie annulée y
creuse un trou : Bastou a tranché, les boutons restent sur l'accueil.

Évaluation prestataire a été relevée par Bastou le 2026-10-08, en un seul échantillon,
avec un `?context=` retiré comme pour les autres. Le même lien sert au bouton Saisir et
au bouton « Copier le lien », que les acheteurs envoient au conducteur de travaux qui
évalue : depuis le 2026-12-22, la vue est
`HA0901EvaluationV3Test`, celle du menu HA. Son identifiant contient « Test » car TeePee ne
renomme pas les identifiants, c'est bien la vue de production. Même chose pour
`EntrepriseAchatsTest`, la vue Achats de la fiche entreprise, relevée le 2026-12-22 avec le
bouton Saisir du panel.

Le rapport Power BI `D35E43C6` est celui que TeePee nomme « HA · Panel d'entreprise ». Il
s'appelle « CRM » sur la page offre et « Panel d'entreprises et CRM » sur la page achats.

Relevé mais **non posé** :

| Carte | URL de saisie |
|---|---|
| IN PV de livraison | https://safeplace.teepee.fr/#/viewData/F427C2AF/D956BEFD/INPVDeLivraison/FRINPVDeLivraison |

### Sur les liens de saisie

Le bouton **Saisir** de TeePee est un bouton JavaScript : le clic droit ne propose
aucun lien à copier. Pour en récupérer un, ouvrir une saisie vierge, copier l'URL de
la barre d'adresse, quitter sans enregistrer, **et recommencer une seconde fois sur le
même formulaire**.

Si les deux URL sont identiques, c'est une route générique et le raccourci est
utilisable. Si elles diffèrent, TeePee crée un brouillon au clic et l'URL désigne ce
brouillon précis : un raccourci figé renverrait alors tout le monde sur la même fiche,
et l'idée est à abandonner.
