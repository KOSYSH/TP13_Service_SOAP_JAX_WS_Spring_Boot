# TP13 – Web Service SOAP avec JAX-WS et Spring Boot

## 1. Lancement du service et vérification du WSDL

Le projet Maven utilise Spring Boot, Apache CXF et Spring Data JPA. Nous lançons `DemoApplication`, puis nous importons le [WSDL du service BanqueWS](http://localhost:8082/services/ws?wsdl) dans le projet `TestBanqueSOAP` de SoapUI.

![WSDL du service BanqueWS dans SoapUI](captures/00-wsdl.png)

Le WSDL décrit les opérations du service et permet à SoapUI de générer les requêtes XML. La base H2 est accessible depuis la [console H2](http://localhost:8082/h2-console) avec l’URL JDBC `jdbc:h2:mem:testdb`, l’utilisateur `sa` et un mot de passe vide.

## 2. Tests avec SoapUI

### Création d’un compte

![Requête createCompte et réponse SOAP](captures/01-creation-compte.png)

Nous appelons `createCompte` avec un solde de 1 500 et le type `COURANT`. La réponse contient le compte créé, son identifiant `1` et sa date de création.

### Liste des comptes

![Requête getComptes et réponse SOAP](captures/02-liste-comptes.png)

L’opération `getComptes` renvoie la liste des comptes. Le compte créé apparaît dans la réponse XML.

### Recherche par identifiant

![Requête getCompteById et réponse SOAP](captures/03-recherche-compte.png)

Nous envoyons l’identifiant `1` à `getCompteById`. La réponse contient le compte courant et son solde de 1 500.

### Suppression du compte

![Requête deleteCompte et réponse SOAP](captures/04-suppression-compte.png)

Nous appelons `deleteCompte` avec le même identifiant. La réponse contient `true`. Un nouvel appel à `getComptes` confirme que le compte a été supprimé.
