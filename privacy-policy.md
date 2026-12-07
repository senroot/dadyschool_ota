# Politique de confidentialité — Daddy's School

**Dernière mise à jour : 6 décembre 2026**

La présente politique explique comment **Thierno Malick Camara**, administrateur et propriétaire de **Daddy's School**, sous l’égide de **Sénégal Trading Compagny** (le « responsable du traitement » ou « nous »), traite les données personnelles dans l’application et les services associés. **Amadou Diawara** intervient comme développeur associé dans le cadre de ses missions techniques.

Nous accordons une attention particulière à la protection des enfants et au principe de ne collecter que les données utiles au service.

## 1. Données traitées

Selon les fonctionnalités utilisées, nous pouvons traiter :

- **Compte du parent :** nom, numéro de téléphone, adresse email associée au compte, identifiants de compte, rôle et informations de profil. L’adresse de connexion peut être créée à partir du numéro de téléphone.
- **Profil de l’élève :** nom, date de naissance si elle est renseignée, classe ou niveau scolaire, code secret de connexion et lien avec le compte parent.
- **Activité pédagogique :** cours consultés, progression, leçons terminées, réponses aux quiz, résultats, points, badges et statistiques nécessaires au suivi parental.
- **Contenus familiaux :** récompenses, objectifs, événements et rappels enregistrés dans l’agenda.
- **Messagerie :** identifiants des conversations, contenu des messages, expéditeur, date et état de lecture.
- **Contacts :** numéros présents dans le carnet de contacts uniquement si vous demandez leur synchronisation. Ils sont transformés en empreintes techniques HMAC pour vérifier les relations mutuelles ; les numéros du carnet ne sont pas conservés en clair ni les noms associés.
- **Paiement et abonnement :** formule, montant, devise, moyen de paiement, état, dates et références de transaction. Les données complètes de carte ou de compte sont traitées par le prestataire de paiement ; nous ne cherchons pas à enregistrer le numéro complet de carte ni le code de sécurité.
- **Notifications et appareils :** autorisation de notification, jeton technique FCM, plateforme, identifiant d’appareil, état d’activité et informations nécessaires à la limite de deux appareils.
- **Données techniques :** journaux nécessaires à la sécurité, à la synchronisation et au diagnostic. Certaines données sont également conservées localement pour le fonctionnement hors connexion.

Ne saisissez pas dans les messages, événements ou autres champs libres des informations sensibles qui ne sont pas nécessaires au service.

## 2. Finalités et bases du traitement

Nous utilisons ces données pour :

- créer et gérer les comptes parent et élève ;
- fournir les cours, exercices et fonctionnalités familiales ;
- sauvegarder et synchroniser la progression ;
- permettre le suivi parental et l’utilisation de l’agenda ;
- gérer les abonnements et les paiements ;
- envoyer les notifications demandées ;
- fournir le support technique et la messagerie entre contacts mutuels ;
- protéger les comptes, prévenir les abus et respecter nos obligations légales.

Selon le contexte et la loi applicable, ces traitements reposent sur l’exécution du service demandé, votre consentement, le respect d’obligations légales ou nos intérêts légitimes à sécuriser et améliorer le service.

## 3. Contacts et messagerie entre parents

L’accès au carnet de contacts est demandé uniquement lorsque vous choisissez de synchroniser votre répertoire. Vous pouvez refuser cette autorisation et continuer à utiliser les autres fonctionnalités de l’Application.

La découverte d’un parent est possible uniquement si **les deux parents ont enregistré le numéro de l’autre et ont accepté d’être trouvés**. Les empreintes HMAC sont protégées par une clé conservée côté serveur. Elles ne permettent pas d’afficher directement les numéros. Seuls le nom et l’avatar public du parent sont présentés dans la messagerie ; aucun email ou numéro n’est affiché dans les conversations.

Vous pouvez retirer votre autorisation de découverte à tout moment. La désactivation supprime la possibilité de nouveaux échanges, sans supprimer l’historique accessible aux participants. Les messages sont visibles uniquement par les participants et, pour le support, par les administrateurs autorisés.

## 4. Prestataires et destinataires

Les données sont accessibles uniquement aux personnes autorisées et aux prestataires nécessaires au fonctionnement de l’Application, dans la limite de leurs missions :

- **Supabase** pour l’authentification, la base de données, le stockage, la messagerie et les fonctions serveur ;
- **Firebase / Firebase Cloud Messaging** pour les notifications push ;
- **Stripe, Wave et Orange Money** selon le moyen de paiement choisi ;
- **GitHub** pour l’hébergement des fichiers de mise à jour et des documents publics ;
- les fournisseurs d’hébergement, de sécurité ou d’assistance technique strictement nécessaires.

Nous pouvons également communiquer des données si la loi l’exige, pour répondre à une demande légale valide ou pour protéger les droits, la sécurité et l’intégrité des utilisateurs et du service. Nous ne vendons pas les données personnelles à des tiers à des fins publicitaires.

## 5. Données des enfants et rôle du parent

Le parent ou représentant légal crée et gère les profils d’élèves mineurs. Il déclare être habilité à le faire, fournit les informations nécessaires et supervise l’utilisation de l’Application par l’enfant. Les demandes d’accès, de rectification ou de suppression concernant un enfant doivent être adressées par son parent ou représentant légal, sous réserve de la loi applicable.

Le code secret de l’élève sert à sa connexion. Le parent doit le conserver en lieu sûr et nous informer rapidement de tout accès suspect.

## 6. Conservation et stockage local

Nous conservons les données aussi longtemps que nécessaire pour fournir l’Application, gérer le compte et l’abonnement, assurer la sécurité et satisfaire aux obligations légales ou comptables. Certaines données de transaction peuvent être conservées pendant la durée imposée par la loi. Les sauvegardes peuvent subsister temporairement dans les cycles techniques habituels avant leur suppression.

Pour le fonctionnement hors connexion, certaines informations de compte, de cours ou de progression peuvent être mises en cache sur l’appareil. La déconnexion efface les données de session, mais il peut être nécessaire d’effacer les données de l’Application ou de la désinstaller pour supprimer d’autres éléments locaux.

## 7. Transferts internationaux

Nos prestataires peuvent traiter ou héberger des données dans des pays autres que votre pays de résidence. Lorsque la loi applicable l’exige, nous nous appuyons sur un mécanisme de transfert et des garanties appropriés. Les modalités dépendent du prestataire et de votre lieu de résidence.

## 8. Sécurité

Nous mettons en œuvre des mesures techniques et organisationnelles destinées à protéger les données : contrôle d’accès, règles de sécurité de la base, limitation à deux appareils, relations mutuelles pour la messagerie et absence de stockage en clair des numéros du carnet de contacts.

Aucun service en ligne ou stockage local ne peut toutefois être garanti comme totalement sûr. Protégez votre appareil et ne partagez pas le code secret de l’élève. Si vous pensez qu’un compte est compromis, contactez-nous rapidement.

## 9. Vos choix et vos droits

Vous pouvez gérer les autorisations de notifications et de contacts dans les réglages de votre appareil. Vous pouvez activer ou désactiver la découverte des parents dans la messagerie et demander la suppression des empreintes associées à votre compte.

Dans les limites prévues par la loi applicable, vous pouvez demander l’accès à vos données, leur rectification, leur suppression, la limitation de leur traitement, leur portabilité ou vous opposer à certains traitements, ainsi que retirer un consentement lorsque le traitement en dépend. Nous pouvons demander des informations raisonnables pour vérifier l’identité et l’autorité du demandeur. Certaines données peuvent devoir être conservées pour respecter la loi ou établir, exercer ou défendre des droits en justice.

La désinstallation de l’Application arrête son utilisation sur l’appareil, mais ne constitue pas à elle seule une demande de suppression des données déjà enregistrées sur nos serveurs.

## 10. Modifications

Nous pouvons modifier cette politique pour refléter l’évolution de l’Application ou de la loi. La version en vigueur sera publiée avec sa date de mise à jour. Lorsque la loi l’exige, nous demanderons le consentement nécessaire avant d’appliquer un changement.

## 11. Contact

Pour toute question, demande relative à vos données ou demande concernant le profil d’un enfant, contactez :

- **Thierno Malick Camara — Administrateur et propriétaire**, Sénégal Trading Compagny ;
- téléphone : [77 334 58 58](tel:+221773345858) ;
- email : [thiernomalickcamara@gmail.com](mailto:thiernomalickcamara@gmail.com) ;
- email professionnel : [senegaltradingcompagny@gmail.com](mailto:senegaltradingcompagny@gmail.com).

**Amadou Diawara — Développeur associé.**
