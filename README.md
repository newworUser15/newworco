# NEWWOR Consulting

Site vitrine et portail client de NEWWOR Consulting, installable comme une PWA (Progressive Web App), optimise pour mobile, avec un vrai backend (authentification + donnees persistantes) via Supabase.

## Contenu
- `index.html` — le site complet (pages publiques, authentification, tableau de bord client)
- `support.js` — runtime necessaire au rendu (framework maison + chargement de React/Babel)
- `assets/` — logo NEWWOR, icones de l'application (`assets/icons/`) et bibliotheques vendorisees (`assets/vendor/`)
- `manifest.json` — metadonnees PWA (nom, icones, couleurs, mode d'affichage)
- `sw.js` — service worker : met en cache la coquille de l'application (HTML/JS/icones/vendor) pour un chargement hors-ligne ; ne met jamais en cache l'authentification ni les donnees dynamiques (Supabase)
- `supabase_schema.sql` — schema de base a executer une seule fois dans le SQL Editor du projet Supabase (tables, securite RLS, trigger de creation de profil)
- `supabase_schema_v2.sql` — a executer une seule fois APRES le script ci-dessus : bucket de stockage prive pour les pieces jointes des tickets, table `milestones` (suivi de projet)
- `supabase_schema_v3.sql` — a executer une seule fois APRES les deux scripts ci-dessus : type de client (`direct` / `service`), table `staff` (equipe NEWWOR) et acces complet de l'equipe a toutes les donnees clients
- `supabase_schema_v4.sql` — a executer une seule fois APRES les trois scripts ci-dessus : expose l'email du client (`clients.email`) pour l'espace equipe (bouton "Envoyer le rapport par email")
- `supabase_schema_v5.sql` — a executer une seule fois APRES les quatre scripts ci-dessus : chat en direct (bulle flottante cote visiteur, gestion des conversations cote espace equipe)
- `supabase_schema_v6.sql` — a executer une seule fois APRES les cinq scripts ci-dessus : validation manuelle des inscriptions (`clients.status`)
- `supabase_schema_v7.sql` — a executer APRES les six scripts ci-dessus : correction de securite (regles d'ecriture des clients) et creation des devis / factures

## Backend (Supabase)
Le portail client (devis, factures, tickets, authentification) est branche sur un projet
Supabase (Postgres + Auth), configure dans `index.html` juste apres le chargement de
`assets/vendor/supabase.min.js` :
```
window.__sb = window.supabase.createClient("https://<projet>.supabase.co", "<cle anon>");
```
La cle utilisee est la cle publique **anon** : elle est concue pour etre visible cote
navigateur. La securite des donnees ne repose pas sur son secret, mais sur les **policies RLS**
definies dans `supabase_schema.sql` : chaque client authentifie ne peut lire/ecrire que ses
propres devis, factures et tickets (`auth.uid() = client_id`). Ne jamais utiliser la cle
**service_role** du projet dans ce fichier — elle contourne toutes les regles de securite et
doit rester strictement cote serveur.

Mise en route (une seule fois) :
1. Ouvrir le projet Supabase → SQL Editor → coller le contenu de `supabase_schema.sql` → Run.
2. Coller et executer `supabase_schema_v2.sql`, puis `supabase_schema_v3.sql`, puis
   `supabase_schema_v4.sql`, puis `supabase_schema_v5.sql`, puis `supabase_schema_v6.sql`,
   puis `supabase_schema_v7.sql`
   (dans cet ordre — les scripts sont rejouables sans erreur si l'un d'eux a deja ete execute
   en partie).
3. Verifier dans Authentication → Providers que "Email" est active (active par defaut) et
   activer "Anonymous Sign-Ins" (requis pour le chat en direct — voir plus bas).
4. Le site est pret : "Créer un compte" cree un utilisateur Supabase Auth + une ligne
   `clients` automatiquement (trigger `on_auth_user_created`). N'importe quelle adresse email
   (personnelle ou professionnelle) fonctionne pour se connecter — Supabase Auth ne restreint
   aucun domaine ni fournisseur.

Si le projet Supabase exige la confirmation par email (reglage par defaut), un nouveau compte
doit cliquer le lien recu par email avant de pouvoir se connecter — le site l'indique a l'ecran.

## Tickets : categorie, priorite, pieces jointes, satisfaction
- A la creation d'un ticket, le client choisit une categorie (bug / facturation / fonctionnalite /
  autre) et une priorite (basse / normale / haute) — un delai de reponse indicatif s'affiche
  ensuite dans le detail du ticket selon la priorite choisie.
- Recherche et filtre par statut sur la liste des tickets (cote client uniquement, aucune requete
  reseau supplementaire).
- Pieces jointes (5 Mo max) : upload vers le bucket Supabase Storage prive `ticket-attachments`
  (cree par `supabase_schema_v2.sql`), un fichier par message, stocke sous
  `<id utilisateur>/<id ticket>/<horodatage>_<nom fichier>`. Le bucket etant prive, le site
  genere un lien signe temporaire (1h) a chaque affichage plutot que de stocker une URL publique.
- Une fois un ticket resolu ou ferme, le client peut le noter de 1 a 5 (colonne
  `tickets.satisfaction`) ; la zone de reponse disparait alors (ticket clos).
- Changer le statut d'un ticket (ouvert → en cours → en attente client → resolu → ferme) et
  repondre "en tant qu'equipe" se fait desormais directement dans l'espace equipe du site (voir
  section suivante) — il n'est plus necessaire de passer par le Table Editor Supabase.

## Suivi de projet
Onglet "Suivi de projet" dans l'espace client — l'affichage depend du **type du client**
(`clients.client_type`, voir section suivante) :
- **Client direct** : liste complete des jalons du projet (titre, description, statut,
  echeance), avec filtre par statut, comme avant.
- **Client prestataire (`service`)** : vue resumee uniquement — compteurs par statut
  (a faire / en cours / en validation / livre) et prochaine echeance, sans le detail
  (titre/description) de chaque jalon. Pense pour les clients pour lesquels NEWWOR agit comme
  prestataire aupres d'un tiers (ex. fournisseur ayant besoin d'une installation) : ce resume
  est la base d'un futur rapport envoye automatiquement par email (non encore branche — voir
  "Prochaines etapes possibles" ci-dessous).
- Les jalons sont ajoutes, modifies et supprimes par l'equipe NEWWOR via l'espace equipe du
  site (voir section suivante). Statuts possibles : `a_faire`, `en_cours`, `en_validation`,
  `livre`.

## Type de client & espace équipe
- **Type de client** (`clients.client_type`, ajoute par `supabase_schema_v3.sql`) : `direct`
  (par defaut) ou `service` (prestataire — voir ci-dessus). Modifiable uniquement par l'equipe,
  depuis l'espace equipe.
- **Espace équipe** : un utilisateur Supabase Auth ajoute a la table `staff` (Table Editor →
  `staff` → Insert row, avec le meme `id` que son compte Auth — copier l'UUID depuis
  Authentication → Users) voit, apres connexion, un espace different de celui des clients :
  une liste de tous les clients, et pour chaque client selectionne — ses tickets (recherche,
  filtre, changement de statut, reponse en tant qu'equipe avec piece jointe), son suivi de
  projet (ajout/modification/suppression de jalons) et son type de client (direct/prestataire).
  L'acces complet de l'equipe a toutes les donnees clients est defini par les policies RLS
  `staff_full_access_*` de `supabase_schema_v3.sql` (fonction `public.is_staff()`), en plus des
  policies existantes qui limitent chaque client a ses propres donnees — les deux coexistent
  sans se remplacer.
- **Email du client** (`clients.email`, ajoute par `supabase_schema_v4.sql`) : duplique depuis
  `auth.users.email` a l'inscription (n'importe quelle adresse, personnelle ou professionnelle,
  fonctionne — voir "Mise en route" ci-dessus). Visible par l'equipe dans la liste des clients
  et sur la fiche client.
- **Envoi du rapport par email** : bouton "Envoyer le rapport par email" sur la fiche client
  (espace equipe). Declenchement manuel — ouvre le client de messagerie par defaut de la
  personne de l'equipe (lien `mailto:`) avec le destinataire, l'objet et le corps deja remplis :
  le resume par statuts + prochaine echeance pour un client "prestataire" (`service`), la liste
  complete des jalons pour un client "direct". Aucun service tiers requis pour cette premiere
  version. Si le client n'a pas encore d'email enregistre (compte cree avant `supabase_schema_v4.sql`
  et jamais reconnecte depuis), un message l'indique a la place du bouton.
- **Prochaine etape possible** : passer d'un envoi manuel (bouton, ci-dessus) a un envoi
  automatique et recurrent (ex. chaque semaine) sans intervention de l'equipe — necessite de
  choisir/creer un compte aupres d'un service d'envoi d'emails tiers (Resend, SendGrid,
  Postmark...) et une tache planifiee cote serveur (Supabase Edge Function + cron), non encore
  fait.

## Chat en direct
Bulle flottante en bas a droite, visible sur les pages publiques et l'espace client (pas dans
l'espace equipe, qui a sa propre vue de gestion — voir plus bas). **Aucun service tiers** (pas de
Crisp, Tawk.to, Intercom...) : le chat repose entierement sur Supabase, exactement comme le reste
du site (tables `chat_sessions` / `chat_messages`, ajoutees par `supabase_schema_v5.sql`).
- **Cote visiteur** : un internaute sans compte peut ecrire directement depuis le site public —
  un prenom optionnel lui est demande, puis son premier message demarre la conversation. Techniquement,
  cela cree une **connexion anonyme Supabase** (`auth.signInAnonymously()`) : le visiteur obtient un
  vrai `auth.uid()` sans jamais creer de compte email/mot de passe, ce qui permet d'appliquer les
  memes policies RLS que pour un client connecte (chacun ne voit que sa propre conversation). Un
  client deja connecte qui ouvre la bulle garde son propre compte. La conversation persiste (via
  `localStorage`) si le visiteur recharge la page ou revient plus tard sur le meme appareil.
- **Cote equipe** : nouvelle entree "Chat en direct" dans le menu de l'espace equipe (avec un badge
  indiquant le nombre de conversations en attente d'une reponse), listant toutes les conversations,
  triees par derniere activite. Cliquer une conversation affiche l'historique et permet de repondre,
  ou de la marquer comme fermee/reouverte.
- **Mise a jour des messages** : par un polling REST simple toutes les 4 secondes (cote visiteur et
  cote equipe) tant que la bulle ou l'ecran "Chat en direct" est ouvert — pas de WebSocket/Realtime a
  activer separement dans Supabase, ce qui garde le fonctionnement simple et fiable.
- **Reglage manuel requis (une seule fois)** : dans le dashboard Supabase → Authentication →
  Providers → activer **"Anonymous Sign-Ins"**. Sans ce reglage, un visiteur sans compte ne peut pas
  demarrer de discussion (l'espace client/equipe, deja connecte, n'est pas concerne).
- **Limite connue (v1)** : si un visiteur discute anonymement puis cree un compte ou se connecte
  pendant la meme visite, la conversation en cours n'est pas automatiquement rattachee a son nouveau
  compte (elle reste associee a l'identifiant anonyme). Un rattachement automatique pourra etre
  ajoute plus tard si besoin.

## Validation manuelle des inscriptions
Par defaut, n'importe qui peut cliquer "Créer un compte" sur le site — mais depuis
`supabase_schema_v6.sql`, un nouveau compte n'a **aucun acces a l'espace client** tant que
l'equipe ne l'a pas valide manuellement.
- A l'inscription, `clients.status` vaut `pending` (par defaut). Le client voit, apres connexion,
  un ecran "Inscription en attente de validation" — aucune donnee (devis, factures, tickets,
  suivi de projet) n'est chargee ni accessible tant que ce statut n'est pas change.
- Cote espace equipe : l'onglet "Clients" affiche desormais un badge avec le nombre
  d'inscriptions en attente, une colonne "Statut" dans la liste, et sur la fiche de chaque
  client, trois boutons "En attente / Approuvé / Refusé" pour decider.
- **Approuvé** : le client retrouve l'acces complet a son espace des sa prochaine connexion
  (ou immediatement s'il est deja connecte et recharge la page).
- **Refusé** : le client voit un ecran "Inscription non validée" a la place de son espace.
- La restriction n'est pas que visuelle : la policy RLS `tickets_insert_own` empeche aussi,
  cote base de donnees, un compte non approuve de creer un ticket meme en contournant
  l'interface du site.
- **Comptes deja existants au moment d'executer `supabase_schema_v6.sql`** : ils sont approuves
  automatiquement une seule fois (pas de blocage retroactif) — seuls les comptes crees apres
  ce script demarrent en attente de validation.

## Mot de passe oublié
Depuis l'ecran de connexion ("Espace client"), le lien "Mot de passe oublié ?" ouvre un petit
formulaire : la personne saisit son email, Supabase lui envoie un lien de reinitialisation
(`window.__sb.auth.resetPasswordForEmail`). En cliquant sur ce lien, elle revient sur le site
qui detecte automatiquement l'evenement `PASSWORD_RECOVERY` et affiche un formulaire "Choisir
un nouveau mot de passe" (`window.__sb.auth.updateUser`). Une fois valide, elle est deconnectee
de la session temporaire ouverte par le lien et invitee a se reconnecter normalement.
- Le message de confirmation d'envoi est toujours le meme, que l'email existe ou non dans la
  base (anti-enumeration : on ne revele jamais si une adresse est inscrite).
- Si le lien recu par email a expire ou a deja ete utilise (Supabase renvoie alors
  `#error=access_denied&error_code=otp_expired...` dans l'URL), le site l'intercepte et affiche
  directement le formulaire "Mot de passe oublié" avec un message clair, au lieu de laisser
  apparaitre une erreur illisible dans la barre d'adresse.
- **Site URL / Redirect URLs** : dans Supabase → Authentication → URL Configuration, le "Site
  URL" et au moins une "Redirect URL" doivent pointer vers le vrai domaine du site (ici
  `https://newwor.elm-saas.org`), sinon les liens de reinitialisation renvoient par defaut vers
  `http://localhost:3000`.
- **Important pour un usage reel** : Supabase envoie ces emails depuis son service integre, qui
  a une limite de volume tres basse (quelques emails par heure) et un expediteur non personnalise.
  Pour un vrai volume d'utilisateurs, prevoir de configurer un fournisseur SMTP personnalise dans
  Supabase → Authentication → Emails → SMTP Settings.
- Pour un compte equipe (staff) que vous gerez vous-meme, inutile de passer par cet email : vous
  pouvez definir le mot de passe directement dans Supabase → Authentication → Users → fiche du
  compte → "Reset password" (saisie directe, sans lien).

## Ce qu'un client peut ecrire (`supabase_schema_v7.sql`)
- **Fiche client** : aucune modification. Statut et type sont reserves a l'equipe.
- **Devis** : demande d'un devis non chiffre (compte approuve). Accepter / refuser un devis `pending`
  passe par les fonctions `accept_quote` / `refuse_quote` ; l'acceptation cree la facture.
- **Factures** : lecture seule. Le paiement en ligne n'existe pas encore ; l'equipe marque une
  facture comme payee dans Supabase (Table Editor → `invoices` → `status` = `paid`).
- **Tickets** : creation, messages signes `client`, note de satisfaction.
- **Chiffrer un devis** (en attendant un ecran equipe) : Table Editor → `quotes` → renseigner
  `amount` et passer `status` a `pending`.

## Bibliotheques vendorisees (`assets/vendor/`)
Le site utilise React, ReactDOM et Babel Standalone (pour transformer le JSX directement dans le
navigateur). Ces 3 fichiers etaient a l'origine charges depuis `unpkg.com` a chaque demarrage —
ca cassait le site si unpkg etait lent, bloque (reseaux d'entreprise, filtres DNS) ou injoignable,
et empechait tout fonctionnement hors-ligne fiable malgre le service worker.

Ils sont maintenant servis localement depuis `assets/vendor/` :
- `react.production.min.js` (React 18.3.1)
- `react-dom.production.min.js` (ReactDOM 18.3.1)
- `babel.min.js` (@babel/standalone 7.29.0)

Ce sont des copies **strictement identiques** aux versions CDN (hash SHA-384 verifie contre les
`integrity` attendus par `support.js`) — aucun comportement ne change, seule la source du
chargement change. Le redirection se fait via `window.__resources` (defini dans `index.html`
juste avant `<script src="./support.js">`), un mecanisme prevu nativement par le framework pour
ce cas d'usage. Pour mettre a jour ces versions plus tard, regenerer les 3 fichiers et mettre a
jour a la fois `window.__resources` et `sw.js` (`APP_SHELL`).

## Mise en page mobile
Le site n'avait a l'origine aucune regle `@media` : menu lateral et grilles a largeur fixe
debordaient sur petit ecran. Ajouts dans le `<style>` de `index.html` (sous 768px de large) :
- le menu lateral de l'espace client devient une barre horizontale collante en haut ;
- les grilles a 2-3 colonnes (accueil, tableau de bord) s'empilent en 1 colonne ;
- les listes (devis/factures/tickets) s'affichent en cartes empilees (reference + statut,
  objet, montant) plutot qu'en tableau ecrase ou en defilement horizontal ;
- les fenetres modales et la carte de connexion ont une largeur maximale qui s'adapte a l'ecran ;
- un correctif neutralise une regle du framework (`html,body{height:100%}`, injectee par
  `support.js` sur toute page hors editeur) qui empechait completement le defilement des pages
  plus hautes qu'un ecran — voir le commentaire au-dessus de la regle `html, body` dans le
  `<style>` de `index.html` si ce comportement doit un jour etre restaure pour une page precise.

## PWA — installation et compatibilite
- Chrome / Edge (desktop et Android) : un bandeau personnalise "Installer NEWWOR Consulting sur cet appareil" apparait (au lieu de ne compter que sur le menu cache du navigateur), construit a partir de l'evenement `beforeinstallprompt`. "Non merci" le masque definitivement sur cet appareil (`localStorage`).
- Safari iOS : pas d'invite automatique ; un bandeau propose "Partager → Sur l'ecran d'accueil". Le stockage local peut etre vide par iOS apres 7 jours sans ouverture si le site n'a pas ete ajoute a l'ecran d'accueil.
- Firefox : fonctionne comme un site classique si l'installation n'est pas proposee (repli automatique, `display_override`).
- HTTPS obligatoire pour le service worker — deja le cas sur GitHub Pages.

### Mise a jour du service worker
Depuis la v13 (`sw.js`), une nouvelle version installee ne prend plus la main automatiquement :
elle reste "en attente" et la page affiche un bandeau "Une nouvelle version du site est disponible
— Mettre à jour". Ca evite qu'une mise a jour interrompe en silence quelqu'un en train de remplir
un formulaire. Apres toute modification de `index.html`, `support.js` ou des assets, incrementer
`CACHE_NAME` dans `sw.js` (ex. `newwor-shell-v14`) comme avant — c'est ce qui declenche la detection
de nouvelle version chez les visiteurs qui ont deja le site ouvert ou installe.

### Indicateur de connexion
Un bandeau orange apparait en haut de l'ecran des que l'appareil perd la connexion ("Vous êtes hors
ligne — certaines actions ne fonctionneront pas"), et se transforme brievement en confirmation verte
("Connexion rétablie") au retour du reseau avant de disparaitre. Purement informatif, cote
navigateur (`window.addEventListener('online'/'offline', ...)`), independant du service worker.

### Raccourcis d'application
`manifest.json` declare 4 raccourcis (clic droit sur l'icone installee sur desktop, appui long sur
mobile) : **Tableau de bord**, **Devis**, **Factures**, **Tickets**. Chacun pointe vers `./#dashboard`,
`./#devis`, `./#factures` ou `./#tickets` ; au chargement, si une session client **deja approuvee**
est active sur l'appareil, le site ouvre directement la page correspondante (sinon le raccourci est
simplement ignore et l'ecran de connexion s'affiche normalement). Cote securite : chaque vue client
(tableau de bord, devis, factures, tickets, suivi de projet, profil) verifie desormais individuellement
que le compte est approuve (`!clientBlocked`), pas seulement le tableau de bord comme avant — un lien
direct ne peut donc jamais exposer les donnees d'un compte en attente de validation.

### Captures d'ecran (ecran d'installation enrichi sur Chrome/Edge)
`manifest.json` reference deux captures dans `assets/screenshots/` (`desktop-accueil.png` en
`form_factor: wide`, `mobile-accueil.png` en `narrow`) montrant la page d'accueil publique. A
regenerer et remplacer si le design de la page d'accueil change significativement.

### A savoir : rafraichissement du tableau de bord client juste apres connexion
En testant ces ameliorations, un comportement a ete observe sur le tableau de bord client : juste
apres une connexion tres rapide (reseau tres rapide ou donnees deja en cache), les compteurs
("Devis en attente", "Factures impayées", "Tickets ouverts") peuvent occasionnellement rester a 0
le temps d'un rafraichissement manuel ou d'un changement de page, alors que les donnees sont bien
chargees correctement en arriere-plan (visibles immediatement si on va sur "Devis"/"Factures"/
"Tickets"). Ca ressemble a un probleme d'affichage (l'ecran ne se redessine pas tout de suite) plutot
qu'a une perte de donnees, et semble lie au moteur de rendu du framework (`support.js`) plutot qu'au
code de ce site. Non corrige ici (hors perimetre des ameliorations PWA demandees, et risque de
modifier `support.js` sans l'avoir pleinement audite) — a signaler si des clients remontent le meme
symptome.

## Publication (GitHub Pages)
Settings → Pages → Source: `Deploy from a branch` → branche `master`, dossier `/ (root)`.
Le site sera disponible sur `https://newworuser15.github.io/newworco/`.

## Developpement
Aucune dependance, aucun build. Ouvrir `index.html` dans un navigateur
(ou servir le dossier : `python3 -m http.server`).

Pour tester la PWA localement (le service worker ne s'active pas sur `file://`) :
```
python3 -m http.server 8000
```
puis ouvrir `http://localhost:8000` et verifier l'onglet "Application" des DevTools (Manifest, Service Workers) ou lancer l'audit Lighthouse. Pour tester le rendu mobile, ouvrir les DevTools, activer le mode appareil mobile (Ctrl/Cmd+Shift+M) et choisir un gabarit (ex. iPhone).
