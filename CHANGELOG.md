# Changelog

Format inspiré de [Keep a Changelog](https://keepachangelog.com/). Les versions suivent SemVer
appliqué à un produit auto-hébergé, pas à des paquets publiés : **MAJEUR** = une mise à jour exige
une intervention de l'hébergeur (variable d'environnement renommée/supprimée, étape manuelle,
changement de comportement qui casse un usage existant) ; **MINEUR** = nouvelle fonctionnalité,
mise à jour sans intervention ; **CORRECTIF** = correction de bug, sans changement de comportement
voulu. Les migrations de base de données s'appliquent automatiquement au démarrage
(`docker-entrypoint.sh` → `prisma migrate deploy`) : ce n'est jamais, à lui seul, ce qui justifie
un MAJEUR.

## [Non publié]

### Retiré

- **Virement, chèque et espèces.** opbs n'encaisse plus rien lui-même et ne garde aucune information de
  paiement : tout passe par un prestataire (Stripe, PayPal, Mollie…). Le module « Virement bancaire »,
  l'IBAN de la fiche société et son impression au pied des factures disparaissent ; la mise à jour les
  efface de la base.
- **Avant de mettre à jour, si vous encaissiez par virement :** activez un prestataire dans Paramètres ›
  Encaissement, et marquez payées les factures déjà réglées. Ensuite, vos clients ne pourront ni commander
  ni payer tant qu'aucun prestataire n'est actif. Relisez aussi les textes où un IBAN a pu être saisi :
  pied de facture, mentions légales, CGV, modèles d'e-mail, pages de contenu. Supprimez enfin vos
  anciennes sauvegardes quand vous n'en aurez plus besoin : elles contiennent encore l'ancien.
- **Cartes et mandats des clients.** opbs ne garde plus la marque, les derniers chiffres ni l'échéance : il
  les relit chez le prestataire quand la page s'affiche, et la mise à jour efface ce qui était gardé. Si le
  prestataire ne répond pas, ou si la carte n'existe plus chez lui, la page le dit. Un module de paiement
  installé par vos soins doit savoir relire une carte (`describeStoredMethod`), sinon elle s'affiche sans
  détail. Vos anciennes sauvegardes, celle d'avant la mise à jour comprise, contiennent encore ces détails.
- **Marquer payées plusieurs factures d'un coup.** Chaque paiement a sa propre référence chez le
  prestataire. La relance groupée reste.

### Ajouté

- **Le client voit le total exact avant de payer** : options, frais de mise en service, remise et TVA
  compris, dans sa devise. Panier, commande depuis le catalogue, offre groupée et commande passée par un
  revendeur. Un visiteur sans compte lit une estimation. Si un prix change pendant qu'il lit, la commande
  ne part pas : il voit le nouveau total et confirme. Un code promo refusé l'est dans la langue du client.
- **Un e-mail au client quand son paiement n'aboutit pas à une livraison** : somme incomplète, autre devise,
  ou code promo déjà utilisé. Il dit où est l'argent. Un nouvel événement, `order.not_delivered`, prévient vos
  webhooks et vos canaux de notification.
- **Sans prestataire de paiement qui fonctionne, le panel le dit** dès la mise en route, puis en tête de
  l'accueil et dans Paramètres › Encaissement. Vos clients lisent qu'aucun paiement n'est possible pour le
  moment, avec un lien pour vous écrire s'ils sont connectés. Relances, pénalités et suspensions se
  mettent en pause, et le décompte des délais ne reprend qu'au retour d'un prestataire. L'accueil dit
  aussi quand le worker n'a chargé aucun de vos prestataires et qu'il faut le redémarrer.
- **Une facture marquée payée avec la transaction d'une autre se voit** dans son historique dès que le
  prestataire annonce ce paiement pour l'autre facture. Tant que le prestataire n'a pas confirmé un
  paiement marqué à la main, il se rembourse depuis son tableau de bord et non depuis le panel : une
  référence mal recopiée rendrait l'argent à quelqu'un d'autre.
- **Une commande en ligne reste payable 7 jours**, durée réglable de 1 à 30 jours dans Paramètres ›
  Factures et annoncée au client avant qu'il paie. Pendant ce délai elle garde son prix, son code promo
  et ses exemplaires. Le client la retrouve dans son panier, où il peut la payer ou l'annuler ; « Panier »
  rejoint le menu de l'espace client. La page de paiement ne reste pas ouverte au-delà, à une heure près
  au pire, chez Stripe, Mercado Pago, Midtrans, Razorpay, PayU Europe et dLocal Go ; PayPal n'encaisse
  pas une commande expirée. Payée plus tard malgré tout, par exemple avec Mollie, elle est livrée. Si vos
  CGV annoncent une autre durée, réglez la même.
- **La liste des produits** dit combien d'exemplaires d'une offre limitée sont retenus par des commandes
  non payées.
- Un panier compte 50 articles au plus : une seule commande ne peut plus bloquer un grand stock.

### Corrigé

- **Effacement d'un client refusé :** sa carte était retirée chez le prestataire avant le refus, et son
  renouvellement suivant échouait. Le contrôle passe désormais avant.
- **Clients inactifs anonymisés automatiquement :** leurs cartes restaient chez le prestataire. Elles y sont
  retirées d'abord, même si vous avez désactivé ce prestataire depuis ; s'il ne répond pas, le client est
  anonymisé au passage suivant. Si vous avez supprimé son module, effacez le client depuis sa fiche.
- **Carte restée chez le prestataire** après un effacement : le journal d'audit donne les références qui
  permettent de la retirer à la main.
- **Archive de données au format CSV :** il y manquait les moyens de paiement et les mouvements du solde.
- **Registre des traitements :** il disait les e-mails non conservés après l'envoi, alors qu'une copie est
  gardée jusqu'à l'effacement du client.
- **Un code promo ne sert plus qu'à une commande par client.** On pouvait en ouvrir plusieurs avec le
  même code, puis les payer toutes avec la remise. Le code est retenu dès l'ouverture de la commande et
  rendu si elle est annulée ou expire. Le nombre maximal d'utilisations compte aussi les commandes en
  attente. Une commande annulée puis payée malgré tout, alors que son code a servi ailleurs, n'est pas
  livrée : la somme va au solde du client.
- **Un code promo expiré ou désactivé ne marche plus sur une commande en attente.** La commande cesse d'être
  payable à la fin du code, et le client en est prévenu avant de commander. Un code « valable jusqu'au 31 »
  vaut maintenant toute la journée du 31 ; il s'arrêtait la veille à minuit. Les codes déjà créés gardent leur
  ancienne heure de fin. La liste des codes dit maintenant lesquels ont expiré.
- **Annuler une commande ferme sa page de paiement** chez Stripe, Razorpay, PayU Europe, Mercado Pago,
  Midtrans et Mollie, quand le prestataire l'accepte encore. La reprendre ferme l'ancienne page, pour ne pas
  payer deux fois. Avec PayPal, la commande est revérifiée juste avant l'encaissement : annulée, expirée ou
  au code promo terminé, rien n'est débité et le client l'apprend par e-mail.
- **Le montant reçu est comparé au prix.** Une commande payée en partie, ou dans une autre devise, n'est pas
  livrée : la somme va au solde du client. Remboursée ensuite chez le prestataire, elle quitte ce solde. Une
  facture payée en partie reste due du reste. Seul Coinbase Commerce n'annonce pas la somme reçue.
- **Stripe, prélèvement SEPA** : une commande était livrée avant l'arrivée de l'argent. Elle l'est maintenant
  à sa réception, et une facture en cours de prélèvement n'ouvre plus de nouvelle page de paiement. Si la
  banque refuse, le client reçoit un e-mail et sa commande reste payable.
- **Stock limité** : deux clients ne peuvent plus commander le même dernier exemplaire. Il est retenu dès
  l'ouverture de la commande, et jusqu'à son expiration même si le client l'annule : sa page de paiement
  peut encore servir.
- **dLocal Go et PayU Europe** : une seconde tentative de paiement de la même facture était refusée,
  parce que la référence envoyée au prestataire était la même.
- **Fusionner deux fiches client** garde les codes promo déjà utilisés par la fiche absorbée.
- **Nettoyage quotidien des données :** il s'arrêtait en route après l'effacement de certains clients qui
  avaient fait une demande RGPD. Il garde aussi la trace d'une somme reçue et portée au solde.

- **Une commande payée est livrée et facturée quel que soit le moyen de paiement.** Avec PayPal, dLocal
  Go, Mercado Pago, Midtrans et PayU Europe, l'argent était encaissé sans créer ni service ni facture.
- **Une commande payée est livrée telle que le client l'a passée**, même si l'offre, une option, le code
  promo ou la devise ont changé ou disparu pendant qu'il payait. La facture porte la somme payée.
- **Une commande payée deux fois** n'est livrée qu'une fois ; le second paiement va au solde du client.
- **Stock limité** : une commande qui demande à elle seule plus d'exemplaires qu'il n'en reste est
  refusée avant le paiement.
- **Mise en service perdue** : si l'instance s'arrêtait juste après un paiement, le service restait « en
  attente » pour toujours. La notification suivante du prestataire le relance.
- **PayPal et Midtrans** : un paiement en cours de vérification ou refusé n'est plus pris pour un
  paiement reçu. **Midtrans** n'encaisse que des roupies : une autre devise est refusée, au lieu d'être
  débitée au même chiffre en roupies.
- **dLocal Go** : une panne passagère au moment de vérifier un paiement ne le fait plus perdre.
- **Mercado Pago** : la référence envoyée respecte le format qu'il impose, faute de quoi il pouvait
  refuser d'ouvrir le paiement.
- **Commandes en attente de paiement** : gardées 60 jours après leur expiration, le temps qu'un paiement
  tardif soit confirmé, quel que soit le réglage « Paniers abandonnés ». Une offre ou une option qu'elles
  désignent ne peut pas être supprimée d'ici là, seulement retirée de la vente. Elles figurent dans
  l'export et le registre RGPD, et sont effacées avec le client.
- **Fusionner deux fiches client** échouait dès que la fiche absorbée avait commandé en ligne, exercé un
  droit RGPD ou reçu une zone DNS.
- **La carte utilisée pour payer une offre groupée** est mémorisée, comme pour une autre commande.
- **Avant la mise à jour**, laisser aboutir les paiements en cours : une page de paiement ouverte sous
  l'ancienne version et réglée sous la nouvelle n'est pas livrée d'elle-même.
- **Réponses aux tickets par e-mail** (`IMAP_HOST`) : la relève se bloquait au premier message reçu,
  puis arrêtait le worker, donc aussi la facturation et les mises en service, le temps qu'il redémarre.
  Un message illisible, ou au HTML démesuré, est maintenant écarté et signalé dans Paramètres › Courrier
  entrant, sans retenir les suivants. Une réponse envoyée seulement en HTML avec une pièce jointe garde
  son texte, au lieu d'arriver vide. Les réponses restées non lues dans la boîte rejoignent leur ticket
  au premier passage après la mise à jour.
- **Réglages d'un domaine saisis dans le panel** : serveurs de noms, contact titulaire, verrou de
  transfert et confidentialité WHOIS sont enregistrés, et transmis au registrar quand son module sait
  le faire (le registrar manuel ne le sait pas : reportez-les chez lui). Le panel annonçait « Domaine
  mis à jour » sans rien changer : revérifiez ceux que vous aviez modifiés.
- **Effacement RGPD** : les coordonnées du titulaire disparaissent aussi des domaines du client.
  L'effacement est refusé tant qu'un enregistrement ou un renouvellement de domaine est en cours. Le
  registrar garde ses propres coordonnées : le panel rappelle de lui demander de les effacer.

## [1.3.1] - 2026-12-23

### Corrigé

- **Images plus légères.** Elles ne contiennent plus que le programme compilé : le code source des
  paquets internes, les tests et le cache de compilation y étaient restés. Aucun changement de
  comportement.

## [1.3.0] - 2026-12-23

### Ajouté

- **Licence : gratuit jusqu'à 50 clients actifs.** Paramètres › Licence montre les clients actifs
  (au moins un service non résilié ; une commande compte dès qu'elle est payée), ce que la licence couvre, son échéance et l'identifiant de
  l'instance, et reçoit une clé payante. Le worker obtient chaque jour la clé de l'instance auprès
  du serveur de licences (`OPBS_LICENCE_SERVER_URL`, trois données envoyées : identifiant, version,
  nombre de clients actifs) ; un serveur injoignable n'a aucun effet. Sous licence gratuite, le
  portail affiche « Propulsé par opbs » (îlot de thème `powered-by`, SDK 0.38.0). Au-delà de ce que
  couvre la licence, un bandeau prévient dans le panel ; après 30 jours, l'instance refuse la
  création de produits et les nouvelles commandes, sans jamais toucher à la facturation, aux
  renouvellements, aux services ni au support. Contrat de licence 1.1.

### Corrigé

- **Un domaine pris pour dix ans était facturé un an.** La commande facture chaque année : la première
  au prix d'enregistrement, les suivantes au prix de renouvellement.
- **Le registrar était appelé dès la commande, avant le paiement.** Un domaine n'est enregistré ou
  renouvelé qu'une fois sa facture réglée, quel que soit le moyen de paiement, et jamais si elle a été
  remboursée ou créditée en entier entre-temps. Tant qu'elle ne l'est pas, le domaine est « En attente
  de paiement » ; l'annuler libère le nom.
- **Un renouvellement payé autrement que par prélèvement automatique n'était pas transmis au
  registrar.** Virement, chèque, solde du client ou paiement depuis l'espace client le déclenchent
  désormais aussi. La facture part 30 jours avant l'expiration, pour laisser le temps de la régler, et
  la date d'expiration n'avance qu'une fois le domaine réellement renouvelé.
- **Le renouvellement d'un domaine était facturé au prix d'enregistrement.** Il l'est au prix de
  renouvellement que le site affiche le jour de la facture. La recherche affiche les prix taxes
  comprises, pour la durée choisie, dans la devise du client.
- **Domaines déjà vendus** : la mise à jour signale dans « Domaines à traiter » les renouvellements
  payés qui n'ont peut-être jamais été transmis au registrar, et les enregistrements restés en attente
  ou en erreur. À vérifier un par un chez le registrar.
- **Domaines dans le panel** : l'accueil compte les « Domaines à traiter » et la liste les filtre. La
  fiche dit où en est la demande, la réponse du registrar, et permet de la relancer, de confirmer une
  opération faite à la main ou d'y renoncer. « Renouveler sans facturer » remplace « Forcer un
  renouvellement », qui achetait des années sans dire qu'elles étaient aux frais de l'hébergeur.
  Un enregistrement refusé est retenté trois fois ; un renouvellement ne l'est jamais seul, il a pu
  aboutir. **API** : `POST /domains/:id/actions/{retry,complete,abandon}`, filtre
  `GET /domains?needsStaff=true`, statut `PENDING_PAYMENT`.
- **Domaines dans l'espace client** : la fiche dit s'il reste une facture à régler, avec son lien, si
  l'opération est en cours, ou si le domaine ne sera pas renouvelé. Désactiver le renouvellement
  automatique arrête aussi la facturation et annule la facture de renouvellement encore à régler. Les
  e-mails de renouvellement et de relance donnent la date d'expiration, et une facture de domaine ne
  porte plus de pénalité de retard. Un nom au prix particulier (« premium ») ne se commande plus en
  ligne au tarif ordinaire, et un nom que le registrar ne sait pas vérifier peut enfin être commandé.
  Le renouvellement anticipé et le changement d'offre ne sont plus proposés pour un domaine.
- **Une facture déjà réglée ou créditée en partie était prélevée en entier.** Prélèvement
  automatique, relances, bouton « Payer », pointage manuel et pénalité en pourcentage partent du reste
  dû. Un paiement reçu en trop, ou sur une facture annulée entre-temps, va sur le solde du client, qui
  en est prévenu par e-mail. Sous 0,50, minimum des passerelles, aucun prélèvement n'est tenté.
- **Un avoir ne profitait pas au client.** Un avoir réduit d'abord la facture impayée de
  l'abonnement ; ce que le client avait déjà payé revient sur son solde, dans la limite de ce qu'il a
  réellement versé. Le solde se déduit seul de la facture suivante de ses services (renouvellement,
  changement d'offre, option), crédits offerts et parrainage compris ; une nouvelle commande se règle à
  part. Le client reçoit un e-mail, voit l'avoir et le reste à payer sur sa facture et télécharge le
  PDF, qui désigne la facture rectifiée par son numéro et sa date.
- **Avoir créé depuis le panel** : on choisit la facture dans une liste, le montant se saisit en
  unités et ne peut pas dépasser ce qu'elle permet encore de créditer ; devise et TVA viennent de la
  facture (l'avoir sortait toujours en euros). Un avoir sans facture n'est plus possible : un geste
  commercial se fait en créditant le solde du client. **API** : `POST /credit-notes` exige
  `allocations`, dont la somme vaut `amountCents`.
- **Litiges.** Une somme déjà rendue au solde par un avoir, dépensée, puis reprise par la banque du
  client redevient due sur la facture contestée. « Marquer payée » sur une facture contestée dont
  l'argent est toujours là clôt le litige sans enregistrer un second paiement ; si la banque tranche
  ensuite pour le client, la facture redevient contestée. Un litige PayPal retiré par l'acheteur
  n'est plus compté comme perdu ; une issue ambiguë laisse la facture contestée.
- **Remboursement après un avoir** : la somme que l'avoir avait rendue au solde y est reprise et
  versée sur la carte, au lieu d'être rendue deux fois. Le panel l'annonce avant de confirmer. Elle
  quitte le solde avant l'appel au prestataire et y revient s'il refuse. Un panier de plusieurs
  factures remboursé chez le prestataire est réparti sur elles, au lieu de la première seule.
- **Avoir : identité et TVA de la facture corrigée**, plus celles du jour. Un client qui avait changé
  de pays faussait la TVA déclarée par pays. Des avoirs successifs rendent exactement la taxe
  facturée, au centime. L'avoir d'une période remisée est calculé au prorata de ce qui a été payé,
  l'offre et chaque option sur leur propre facture.
  L'export comptable cite la facture corrigée, et une facture annulée ne peut plus recevoir d'avoir.
- **Solder la dernière facture d'un abonnement résilié ne rallume plus la machine**, quel que soit le
  moyen de paiement : le service repartait sans plus jamais être facturé ni supprimé.
- **Deux paiements d'une même facture** : on ne peut plus pointer un règlement à la main pendant
  qu'un prélèvement est en cours, et un prélèvement qui aboutit sur une facture déjà réglée va au
  solde du client au lieu de disparaître.
- **Rapports de TVA et seuil de 10 000 €** : les brouillons n'y comptent plus. Le montant en retard
  de la liste des clients est le reste dû. L'export RGPD contient les mouvements du solde.
- **Panier et offre groupée dans une autre devise** : la base taxable est la somme des lignes
  converties, le total ne s'écarte plus d'un centime de ses lignes.
- **Contrat d'extension `0.39.0`**, additif : `remainingFormatted`, `paidFormatted`,
  `returnedFormatted` et `creditNotes` dans les vues de facturation. Les thèmes `encre` et Argile
  (2.6.0) les affichent.
- **Factures et avoirs lisibles au-delà de 999 €.** Le PDF écrivait « 1 /234,50 EUR » et mettait un
  guillemet à la place du signe moins. Il montre aussi ce qu'un avoir a rendu sur le solde du client.
- **L'historique d'un client appelait « Paiement reçu » l'argent qu'on lui rend.** Il distingue
  l'encaissement, le remboursement et la somme rendue sur le solde. Le total « Encaissé » de la liste
  des factures ne compte plus ce qui a été rendu par un avoir.
- **Panel** : un montant de remboursement illisible remboursait tout, il est refusé et le bouton
  annonce la somme. Le formulaire d'avoir dit ce qu'il retire du reste à payer et ce qui revient au
  client. « Clore le litige » remplace « Marquer payée » quand une facture contestée est déjà payée.
- **Le préavis de renouvellement annonçait un montant trop bas** : le prix de base hors taxe, sans
  options, suppléments ni TVA. Il annonce le total de la facture à venir, dépassements de quota déjà
  constatés compris. Un client qui a demandé sa résiliation n'en reçoit plus.
- **Une facture remisée portait des totaux faux.** Le sous-total hors taxe était celui d'avant
  remise sur le PDF, dans le fichier Factur-X (que la norme refusait), dans l'export comptable, dans
  les rapports de TVA (OSS, autoliquidation, sales tax) et dans le suivi du seuil de 10 000 €. Une
  facture de 20,00 € remisée de 2,00 € affichait 20,00 + 3,60 = 21,60, et l'export comptait 1,60 €
  de TVA au lieu de 3,60 €. Un export déjà remis au comptable qui contient des factures remisées est
  à refaire.
- **Un changement d'offre laissait les options de l'offre quittée facturées et appliquées.** Les
  options configurables de l'offre quittée sont désormais retirées et leur part non consommée
  remboursée au prorata, sur une ligne distincte de la facture d'ajustement ou dans l'avoir ; elles
  ne sont plus facturées au renouvellement ni réappliquées au redimensionnement, qui ramenait la
  machine à la RAM de l'option. Les saisies libres (clé SSH, domaine) sont conservées. L'aperçu du
  portail annonce les options retirées et leur remboursement, au centime près de ce qui est émis.
  Un renouvellement et un changement d'offre simultanés ne facturent plus un état périmé. Les
  renouvellements déjà facturés avec les options d'une offre quittée ne sont pas repris : le
  trop-perçu se rembourse par un avoir émis à la main.
- **Un client qui résiliait pendant le passage quotidien des renouvellements recevait une facture de
  plus**, prélevée si une carte était enregistrée. L'abonnement résilié, ou en résiliation à
  l'échéance, n'est plus facturé.
- **Textes superposés sur les factures et les avoirs PDF.** Une désignation de plus d'une ligne
  recouvrait la ligne suivante, et « Facturé à » s'imprimait sur le numéro de TVA de l'hébergeur dès
  que toutes ses coordonnées étaient renseignées.
- **Factur-X : une ligne en déduction portait un prix unitaire négatif**, que la norme EN 16931
  refuse (BR-27). Le signe est porté par la quantité, le total de ligne ne change pas.
- **Pages de connexion plus larges que l'écran sur téléphone.** Connexion, inscription, mot de passe
  oublié, retour SSO et invitation dépassaient de quelques dizaines de pixels et se coupaient à
  gauche ; la carte se limite désormais à la place disponible, avec tous les thèmes.
- **Notifications du panel muettes pour un lecteur d'écran.** Succès et erreurs s'affichaient en bas
  de l'écran sans être annoncés.

### Sécurité

- **Next.js 16.5 et dépendances corrigées.** Next.js passe de 16.3 à 16.5.3 sur les trois
  applications web : les versions 16.0 à 16.4.0 permettaient une exécution de code à distance sans
  authentification. Les copies vulnérables de `body-parser`, `multer`, `zod`, `effect`,
  `cross-spawn` et `domutils` (lecture des e-mails entrants) sont forcées vers leur version
  corrigée ; il ne reste aucun avis élevé ou critique.
- **Limitation de débit des connexions comptée par visiteur.** Les routes d'authentification
  (connexion, mot de passe oublié, inscription, SSO, invitation) étaient limitées à 5 essais par
  minute et par adresse vue par l'API, c'est-à-dire celle du conteneur portail ou du panel : cinq
  mauvais mots de passe par minute depuis une seule machine refusaient la connexion à tous les
  clients (ou à tout le staff). La limite compte désormais par IP client réelle, et un second
  limiteur compte par adresse e-mail visée (10 essais par quart d'heure et par route), sauf sur
  « mot de passe oublié » : là, il aurait laissé un attaquant épuiser la limite au nom de sa
  victime. Un seul lien de réinitialisation part au plus toutes les deux minutes par compte. L'IP
  retenue est le **dernier** élément de `X-Forwarded-For`, celui qu'écrit le reverse proxy, et non
  plus le premier, que l'appelant choisit : il servait aussi à l'historique de sessions, à la
  détection de connexion suspecte et à la preuve d'acceptation des CGV. Chaque appel du portail et
  du panel à l'API relaie désormais l'IP du visiteur, pas seulement ceux qui y pensaient.
- **Le SSO exige la passkey d'un compte qui n'a qu'elle comme second facteur.** Un client protégé
  par passkey sans TOTP obtenait une session sur simple présentation de son identité Google ou
  OIDC. Le portail propose maintenant la passkey après le retour du fournisseur, et les échecs du
  second facteur SSO comptent au verrouillage du compte.
- **Routes staff fermées sur le domaine public.** Le `Caddyfile` fourni renvoie 404 sur
  `/api/v1/auth/staff/*`, les comptes staff, les rôles, les clés d'API et l'impersonation sur le
  domaine principal et les domaines de revendeurs (le panel les joint par l'adresse interne), et
  réécrit `X-Forwarded-For` sur `/api/v1/*`. **Hébergeurs sous nginx** : reportez la nouvelle ligne
  `location` et `proxy_set_header X-Forwarded-For $remote_addr;` de `infra/DEPLOY.md`.
- **Sessions client révocables.** Le jeton du portail porte l'identifiant de sa session, revérifié
  à chaque requête : la déconnexion le coupe côté serveur, changer son mot de passe ou son adresse
  ferme les autres sessions, une réinitialisation les ferme toutes (titulaires, sous-utilisateurs
  et staff). Les jetons émis avant cette version sont refusés : chaque client se reconnecte une fois.
- **Un second facteur ne se retire plus sans preuve.** Configurer un TOTP ne remplace plus un TOTP
  actif (il faut d'abord le désactiver avec un code), supprimer une passkey demande le mot de
  passe, et chaque ajout ou retrait de facteur est signalé par e-mail. Un code TOTP ne sert
  qu'une fois.
- **Emprunt d'identité borné.** Pendant un emprunt, l'agent ne peut ni lier une identité SSO, ni
  toucher à la 2FA, aux passkeys, au mot de passe, à l'adresse ou à la phrase anti-hameçonnage, ni
  inviter un sous-utilisateur ; chaque écriture est journalisée à son nom. L'accès tombe dès que
  l'agent est désactivé ou perd la permission, et l'ouverture re-vérifie sa passkey comme son TOTP.
  Si cette vérification prend plus de quelques secondes, le navigateur bloque l'ouverture de
  l'onglet : le panel le dit et affiche un lien vers l'espace du client au lieu de ne rien faire.
- **Effacement RGPD complet.** Identités SSO, passkeys, sous-utilisateurs et historique de
  connexions disparaissent avec le compte, qui ne peut plus être rouvert par aucun chemin.
- **Rôles et clés d'API bornés par l'acteur.** Un agent ne peut attribuer ni modifier un rôle plus
  étendu que le sien ; une clé d'API n'a que des portées connues, chacune exigeant la permission
  correspondante chez son créateur, cesse de valoir quand il est désactivé, et sa création comme sa
  révocation sont journalisées. Une clé existante créée avec une portée inconnue ne donne plus
  accès à rien.
- **Divers.** Le journal de l'API n'écrit plus la clé d'API ni le jeton d'aperçu de thème ; le
  retour SSO n'est accepté que dans le navigateur qui l'a démarré ; le panel refuse les écritures
  venues d'une autre origine et son affichage en cadre ; les adresses de compte sont normalisées
  en minuscules (migration incluse) et un changement d'adresse est signalé à l'ancienne, avant
  d'être enregistré ; le
  compteur de verrouillage résiste aux tentatives simultanées ; les événements d'authentification
  staff entrent au journal d'audit.
- **Dépendances.** Côté API, `body-parser` 2.4.0 et `multer` 2.5.0 ferment deux dénis de
  service atteignables depuis `/api/v1` ; `nodemailer`, `qs` et `ip-address` reçoivent des
  correctifs modérés. Avis publiés depuis : `cross-spawn` 7.1.2 (injection de commande sous
  Windows, critique), `minimatch` 11.0.19 et `effect` 3.22.6 (dénis de service par expression
  régulière), tous tirés par l'outillage ou Prisma. `pnpm audit --prod` ne signale plus rien de
  niveau élevé.

## [1.2.0] - 2026-10-11

### Ajouté

- **État des services et tarifs des domaines sur l'accueil.** Sous le héros, une ligne dit combien
  de nœuds publiés sur la page de statut sont en ligne et leur disponibilité mesurée « sur les N
  derniers jours » ; plus bas, une section « Domaines » liste six extensions en vente au plus, avec
  leur prix d'enregistrement pour un an, hors taxe, dans la devise de leur grille tarifaire (la
  commande convertit ensuite dans la devise du client), et un lien vers la recherche de domaine.
  Chaque bloc se charge à part : le héros n'attend pas leurs données, et un bloc sans donnée est
  absent, jamais rempli d'un chiffre par défaut. Le comparatif d'offres de l'accueil affiche ses
  prix dans la devise choisie par le visiteur au sélecteur, comme le catalogue. Le bandeau
  n'apparaît que si l'instance publie sa page de statut (`STATUS_PAGE_URL` en `http(s)`, variable
  existante), jamais sous le domaine d'un revendeur, et seulement si les relevés le soutiennent :
  un relevé de moins de cinq minutes, au moins un jour d'historique et 90 % des relevés attendus.
  Un worker arrêté fait donc disparaître le bandeau au lieu de laisser « 100 % ». La disponibilité
  est arrondie par défaut au dixième (99,95 % s'affiche 99,9 %). Deux routes publiques de lecture,
  sans authentification et hors limiteur global : `GET /api/v1/status/summary` (calcul en cache
  60 s) et `GET /api/v1/domain-tld-pricing/public` (paginée, un tarif par extension, celui que la
  recherche et la commande retiennent). Elles ne publient ni libellé de nœud, ni registrar, ni prix
  de renouvellement ou de transfert. Aucune variable d'environnement nouvelle.
- **« Créer un compte » dans la navigation de la vitrine**, juste après « Connexion », quand
  l'inscription publique est ouverte et jamais pour un client déjà connecté. La navigation des
  gabarits, celle des thèmes livrés, le retire sous le domaine d'un revendeur (l'inscription
  publique ne rattache pas au revendeur) ; l'en-tête de repli, servi quand le thème actif n'a pas
  d'enveloppe, le propose encore à cet endroit (écart connu). Les thèmes `classic` et
  `encre` mettent en avant cette action, ou « Connexion » si l'inscription est fermée, au lieu du
  dernier lien de la barre, qui devenait une page de l'hébergeur dès qu'il en publiait une. Un
  thème tiers qui affiche toute la navigation gagne ce lien.
- **Contrat d'extension `0.37.0`**, additif à une exception annoncée (le lien « Créer un compte »
  ci-dessus), plancher inchangé (`0.16.0`). Le contexte de l'accueil thémé (`ThemeHomeView`) reçoit
  `statusSummary`, absent dans les mêmes cas que le bandeau, et `tldPrices`, prix d'enregistrement
  seulement, tous deux mis en forme dans la locale de l'instance, mention hors taxe comprise. Un
  thème qui les lit déclare `^0.37.0`. Le thème `encre` les affiche en français, anglais et
  allemand. Le thème d'exemple « Argile » 2.4.0 gagne deux blocs d'accueil, « État des services »
  et « Prix des noms de domaine », désactivables et ordonnables au panel, et place « Créer un
  compte » dans la colonne « Votre compte » de son pied de page.

### Corrigé

- **Une page démesurée rendait un 500 sur toutes les listes paginées.** `page` n'avait pas de
  maximum : `GET /kb/articles?page=100000000000000000000` (comme les routes publiques de l'accueil)
  faisait déborder l'`OFFSET` SQL, bigint hors plage ou notation exponentielle. `page` est borné à
  1 000 000 (10^8 lignes de décalage au plus à 100 lignes par page) ; au-delà, la route répond 400
  comme pour tout autre paramètre invalide.
- **Un changement d'offre nommait les offres « [object Object] ».** La ligne de la facture
  d'ajustement et le motif de l'avoir de rétrogradation interpolaient `Product.name`, un JSON
  localisé, dans une chaîne. Les noms sont désormais résolus dans la langue du client, avec repli sur
  la langue de l'instance, comme les autres documents (`resolveLocalizedText`).
- **Une commande de domaine figeait le prix brut du registrar en devise de base.** Quand le
  registrar facture dans une autre devise que celle de l'instance, `baseCurrencyUnitPriceCents`
  recevait le prix du registrar tel quel au lieu de sa conversion : MRR, ARPU, MRR par client et
  échéancier des renouvellements s'en trouvaient faussés.
- **La pénalité de retard fixe n'était pas convertie.** Le montant fixe de la politique est saisi en
  devise de base : sur une facture en dollars, 10,00 € devenaient 10,00 $, avec une contre-valeur en
  devise de base fausse. Il est converti dans la devise de la facture, avec la même source de taux
  que sa contre-valeur de base. Une facture en devise de base ne change pas.
- **Les options configurables d'un client facturé hors devise de base se renouvelaient au mauvais
  prix.** À la commande, la facture convertissait le delta d'une option dans la devise du client,
  mais la sélection mémorisait la valeur du catalogue, en devise de base ; le renouvellement (et le
  renouvellement anticipé, et le total « prochaine facture » de la fiche client) l'ajoutait tel
  quel au prix de l'abonnement, déjà converti : 5,00 € d'option devenaient 5,00 $ au lieu de 5,50 $
  à 1,10, dès la deuxième échéance. Le montant converti est désormais figé sur la sélection à la
  commande, comme `unitPriceCents` et comme les add-ons, et relu tel quel ; la valeur du catalogue
  est gardée à part (`baseCurrencyPriceDeltaCents`). Une migration reprend les sélections
  existantes des abonnements en devise étrangère : le montant de leur toute première facture
  quand il est identifiable, sinon le rapport entre le prix converti de l'abonnement et son prix
  de base. Leur prochaine facture de renouvellement reprend donc ce montant ; les factures déjà
  émises avec l'ancien montant ne sont pas corrigées, une régularisation par avoir reste à la main.

## [1.1.0] - 2026-10-10

### Ajouté

- **Réglages de thème liés à la feuille de style** (contrat `0.33.0`). Un réglage de thème peut
  remplacer un token (`token`) ou poser une variable CSS du thème (`cssVar`) ; nouveaux types
  `color` (sélecteur + contraste) et `order` (ordre des blocs, liste déplaçable), curseur pour un
  nombre borné, champs conditionnels (`visibleWhen`) et palettes (`options[].sets`). Les réglages
  s'insèrent entre les tokens du thème et la marque de Paramètres › Identité, qui garde le dernier
  mot — le panel signale le champ ainsi remplacé. Le thème « Argile » passe de 25 à 78 réglages :
  palettes, couleurs, arrondi, densité, largeur, polices, style de barre, dispositions du hero et
  des pages de connexion, ordre des blocs de l'accueil, colonnes, catalogue en liste, pied compact
  ou encre, liens sociaux. Les thèmes et modules tiers doivent déclarer `^0.33.0`.
- **Contenu d'hébergeur dans un thème** (contrat `0.33.0`) : réglages de type `list` (éléments
  composés, ajoutés et ordonnés au panel) et textes `localized` (une valeur par langue, saisie
  par onglets ; le portail relaie la langue du visiteur aux rendus publics). « Argile » 1.2.0
  gagne un bandeau d'annonce, des avis clients, des logos partenaires et une FAQ, et tous ses
  textes sont traduisibles. Une liste peut porter le contenu d'origine du thème (`defaultValue`
  en JSON) : « Argile » 1.3.0 rend ainsi modifiables ses six contenus jusque-là écrits en dur —
  ligne de confiance, étapes du déroulé, rubriques de l'espace client, cartes de ressources,
  points du bandeau de fin — avec choix d'icône par élément, et le pied de page accepte trois
  colonnes de liens libres.
- **Thèmes traduisibles** (contrat `0.33.0`). Un thème livre ses libellés dans `locales/<langue>.json`
  et les lit sous `t` ; la langue du visiteur s'applique, avec repli clé par clé sur celle de
  l'instance. « Argile » 1.5.0 est traduit en français, anglais et allemand (120 libellés, contenus livrés compris) — ses
  pages ne mélangent plus ses propres textes, jusque-là francophones, avec ceux du noyau, eux
  traduits. Les titres et accroches du panier, des domaines, de l'aide, de l'inscription et des
  cinq documents légaux deviennent en outre des réglages.
- **Mode sombre** (contrat `0.33.0`). Un thème déclare sa palette sombre (`theme.tokensDark`) et
  l'hébergeur choisit l'apparence du site : toujours claire, toujours sombre, ou selon le système
  du visiteur. Les couleurs de marque de Paramètres › Identité s'appliquent aux deux palettes, et
  les couleurs de texte lisibles sur un aplat sont recalculées pour chacune. « Argile » 1.4.0
  livre sa palette « nuit » et expose ses sept couleurs sombres.
- **Réglages de thème : images, longueurs maximales et captures** (contrat `0.28.0`). Un réglage
  peut être de type `image` (thèmes seulement) et déclarer `maxLength` ; un thème peut livrer une
  capture d'écran (`theme.screenshot`) pour le sélecteur. Le thème « Argile » déclare son image
  d'accueil en `image` et borne ses textes. Les thèmes tiers doivent déclarer `^0.28.0`. Une
  adresse de réglage qui n'est ni `https:`, ni `http:`, ni un chemin du site n'atteint jamais un
  gabarit : Liquid échappe le HTML, pas le protocole, et un `javascript:` dans un `href`
  s'exécuterait.
- **Les réglages d'un thème passent par un brouillon.** Chaque modification est enregistrée en
  brouillon pendant la saisie, invisible des visiteurs, puis publiée (ou abandonnée) d'un clic. Deux
  administrateurs sur la même page ne s'écrasent plus : le second est prévenu que le brouillon a
  changé. Publication et abandon sont inscrits au journal d'audit.
- **Aperçu d'un thème avant de le publier ou de l'appliquer.** La page d'un thème montre la vitrine
  dans un cadre, avec le brouillon en cours : choix de la page (accueil, catalogue, connexion…) et de
  la largeur (mobile, tablette, bureau), rechargement après chaque enregistrement. Fonctionne aussi
  pour un thème qui n'est pas appliqué, depuis le lien « Aperçu » du sélecteur. Les visiteurs ne
  voient jamais le brouillon : l'aperçu passe par un jeton lié à la session du panel, revérifié à
  chaque page (compte actif, session ouverte, droit `themes.write`).
- **Téléversement d'images dans les réglages de thème.** Un réglage `image` propose « Téléverser /
  Remplacer / Retirer » : PNG, JPEG ou WebP, 5 Mo au plus. Le type est vérifié sur les octets (un
  fichier renommé n'y change rien, le SVG est refusé) et les métadonnées — position GPS d'une photo
  de téléphone, commentaires — sont retirées avant stockage. Les images vivent en base (table
  `theme_media`), donc dans les sauvegardes `backup.sh` existantes, dans la limite de 200 fichiers et
  150 Mo ; celles que plus aucun réglage ne cite sont supprimées 24 h après leur envoi, lors d'une
  publication ou d'un abandon.
- **Vignettes dans le sélecteur de thèmes.** Chaque carte montre la capture du thème (`classic`,
  `encre`, « Argile » et « Kiosque » en livrent une) ou, à défaut, une page miniature dessinée avec
  ses propres couleurs, son rayon et sa police de titres. Un badge signale un brouillon non publié.
  La description de « Classique » disait encore « sombre et violet » : elle décrit désormais le
  thème clair qu'il est devenu.
- **Formulaire de réglages plus lisible.** Les cases « Activé / Désactivé » deviennent des
  interrupteurs, une image s'affiche en vignette (et le dit quand l'adresse ne mène à rien), un texte
  borné montre son compteur. Sur la page d'un thème, chaque champ modifié porte une pastille « Non
  publié » et un bouton pour revenir à sa valeur d'origine, et une barre de sections mène à chaque
  groupe. Interrupteur, vignette et compteur valent aussi pour la configuration des modules.
- **Un thème a sa page de configuration** (contrat `0.27.0`). Il déclare `theme.settings` dans son
  manifeste — les mêmes `ConfigField` que les modules, avec un `group` pour les répartir en
  sections et un nouveau type `url` pour les images — et le panel en rend le formulaire dans
  Paramètres › Système › Thèmes › Configurer. Les valeurs arrivent aux gabarits sous `settings`,
  dans l'enveloppe comme dans chaque vue. Jusqu'ici un thème n'était paramétrable que par ses
  couleurs : tout le reste — titres, accroches, libellés de boutons, image de présentation, blocs à
  montrer ou non — vivait en dur dans ses gabarits, et un hébergeur qui voulait changer une phrase
  devait éditer un `.liquid` par SSH, pour le perdre à la mise à jour suivante du thème.
  `password` et `provider` y sont refusés : un thème n'exécute aucun code, il n'a ni secret à garder
  ni fournisseur à piloter.
- **Le thème d'exemple « Argile » déclare 25 réglages**, répartis en quatre sections (Navigation,
  Accueil — en-tête, Accueil — sections, Présentation) : de quoi refaire sa vitrine sans ouvrir un
  fichier.
- **Le contexte d'un thème porte le catalogue là où il en a besoin** (contrat `0.26.0`, purement
  additif). La page d'accueil reçoit `sections`, `bundles` et `commitments` ; l'enveloppe reçoit
  `catalogFamilies` — **l'arbre des catégories publiées**, chacune avec ses sous-familles, ses
  offres, son prix d'appel et le compte de sa branche —, de quoi écrire le menu déroulant à
  colonnes qu'a toute vitrine d'hébergeur ; chaque section porte `fromPriceFormatted`, le prix de
  son offre la moins chère. Sans eux, un gabarit ne pouvait annoncer une offre ou un prix de départ
  qu'en l'écrivant en dur — c'est-à-dire en publiant le catalogue d'un autre hébergeur que celui
  qui installe le thème. `fromPriceFormatted` est calculé par le noyau parce qu'un gabarit ne le
  peut pas : les prix lui arrivent déjà mis en forme, et trier des chaînes place « 11,88 » avant
  « 2,39 ».
- **Thème d'exemple « Argile »** (`examples/extensions/theme-argile`) : colonne unique, cartes
  arrondies, navigation en pilule flottante à deux étages avec menu des familles. Couvre les 12
  vues de la vitrine et les 8 pages d'authentification, sans une seule couleur littérale dans sa
  feuille — tout descend des tokens, donc la couleur de marque du panel recolore la page entière.
- `pnpm check-extension` refuse un `{% render %}` / `{% include %}` dont la cible n'existe pas dans
  le thème. Le chemin part de la racine du thème, pas du gabarit qui l'écrit : en relatif, LiquidJS
  lève une erreur, le noyau retombe sur son écran React et la page reste parfaitement
  présentable — sans qu'une ligne du thème ne s'affiche, et sans que rien ne le signale.
- **Fiche client en onglets** (vue d'ensemble, services, facturation, support, sécurité), avec un
  bandeau « À traiter » (compte verrouillé, e-mail rejeté ou jamais vérifié, factures impayées, SLA
  dépassé, risque élevé, double authentification absente), les tickets, sous-utilisateurs, moyens de
  paiement et connexions récentes du client, des actions rapides, une chronologie filtrable et des
  notes internes épinglables (`customers.notes.write`). Un cycle de facturation par abonnement :
  période courante, prochaine échéance, résiliation programmée.
- **Liste des clients** : filtres Revendeurs et Verrouillés, colonne et tri par impayé, recherche
  par numéro de facture. **Liste des abonnements** : recherche, filtres par statut avec compteurs,
  tri par échéance ou par client, résiliation programmée, menu d'actions par ligne et panneau de
  création. **Catalogue** : l'arbre des catégories passe dans la page Produits (glisser-déposer,
  renommer, masquer, supprimer), et le tableau change la catégorie d'un produit sur place.
- **Installation en une commande** : `install.sh` (miroir `opbs-deploy`) vérifie Docker, récupère
  les fichiers de déploiement, demande le domaine et l'adresse Let's Encrypt, contrôle le DNS des
  trois noms, laisse de côté le Caddy fourni si les ports 80/443 sont pris, écrit lui-même le `.env`
  (aucun secret), démarre l'instance puis affiche la clé de chiffrement à conserver et le lien de
  l'assistant, jeton compris. Relancé, il ne régénère rien : c'est aussi la commande de mise à jour.
  Mode sans terminal par variables (`OPBS_DOMAIN`, `OPBS_ACME_EMAIL`, `OPBS_KEY_FILE`…).
- **Sauvegarde de la clé de chiffrement** : `backup.sh --export-key [fichier]` l'affiche ou l'écrit
  (lisible par son seul propriétaire) ; elle ne change jamais et ne va jamais dans un dump.
  `restore.sh --key-file <clé> [dump]` la restaure sur un nouveau serveur, puis attend que l'API
  redevienne saine. `backup.sh` et `restore.sh` n'exigent plus de `.env`.
- **`reset-2fa`** : `docker compose run --rm api node dist/cli/reset-2fa.js <email>` (`--client`
  pour un client final) désactive la double authentification d'un compte dont le code ne peut plus
  être vérifié — clé perdue, ou unique administrateur sans son téléphone —, lève son verrouillage et
  l'inscrit au journal d'audit. L'application seule ne le permet pas : désactiver la double
  authentification y exige un code valide.
- **Assistant d'installation : e-mail sortant et encaissement.** Deux étapes, après la création de
  l'administrateur et sous sa session, règlent le module SMTP et une passerelle de paiement choisie
  parmi les modules `payment` installés, avec l'adresse de notification à déclarer chez elle. Les
  deux sont passables. Un e-mail d'essai part vers l'adresse de l'administrateur
  (`POST /settings/email-test`, `settings.write`) avec des délais courts, et la raison d'un échec
  s'affiche telle quelle — sans module SMTP actif, l'essai échoue au lieu de « réussir » en journal.

### Changé

- **MAJEUR : les secrets de l'instance ne vont plus dans `.env`.** Mot de passe Postgres,
  `CREDENTIALS_ENCRYPTION_KEY`, secrets JWT et jeton d'installation sont générés au premier
  démarrage par le service `init-secrets`, dans deux volumes hors de la base (`secrets_db`,
  `secrets_app`) que l'API et le worker chargent par leur entrypoint. Une instance existante n'a
  rien à faire au moment de la mise à jour : au premier démarrage, les valeurs de son `.env`
  initialisent les volumes, qui font foi ensuite — ces lignes peuvent alors quitter le fichier.
  Une installation neuve démarre sans aucun `.env`.
- **MAJEUR : le reverse proxy fourni démarre par défaut.** `COMPOSE_PROFILES=bundled-proxy`
  disparaît ; `OPBS_BUNDLED_PROXY=0` retire Caddy quand nginx, Apache ou Traefik occupent déjà les
  ports 80/443, y compris un Caddy déjà lancé (un profil désactivé le laissait tourner). Une
  instance qui avait vidé `COMPOSE_PROFILES` doit poser `OPBS_BUNDLED_PROXY=0`, sinon Caddy
  réclame ces ports au démarrage.
- **L'API et le worker refusent de démarrer sur un secret absent ou faible** — clé qui ne décode
  pas en 32 octets, secret JWT manquant, de moins de 32 caractères ou commun à deux contextes —
  au lieu d'échouer au premier usage. Un témoin chiffré (`credentials_key_checks`) refuse aussi une
  clé qui n'est pas celle de la base, procédure à l'appui dans le journal ;
  `OPBS_ACCEPT_NEW_CREDENTIALS_KEY=1` accepte consciemment une nouvelle clé. Le worker démarre
  désormais après l'API.
- **`pnpm dev:env`** complète le `.env` de développement (secrets générés, `DATABASE_URL`), et
  `pnpm dev` le lit enfin depuis la racine du dépôt pour l'API et le worker.
- **L'écran Catalogue › Catégories disparaît** : l'arbre de la page Produits le remplace. Aucune
  route d'API ne change.
- Le formulaire de facture manuelle est replié sous la liste ; `/invoices?customer=<id>` le déplie
  avec le client choisi. La console des tickets lit ses compteurs en un appel
  (`GET /tickets/counts`, `support.tickets.read`) au lieu de cinq lectures de `GET /tickets`, qui
  épuisaient le budget de la route (60 requêtes par minute pour toute l'instance) et faisaient
  tomber la page en erreur.
- **Le portail ne peut plus être affiché dans un cadre**, sauf par le panel
  (`Content-Security-Policy: frame-ancestors 'self' <WEB_ADMIN_URL>`). N'importe quel site pouvait
  jusqu'ici l'encadrer (détournement de clic). `WEB_ADMIN_URL` est désormais transmise au service
  `web-portal` par `infra/docker-compose.yml`, avec la même valeur par défaut que pour l'API : aucune
  action requise sur une installation standard.

### Supprimé

- **MAJEUR : `SMTP_*`, `STRIPE_SECRET_KEY` et `STRIPE_WEBHOOK_SECRET` ne sont plus lues.** SMTP et
  Stripe sont des modules réglés au panel depuis la 1.0.0 ; les services qui recopiaient ces
  variables en base au démarrage (`SmtpAdoptionService`, `StripeAdoptionService`) disparaissent
  avec elles. Une instance démarrée au moins une fois en 1.0.0 a déjà sa configuration en base.
  Sinon, la saisir dans Paramètres › Extensions avant la mise à jour : sans elle, les e-mails ne
  sont plus que journalisés et le paiement en ligne s'arrête.

### Corrigé

- **`pnpm check-mirrors` ne regardait plus qu'une partie des fichiers.** Son contrôle
  `LocalizedText` retirait les littéraux de chaîne **avant** les commentaires : un backtick écrit
  dans un commentaire — `` `settings` `` dans une phrase, ce que font tous les en-têtes de ce dépôt
  — entrait dans l'appariement des littéraux gabarits, et l'expression avalait des dizaines de
  lignes de code réel. Le contrôle passait sur un fichier amputé sans jamais le dire, et masquait
  ainsi un accès `.fr` présent depuis plusieurs commits. Remplacé par un balayage caractère par
  caractère, qui sait à chaque position s'il est dans du code, une chaîne ou un commentaire.
- **Les liens visités ne repeignent plus les boutons.** `components.css` posait
  `a, a:visited { color: var(--brand-color-accent) }` : une pseudo-classe pesant autant qu'une
  classe, `a:visited` (0,1,1) l'emportait sur `.nw-pagination__link`, sur `.nw-button--primary` et
  sur les classes de bouton d'un thème. Tout bouton rendu par un `<a>` virait donc à la couleur
  d'accent — mais seulement chez les visiteurs ayant déjà ouvert la page de destination, ce qui
  rendait le défaut invisible sur un profil neuf et introuvable au navigateur, `getComputedStyle`
  mentant sur `:visited` pour la vie privée. La règle ne vise plus que les liens sans classe
  (`a:not([class])`), ce qu'elle avait toujours prétendu faire.
- **Les ressources d'un thème ne restaient plus figées une heure.** `stylesheet.css` et `script.js`
  étaient servis avec `max-age=3600` et aucun validateur : un thème corrigé sur le serveur
  continuait de s'afficher dans son état d'avant, le navigateur ne revalidant pas une seule fois.
  Désormais un `ETag` et une durée courte — le navigateur revalide et reçoit `304` tant que rien
  n'a bougé.
- **Les îlots placés dans l'enveloppe d'un thème sont montés sur les pages d'authentification.**
  `AuthShell` injectait l'en-tête et le pied en HTML brut : le sélecteur de langue et le bouton de
  consentement qu'un thème y plaçait n'étaient jamais montés (emplacement vide, rien en console), et
  le repli du sélecteur s'ajoutait sans condition — donc en double.
- **Le badge « SMTP configuré » de Paramètres › E-mails dit enfin vrai.** Il lisait `SMTP_HOST`,
  que l'envoi ne lit plus : un serveur réglé au panel s'affichait « non configuré ». Il suit
  désormais le module `smtp`.
- **L'assistant d'installation affiche les refus.** L'étape Pays et fiscalité passait à la suite
  même quand l'enregistrement était refusé ; le relais `/api/settings` changeait un refus en 500,
  et celui de la création d'administrateur affichait le corps JSON brut de l'API.

### Sécurité

- **Jeton d'installation.** Le premier visiteur de `/setup` après le démarrage devenait
  administrateur de l'instance, et des requêtes simultanées pouvaient en créer plusieurs. La
  création du premier administrateur exige désormais le jeton d'installation (`SETUP_TOKEN`),
  généré au premier démarrage et affiché dans le journal de l'API tant qu'aucun compte n'existe ;
  il est comparé en temps constant, la création se fait sous un verrou consultatif Postgres, est
  limitée à 5 essais par minute et inscrite au journal d'audit. Le reverse proxy fourni ferme en
  outre la route directe de l'API sur le domaine public.

## [1.0.0] - 2026-09-06

Première version **publiée** : les cinq images sont sur `ghcr.io/friirus/opbs-*` et les fichiers
de déploiement sur `Friirus/opbs-deploy`. Un tag `1.0.0` avait été posé localement le 2026-08-24,
sans jamais être publié ni installé nulle part ; cette entrée le remplace et couvre donc tout ce
qui a été livré depuis, l'historique détaillé antérieur restant dans les commits.

Les deux mentions **MAJEUR** ci-dessous décrivent le comportement de cette version, pas une
migration : personne n'exploitait la version précédente. À partir d'ici, la règle annoncée en tête
de fichier s'applique pleinement — toute mise à jour exigeant une action de l'hébergeur est
signalée comme telle.

### Ajouté

- **Canal de distribution sans accès au dépôt source.** Images versionnées publiées sur
  `ghcr.io/friirus/opbs-*` à chaque tag `vX.Y.Z`, et dépôt miroir public sans historique
  (`Friirus/opbs-deploy`) portant `docker-compose.images.yml`, le `Caddyfile`, les scripts de
  sauvegarde/restauration, le `.env.example` et ce changelog. Un hébergeur tiers déploie et met à
  jour une instance sans jamais avoir accès au code source du produit.
- **Le reverse proxy fourni est devenu facultatif.** Le service Caddy vit dans un profil Compose
  (`COMPOSE_PROFILES=bundled-proxy`, posé dans `.env.example`, donc actif par défaut). Un hébergeur
  qui a déjà nginx, Apache ou Traefik sur ce serveur vide la variable : Caddy ne démarre plus et
  laisse les ports 80/443, les quatre applications restant jointes sur `127.0.0.1:3001-3004`.
  Exemple de vhost nginx et points de vigilance (`X-Forwarded-For`, `DOMAIN` toujours requis) dans
  la section « Reverse proxy » du guide de déploiement. Sur une instance déjà démarrée avec Caddy,
  la bascule demande un `--profile bundled-proxy down` explicite : Compose ignore les conteneurs
  d'un profil désactivé au lieu de les arrêter, `down` compris — sans cette étape, l'ancien proxy
  garde les ports.
- `OPBS_PROJECT` et `OPBS_COMPOSE_FILE` dans `backup.sh`/`restore.sh`, pour sauvegarder ou
  restaurer une seconde pile (instance de test, essai de restauration) sans modifier les scripts.
  Valeurs par défaut inchangées : le projet `opbs` et le fichier compose voisin du script.
- **Dix passerelles de paiement livrées avec le produit**, contre trois auparavant (Stripe, PayPal,
  virement). S'y ajoutent Mollie (les cinq capacités, dont le prélèvement hors session), Coinbase
  Commerce, Razorpay, Mercado Pago, dLocal Go, PayU Europe et Midtrans — Europe, Inde, Amérique
  latine, Afrique, Asie du Sud-Est et cryptomonnaies. Chacune n'expose que ce qu'elle sait
  réellement faire : le panel ne montre pas un bouton « Rembourser » à une passerelle qui n'a pas
  d'API de remboursement.
- **Un thème peut rhabiller les 8 pages de la vitrine**, contre 3 auparavant (accueil, catalogue,
  politique de confidentialité). S'y ajoutent le panier, les noms de domaine, la base de
  connaissances (liste et article) et les CGV. Un thème qui ne fournit pas le gabarit d'une page
  retombe sur l'écran d'origine, page par page : appliquer un thème incomplet ne rend jamais
  l'instance inutilisable.
- **Îlots de thème.** Un gabarit place un marqueur (`data-island="order-button"`) et le noyau y
  monte le vrai composant — bouton de commande, panier, recherche de domaine, sélecteur de langue.
  Le thème décide de la structure et de la position, jamais du comportement : le tunnel d'achat
  reste du code de l'application, et un thème ne peut pas fabriquer un formulaire
  d'authentification.
- **JavaScript de thème.** Un thème peut livrer un fichier `.js` (`theme.script` dans son
  `extension.json`), servi par une route dédiée et chargé sur toutes les pages du portail. Réservé
  aux thèmes déposés sur le serveur : aucun réglage de marque saisi dans le panel ne peut injecter
  de script.
- `pnpm check-extension` refuse un gabarit de thème qui oublie un îlot obligatoire de sa page, ou
  qui en nomme un qui n'existe pas. Sans ce contrôle, un catalogue sans bouton de commande
  s'affiche parfaitement et ne vend rien.
- **Pages créées par l'hébergeur.** Le back-office peut publier ses propres pages de contenu
  (modèle `Page`, blocs structurés), thémables via la vue générique `content-page`.
- **42 pages sur 42 du portail sont désormais thémables** : les 25 vues de l'espace client
  (tableau de bord, services, factures, tickets, domaines, compte…) et les 8 pages
  d'authentification (connexion, inscription, mot de passe, SSO…) entrent au registre de vues. Les
  vues d'authentification ne reçoivent jamais de jeton, de ticket ni de code — seulement un
  booléen (`hasToken`, `hasTicket`…) ; le secret va directement de la page à l'îlot, jamais par la
  route de rendu.
- **Un thème peut apporter ses propres pages**, à des URL que le noyau ne connaissait pas jusqu'ici
  (`ThemeDefinition.pages`, gabarit libre, aucun îlot obligatoire). Une page créée au panel au même
  slug l'emporte toujours sur celle du thème.
- **Un module peut ajouter des pages au portail client**, en plus d'un écran d'administration :
  `/m/<moduleId>/<pageId>` côté client, `/x/<moduleId>/<pageId>` côté public. L'identité du client
  vient du jeton de session vérifié, jamais de l'URL.
- **Un écran de panel peut être rendu par le code du module** (`ContributedScreen.bundle`), et non
  plus seulement par le moteur déclaratif de sections — un fichier ESM déjà construit par l'auteur,
  importé par le panel à l'exécution. Un bundle refusé n'éteint pas le module : l'écran retombe sur
  ses sections avec un bandeau qui nomme la raison.
- **Un revendeur peut appliquer sa propre marque** aux clients qu'il gère : nom, logo, couleurs, et
  un domaine dédié (émission de certificat TLS à la demande, vérification de propriété par
  enregistrement TXT). Le `From:` des e-mails reste celui de l'hébergeur, seul aligné SPF/DKIM ;
  seuls le nom affiché et le `Reply-To` changent.
- **Un module tiers de provisioning est vendable de bout en bout.** `driverId` est désormais validé
  aussi contre le registre des extensions, pas seulement contre les drivers embarqués — le verrou
  touchait quatre points (validation d'entrée, déclenchement à l'activation, panel, catalogue), pas
  un seul. Avant ce correctif, un produit tiers pouvait être encaissé puis jamais livré, avec pour
  seule trace un `logger.warn`.
- **Une troisième langue, l'allemand**, preuve que `SUPPORTED_LOCALES` est réellement extensible :
  catalogues des deux fronts, `LOCALE_TAGS`, sélecteurs de langue.
- Le worker journalise en structuré (pino, JSON par ligne) au lieu de `console.*` — 61 appels
  dispersés remplacés, niveau réglable par `LOG_LEVEL` (nouvelle variable, défaut `info`).
- **La navigation de l'enveloppe thémée suit la locale du visiteur**, comme les layouts React
  qu'elle remplace — jusqu'ici figée en français (`NAV_BY_AREA`) quelle que soit la langue du
  client. `getThemeShell()` (portail) transmet la locale déjà résolue par next-intl ;
  `RenderShellQueryDto.locale` la reçoit, avec la locale d'instance en repli pour les rares
  appelants qui ne l'envoient pas encore. Les liens de pages d'hébergeur, de module et de thème
  ajoutés à cette même nav suivent désormais la même locale plutôt que celle de l'instance.
- **L'API journalise en structuré (`nestjs-pino`), comme le worker.** Les 18 fichiers à
  `new Logger(ClassName.name)` (`@nestjs/common`) passent par pino sans réécriture —
  `app.useLogger()` réoriente aussi les instances non injectées. `LOG_LEVEL` (déjà partagée avec le
  worker) pilote le niveau ; l'en-tête `Authorization` et les cookies sont retirés des lignes de
  requête HTTP journalisées, et `GET /api/v1/health` (appelé toutes les 10 s par le healthcheck
  compose) est tu plutôt que noyé dans le bruit.
- **Heartbeat et healthcheck du worker.** Le worker écrit un horodatage dans Redis toutes les 30 s ;
  le conteneur compose expose désormais un healthcheck (auto-vérification de fraîcheur, aucun
  `redis-cli` requis) ; `GET /health` gagne `checks.worker`, informatif — un worker mort ne rend
  jamais le conteneur *api* unhealthy — et le tableau de bord admin affiche un bandeau quand le
  battement dépasse 2 minutes sans écriture.
- **La page de statut publique suit la locale de l'instance**, jusqu'ici figée en français
  (`toLocaleString("fr-FR")` en dur). Le worker embarque `locale` dans l'instantané qu'il écrit ;
  la page reste sans infrastructure i18n (`output: "export"`) — un petit dictionnaire choisi par
  `snapshot.locale`, `<html lang>` mis à jour côté client au premier instantané.
- **Bannière cookies : bouton « Refuser »**, aussi visible que « J'ai compris » (exigence CNIL).
  Le stockage local distingue désormais un refus d'une acceptation
  (`cookie-consent-dismissed` vaut `"accepted"` ou `"refused"`, plus `"1"`) — rien ne le lit
  encore, la valeur est prête pour le jour où un script devra la consulter. `EXTENSIONS.md` § Le
  CSS et le JS avertit qu'un `theme.script` posant un traceur reste sous la responsabilité de
  l'hébergeur : la bannière ne couvre que les cookies du noyau.
- **Une option de module s'achète désormais en plusieurs exemplaires.** `quantity` existait dans le
  contrat (`AddonSubscriptionContext`) mais le noyau ne l'envoyait jamais qu'à `1` : un client qui
  voulait deux ports supplémentaires n'avait aucun chemin. Le sélecteur apparaît à l'ajout (portail
  client) ; prorata, ligne de facture et remboursement au retrait suivent la quantité choisie ;
  `onAttach`/`onDetach`/le rejeu reçoivent la quantité réelle plutôt qu'une valeur fixe. Changer la
  quantité d'une option déjà active reste à faire en la retirant puis en la rattachant — l'ajout
  incrémental n'est pas couvert par ce lot.
- **Bouton « Relancer » sur une option de module en échec.** `SubscriptionAddonsService.retryEffect`
  existait déjà côté API mais n'était appelable que par une requête manuelle ; la fiche client du
  panel affiche maintenant la note d'échec et un bouton qui rejoue `onAttach`, réservé au staff
  ayant `billing.subscription_addons.write`.
- **Module d'exemple `pterodactyl-ports` : retrait de l'offre quand la plage de ports est
  pleine.** Utilise `ctx.storage.keys(prefix)` (SDK 0.29.0) pour compter les ports déjà tenus dans
  `offeringsFor` et refuser de vendre l'option plutôt que de la laisser échouer, facturée, à
  `onAttach`.

- **Trois documents légaux publiables** : mentions légales, politique de remboursement et politique
  de cookies (Paramètres › Légal), à côté des CGV et de la politique de confidentialité qui
  existaient déjà. Servis sur `/legal/notice`, `/legal/refund` et `/legal/cookies`, thémables comme
  les autres pages. Les mentions légales et la politique de cookies sont proposées pré-remplies —
  les premières depuis la fiche société déjà saisie, la seconde depuis les traceurs que le produit
  dépose réellement. La politique de remboursement ne l'est pas : c'est un engagement commercial,
  et le produit ne promet rien au nom de l'hébergeur.
- **Pied de page légal.** La vitrine et l'espace client n'en avaient aucun : les documents publiés
  n'étaient atteignables qu'en tapant leur URL. Ne montre que les documents réellement rédigés, et
  l'onglet Légal signale à l'hébergeur ceux qui manquent.
- **Engagements de service** (Paramètres › Légal) : disponibilité, rétention des sauvegardes et
  délai de réponse du support, affichés par un thème qui les reprend. Laissés vides, ils ne sont
  pas publiés.
- **Lien d'évitement** au clavier sur les deux applications, et styles de focus dans le design
  system partagé — le panel en avait, la vitrine et l'espace client n'en avaient aucun.

### Modifié

- **MAJEUR — Fournisseurs de provisioning réunis sous « Infrastructure › Fournisseurs »**
  (`/providers`), qui remplace les entrées de sidebar « Hyperviseurs » et « Serveurs cPanel ».
  cPanel bascule intégralement sur le formulaire générique (`providerConfigFields`) : son écran
  dédié (`/cpanel-servers`) et son API (`CpanelServersController`/`Service`, DTOs) sont retirés —
  un hébergeur qui scriptait `POST /api/v1/cpanel-servers` doit migrer vers
  `POST /api/v1/provisioning-modules/cpanel/providers` (mêmes champs). Proxmox garde son écran
  dédié (`/proxmox-clusters`, table `ProxmoxCluster` non touchée) mais son formulaire de connexion
  se rend désormais depuis `providerConfigFields` ; au passage, `tlsFingerprintSha256` devient
  `tlsFingerprint` dans `POST/PATCH /proxmox-clusters` (nom aligné sur le contrat déclaratif et sur
  la colonne). L'assistant `/setup` propose désormais tout module `provisioning` installé au lieu
  de coder Proxmox en dur.
- Le thème livré **Encre** fournit désormais un gabarit pour les 8 pages de la vitrine, et le thème
  d'exemple **Kiosque** (`examples/extensions/`) pour l'accueil et le catalogue, avec son script.
- **Le français n'est plus une langue obligatoire.** `LocalizedText` devient
  `Partial<Record<SupportedLocale, string>>` ; seule l'exigence « au moins une langue renseignée »
  demeure, portée par validation. La résolution cascade : locale demandée → défaut de l'instance →
  première variante non vide → chaîne vide.
- **MAJEUR — Recouvrement : les délais migrent entièrement vers le panel.**
  `DUNNING_REMINDER_INTERVAL_DAYS` et `DUNNING_PENDING_PAYMENT_TIMEOUT_DAYS` (jusqu'ici lues
  uniquement depuis l'environnement par le worker) rejoignent `dunningSuspendAfterDays` dans
  l'onglet Paramètres › Recouvrement. `DUNNING_SUSPEND_AFTER_DAYS` — documentée et câblée dans le
  compose, mais qui n'a jamais été lue par aucun code, la vraie valeur venant déjà du panel — est
  supprimée avec les deux autres. Un hébergeur qui réglait ces variables doit reporter ses valeurs
  dans le panel après mise à jour ; les valeurs par défaut (3 jours / 10 jours) sont inchangées.
- Le contrat de la file de provisioning (`PROVISIONING_QUEUE`, `ProvisioningJobName`,
  `ProvisioningJobData`) vit désormais dans `@opbs/drivers`, plus dans `@opbs/proxmox` : il
  transporte les actions de tous les modules de provisioning, pas d'un seul hyperviseur. Le
  ré-export de compatibilité du chiffrement depuis `@opbs/proxmox` est retiré ; les appelants
  importent `@opbs/crypto` directement. Aucun effet pour un hébergeur — interne au monorepo.

- **Les modules d'options sont désormais interrogés dans la langue du client**, et non dans celle
  d'exploitation de l'instance. Le libellé qu'un module rend est figé sur la ligne d'option à
  l'ajout puis réapparaît sur la facture : un client anglophone se voyait vendre un intitulé
  français. Un hébergeur n'a rien à faire ; un module qui ne traduit pas ses libellés se comporte
  comme avant.

### Corrigé

- **Les scripts de sauvegarde et de restauration fonctionnent depuis le dépôt de déploiement.**
  Ils désignaient `infra/docker-compose.yml`, un chemin qui n'existe que dans le dépôt source :
  `backup.sh` aurait échoué chez tout hébergeur déployé par images, dès la première exécution, et
  en silence dans un cron. Le fichier compose est désormais résolu depuis l'emplacement du script
  (`OPBS_COMPOSE_FILE` pour forcer un autre chemin), et `pnpm check-mirrors` refuse tout chemin du
  monorepo dans un fichier destiné à être publié.
- **Le guide de déploiement annonçait deux enregistrements DNS au lieu de trois.**
  `status.<domaine>` manquait, alors que le reverse proxy fourni en demande le certificat : avec un
  `TLS_MODE` réglé sur une adresse e-mail, l'émission échouait en boucle jusqu'aux limites de taux
  de Let's Encrypt.
- **Un rejeu de notification de paiement rattrape un provisioning perdu.** Le provisioning, l'e-mail
  de confirmation et les événements s'exécutent après le commit du règlement ; un arrêt du process
  dans cette fenêtre laissait un abonnement payé, actif, jamais livré — et la garde d'idempotence
  faisait du rejeu de la passerelle un simple retour. Le rejeu relance désormais l'activation des
  abonnements de ce règlement restés sans service ni demande d'approbation (panier, offre groupée),
  et la reprise d'un service suspendu pour une facture réglée depuis moins de 72 h (renouvellement).
  Il ne renvoie ni e-mail ni événement, faute de savoir s'ils sont partis.

- **Les options fournies par un module sont libérées à la résiliation de l'abonnement.**
  `onDetach` n'était appelé que lorsqu'un client ou le staff retirait explicitement une option :
  un abonnement résilié emportait les siennes sans que le module en soit averti, et la ressource
  qu'il avait allouée (port réseau, règle de pare-feu, licence chez un tiers) restait réservée pour
  un service qui n'existe plus. Les deux chemins de résiliation sont couverts — immédiate côté
  panel, et à l'échéance pour une résiliation programmée par le client.

### Sécurité

- **Les cinq images tournent en utilisateur non privilégié.** Un défaut applicatif exploité ne
  donne plus `root` dans le conteneur. Conséquence pour l'hébergeur : le dossier des modules
  (`EXTENSIONS_DIR`) doit rester lisible par cet utilisateur — il est monté en lecture seule, rien
  n'a besoin d'y écrire.

### Pour les auteurs de modules

- **SDK 0.28.0 : `ExtensionStorage.setIfAbsent` et `AddonSubscriptionContext.remoteId`.** La
  première est la seule écriture atomique du magasin, celle qui permet de réserver une ressource
  rare sans que deux rattachements simultanés se l'attribuent ; la seconde dit à un module
  d'options sur quel serveur agir chez le prestataire. Voir `packages/extension-sdk/CHANGELOG.md`.
- **`pterodactyl-ports` 1.1.0 parle réellement à un panel Pterodactyl** (allocation créée sur le
  nœud, rattachée au serveur par `PATCH …/build`), réserve ses ports par `setIfAbsent`, se
  réconcilie avec le panel avant d'allouer, saute un port pris hors du module, et rend l'allocation
  au nœud même si le serveur n'existe plus. Le module est le consommateur de référence du genre
  `addon` : ce qu'il fait est ce qu'un module réel doit faire.

- **Rupture du contrat d'extension** (`HOST_CONTRACT_VERSION` 0.15.0 → 0.16.0) : `ThemePageContext`
  et ses trois variantes disparaissent au profit d'un registre de vues. Un module déclarant
  `"engines": { "host": "^0.15.0" }` cesse d'être chargé — c'est l'effet recherché en 0.x. Voir
  `packages/extension-sdk/CHANGELOG.md` pour le détail et la marche à suivre.
- **Contrat étendu de façon additive, 0.16.0 → 0.23.0** : pages créées par l'hébergeur (0.17),
  espace client (0.18) et authentification (0.19) thémables, pages propres à un thème (0.20), pages
  de module (0.21), écran de panel à bundle (0.22), marque revendeur (0.23). Aucune suppression ni
  renommage sur ce trajet — un module écrit contre `0.16.0` reste chargé, il n'exploite simplement
  pas les nouvelles vues. Détail version par version : `packages/extension-sdk/CHANGELOG.md`.
- `LocalizedTextDto` accepte désormais `de` — un module qui construit ses propres textes localisés
  doit vérifier qu'il ne code plus en dur une liste `["fr", "en"]`.
- **`HostContext.locale` pour un module `addon`** : c'est maintenant la langue du **client**, quand
  l'appelant la connaît, et non celle de l'instance — même règle que pour un module `payment`. Le
  critère n'est pas le genre du module mais qui lit le texte qu'il produit : le `name` d'une
  `AddonOffering` est figé sur la ligne d'option puis sur la facture du client. `provisioning` et
  `theme` gardent la langue de l'hébergeur. Contrat inchangé (aucune signature ne bouge) ; un
  module qui ignorait `ctx.locale` continue de fonctionner. `EXTENSIONS.md` § `HostContext` a été
  révisé, il décrivait le comportement précédent comme voulu.
- **`onDetach` est appelé à la résiliation de l'abonnement**, plus seulement au retrait d'une
  option. Un module qui allouait une ressource doit donc s'attendre à être appelé sur un abonnement
  qui n'existera bientôt plus, et rester idempotent comme le contrat l'exige déjà. Il est appelé
  même s'il a été désactivé entre-temps : l'éteindre ne doit pas lui faire perdre sa ressource.
- **`createTestHost()` dans le SDK** (0.23.0 → 0.24.0, additif) : un `HostContext` de test prêt à
  l'emploi, sans Prisma ni réseau — `storage` en `Map` mémoire, `logger`/`emit` capturés dans des
  tableaux consultables, `http` substituable (rejette par défaut avec un message clair). Voir
  `EXTENSIONS.md` § « Écrire, vérifier, déposer » et `packages/extension-sdk/CHANGELOG.md`.
