# Documentation API

### Base URL de l'API
```
fubizstats-api.herokuapp.com/{URI}
```

L'objet `code` est le code HTTP de la page afin de savoir si il y a une erreur ou pas.<br>
En cas d'erreur, un objet `message` est retourné.

***

### Récupérer la liste des utilisateur
```
/users
```
**Exemple de réponse**
```json
{
    "code": 200,
    "result": [
        {
            "oeuvre_id": "da1e976d-d3a7-11e4-9ff2-0cc47a44c586",
            "username": "Alice",
            "votes": 333,
            "facebook": 10,
            "twitter": 13
        }
    ]
}
```

***

### Récupérer les statistiques d'un ou plusieurs utilisateur
```
/stats/{usernames}
```
On peut passer plusieurs utilisateurs en les séparant par `;`.<br><br>
**Exemple de requête**
```
http://fubizstats-api.herokuapp.com/stats/Mercurian;bill
```
**Exemple de réponse**
```json
{
    "code": 200,
    "result": {
        "Mercurian": {
            "oeuvre": "502fbbc9-d281-11e4-9ff2-0cc47a44c586",
            "stats": {
                "2015-03-28": {
                    "14": {
                        "facebook": "8",
                        "twitter": "20",
                        "votes": "120"
                    }
                },
                "2015-03-29": {
                    "10": {
                        "facebook": "10",
                        "twitter": "24",
                        "votes": "220"
                    }
                }
            }
        }
    }
}
```

***

### Récupérer les statistique d'un jour précis d'un ou plusieurs utilisateur
```
/stats/{usernames}/{date}
```
On peut passer plusieurs utilisateurs en les séparant par `;`.<br>
La date est au format `YYYY-MM-DD`.<br><br>
**Exemple de requête**
```
http://fubizstats-api.herokuapp.com/stats/Mercurian;bill/2015-03-28
```
**Exemple de réponse**
```json
{
    "code": 200,
    "result": {
        "Mercurian": {
            "oeuvre": "502fbbc9-d281-11e4-9ff2-0cc47a44c586",
            "stats": {
                "2015-03-28": {
                    "14": {
                        "facebook": "8",
                        "twitter": "20",
                        "votes": "120"
                    },
                    "15": {
                        "facebook": "8",
                        "twitter": "20",
                        "votes": "120"
                    },
                    "16": {
                        "facebook": "8",
                        "twitter": "20",
                        "votes": "121"
                    },
                    "17": {
                        "facebook": "8",
                        "twitter": "22",
                        "votes": "124"
                    },
                    "18": {
                        "facebook": "9",
                        "twitter": "22",
                        "votes": "128"
                    },
                    "22": {
                        "facebook": "10",
                        "twitter": "23",
                        "votes": "139"
                    },
                    "23": {
                        "facebook": "10",
                        "twitter": "24",
                        "votes": "144"
                    }
                }
            }
        }
    }
}
```