# Spring Boot API REST sécurisée avec JWT
---
## Description
---
Ce projet est une API REST développée avec Spring Boot qui implémente une authentification sécurisée à l'aide de JSON Web Tokens (JWT). L'approche est **stateless** : aucune session n'est stockée côté serveur, chaque requête contient un jeton signé qui prouve l'identité de l'utilisateur.

---
## Technologies utilisées
---
- Spring Boot 3
- Spring Security 6
- Spring Data JPA
- MySQL
- JJWT (JSON Web Token)
- Lombok
---
## Fonctionnalités
---
- Authentification des utilisateurs avec génération de token JWT
- Autorisation basée sur les rôles (USER, ADMIN)
- Architecture stateless sans session
- Filtre JWT personnalisé pour valider les tokens
- Endpoints REST sécurisés
---
## Structure du projet
---
<img width="533" height="752" alt="image" src="https://github.com/user-attachments/assets/e94f06b8-3b45-463b-b3ea-6f51735f3ee4" />

---
## Tests avec Postman
---
# Test 1 : Authentification 
---
<img width="1920" height="1080" alt="Screenshot (1166)" src="https://github.com/user-attachments/assets/345359c5-225e-4773-a9f1-917a0c0eddc7" />

# Test 2 : Accès protégé
---
<img width="1920" height="1080" alt="Screenshot (1168)" src="https://github.com/user-attachments/assets/dfe95516-8252-4235-bccf-a0fd3add0ffc" />

# Test 3 : Accès interdit - Sans token
---
<img width="1920" height="1080" alt="Screenshot (1169)" src="https://github.com/user-attachments/assets/7da35646-fee0-450f-9cdd-3a06cecb65d2" />

---
## Auteur
---
AIT LECHGUEUR BASMA
