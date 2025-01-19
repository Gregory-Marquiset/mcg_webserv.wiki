# 🔎 Section Détail
Bienvenue dans la section détail, ce document a pour objectif de détailler les étapes et outils clef du projet afin de guider chaque membre de l'équipe et d'aider a mieut comprendre les différente notion aborder par le projet.

---

## 🌐 NGINX

### **Qu'est-ce que NGINX ?**
NGINX est un serveur web open-source très performant, conçu pour gérer des connexions simultanées de manière efficace. En plus d'être un serveur HTTP, NGINX peut également être utilisé comme proxy inverse, serveur de messagerie ou encore équilibrage de charge.

### **Principes et Buts :**
- **Serveur HTTP :** Permet de servir des pages web statiques et dynamiques.
- **Proxy Inverse :** Relaye les requêtes des clients vers des serveurs backend.
- **Équilibrage de Charge :** Répartit les requêtes sur plusieurs serveurs pour optimiser les performances.
- **Gestion des Connexions Concurentes :** Conçu pour gérer efficacement un grand nombre de connexions simultanées grâce à une architecture événementielle.

### **Installation :**

```bash
sudo apt update
sudo apt install nginx
```

Après l'installation, lancez NGINX :
```bash
sudo systemctl start nginx
```
Vérifiez qu'il est actif :
```bash
sudo systemctl status nginx
```
Par défaut, le serveur est accessible sur [http://localhost:80](http://localhost:80).

### **Configuration de Base :**
Le fichier de configuration principal de NGINX se trouve généralement dans `/etc/nginx/nginx.conf`. Voici les éléments clés :

- **Serveur par défaut :**
```nginx
server
{
      listen 80;
      server_name localhost;
      root /var/www/html;
      index index.html;
}
  ```
- **Logs :**
  Configurez les logs d'accès et d'erreur pour le débogage :
  ```nginx
  access_log /var/log/nginx/access.log;
  error_log /var/log/nginx/error.log;
  ```

### **Tests avec NGINX :**

1. **Tester une requête GET :**
   - Placez un fichier `index.html` dans `/var/www/html`.
   - Accédez à `http://localhost` depuis un navigateur.

2. **Tester une requête POST :**
   Utilisez `curl` :
   ```bash
   curl -X POST -d "param1=value1&param2=value2" http://localhost
   ```

3. **Comparer avec votre Webserv :**
   - Analysez les en-têtes et réponses générées par NGINX.
   - Validez que votre serveur produit des résultats similaires pour les mêmes scénarios.

### **Ressources Complémentaires :**
- [Documentation officielle NGINX](https://nginx.org/en/docs/)
- [Tutoriel DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-20-04)

---

## 📃 Fichier de Configuration

### Qu'est-ce qu'un fichier de configuration ?
Un fichier de configuration est un document utilisé par un programme pour définir ses paramètres et son comportement. Il permet de personnaliser les fonctionnalités du programme sans modifier le code source.

### À quoi sert-il ?
- Définir les paramètres essentiels du serveur.
- Faciliter la gestion et la maintenance.
- Permettre une personnalisation sans recompiler le code.

### 📄 Établir un Fichier de Configuration Minimal

Pour un serveur HTTP minimal, le fichier de configuration doit inclure :
1. **Port d'écoute :** Définit sur quel port le serveur accepte les connexions.
2. **Chemin racine :** Indique où les fichiers statiques sont stockés.
3. **Page par défaut :** Fichier à servir si une requête pointe vers un répertoire (ex. `index.html`).

### Exemple :
```conf
server
{
    listen 80;
    root /var/www/html;
    index index.html;
}
```

### 📑 Fichier de Configuration Complet

### Que doit contenir un fichier complet ?
- **Multiples serveurs :** Définir plusieurs blocs de serveurs pour différents domaines ou ports.
- **Pages d'erreur personnalisées :** Associer des pages HTML à des codes d'erreur spécifiques.
- **Limitations des clients :** Taille maximale des requêtes.
- **Redirections :** Configurer des redirections HTTP.
- **CGI :** Définir les extensions de fichiers pour exécuter des scripts dynamiques.

### Points de vérification :
- Les chemins définis existent sur le système.
- Les permissions de fichiers/dossiers sont correctes.
- Le fichier suit une structure valide et est lisible par le serveur.

### Exemple avancé :
```conf
server
{
    listen 80;
    server_name example.com;
    root /var/www/example;

    error_page 404 /404.html;
    client_max_body_size 10M;

    location /upload
    {
        root /var/uploads;
        allow_methods POST;
    }
}
```

---

## 📧 Implémenter les Méthodes HTTP

### Qu'est-ce que HTTP ?
HTTP (HyperText Transfer Protocol) est un protocole de communication utilisé sur le Web pour transférer des données entre clients (navigateurs) et serveurs.

### Les méthodes HTTP principales :
1. **GET :** Récupérer une ressource.
2. **POST :** Envoyer des données au serveur (ex. formulaires).
3. **DELETE :** Supprimer une ressource.

### Comment les implémenter ?
- Analyser la requête pour identifier la méthode.
- Implémenter une fonction dédiée pour chaque méthode.
- Gérer les réponses en respectant les codes HTTP (200, 404, etc.).

### Exemple :
```cpp
if (method == "GET")
{
    handle_get(request);
}
else if (method == "POST")
{
    handle_post(request);
}
```

---

### 📬️ Compatibilité avec HTTP/1.1

### Pourquoi HTTP/1.1 ?
- Standard largement utilisé.
- Supporte des fonctionnalités essentielles comme les connexions persistantes et les en-têtes avancés.

### Principales exigences :
- **Connexions persistantes :** Garder la connexion ouverte pour plusieurs requêtes.
- **En-têtes obligatoires :** `Host`, `Content-Length`.
- **Gestion des codes d'état :** Retourner des réponses claires et appropriées.

Documentation HTTP/1.1 : [RFC 2616](https://www.rfc-editor.org/rfc/rfc2616)

---

## 🔓️ Serveur Non-Bloquant

### Qu'est-ce qu'un serveur non bloquant ?
- **Bloquant :** Une opération doit se terminer avant de passer à la suivante.
- **Non-bloquant :** Permet de gérer plusieurs connexions simultanément sans attendre la fin de chaque opération.

### Pourquoi l'utiliser ?
- Meilleure performance sous forte charge.
- Gestion efficace des ressources système.

### Comment le mettre en place ?
- Utiliser `poll()` ou `select()` pour surveiller plusieurs descripteurs de fichiers.
- Traiter les événements en fonction de leur disponibilité.

---

## 🍪 Support des Cookies

### Qu'est-ce qu'un cookie ?
Un cookie est un petit fichier stocké par le navigateur pour garder des informations entre les sessions.

### À quoi sert-il ?
- Suivi des sessions utilisateur.
- Stockage de préférences (ex. langue, thèmes).

### Mise en place :
- Ajouter un en-tête `Set-Cookie` dans les réponses HTTP.
- Lire l'en-tête `Cookie` dans les requêtes pour récupérer les données stockées.

---

## 📚️ Gestion des Sessions

### Qu'est-ce qu'une session ?
Une session représente une interaction continue entre un utilisateur et le serveur.

### À quoi sert-elle ?
- Identifier les utilisateurs sans nécessiter une connexion permanente.
- Stocker des données temporaires comme un panier d'achat.

### Mise en place :
- Associer un ID de session unique à chaque utilisateur.
- Utiliser des cookies pour transmettre l'ID de session.
- Stocker les données de session côté serveur (en mémoire ou en base de données).

---

## 🤖 Multiples CGIs

### Qu'est-ce qu'un CGI ?
Le Common Gateway Interface (CGI) permet d'exécuter des programmes externes pour générer des réponses dynamiques.

### Pourquoi l'utiliser ?
- Supporter des langages dynamiques comme PHP ou Python.
- Permettre des interactions utilisateur complexes (ex. formulaires).

### Mise en place :
- Associer des extensions de fichiers (ex. `.php`, `.py`) à un interpréteur.
- Passer les données de la requête au script via des variables d'environnement.
- Renvoyer les résultats du script comme réponse HTTP.

### Exemple :
```conf
location /cgi-bin
{
    root /var/www/cgi-bin;
    cgi_pass /usr/bin/python3;
}
```