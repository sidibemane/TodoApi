# TodoApi

API REST sécurisée construite avec ASP.NET Core 10, Entity Framework Core et JWT.

## Prérequis
- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)
- [Docker](https://www.docker.com/products/docker-desktop/) (optionnel)

## Exécuter l'application localement
```bash
git clone https://github.com/Abiatou/TodoApi.git
cd TodoApi
dotnet run --launch-profile http
```
Ouvrez : http://localhost:5253/scalar/v1

## Avec Docker
```bash
docker build -t todoapi .
docker run -d -p 8080:8080 todoapi
```

## Endpoints

### Auth
| Méthode | URL | Description |
|---------|-----|-------------|
| POST | /api/auth/register | Créer un compte |
| POST | /api/auth/login | Se connecter |

### Todos (authentification requise)
| Méthode | URL | Rôle requis |
|---------|-----|-------------|
| GET | /api/todoitems | user, admin |
| GET | /api/todoitems/{id} | user, admin |
| POST | /api/todoitems | admin uniquement |
| PUT | /api/todoitems/{id} | admin uniquement |
| DELETE | /api/todoitems/{id} | admin uniquement |

## Tester avec curl

### 1. Créer un admin
```bash
curl -X POST http://localhost:5253/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"fullName":"Admin","email":"admin@test.com","password":"Admin@123!","role":"admin"}'
```

### 2. Se connecter
```bash
curl -X POST http://localhost:5253/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@test.com","password":"Admin@123!"}'
```

### 3. Utiliser le token
```bash
curl http://localhost:5253/api/todoitems \
  -H "Authorization: Bearer VOTRE_TOKEN"
```