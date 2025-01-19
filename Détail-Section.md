Bienvenue dans la section détail. Ce document a pour objectif de détailler les étapes et outils clef du projet afin de guider chaque membre de l'équipe.

---

## Section Détail : NGINX

### **Qu'est-ce que NGINX ?**
NGINX est un serveur web open-source très performant, conçu pour gérer des connexions simultanées de manière efficace. En plus d'être un serveur HTTP, NGINX peut également être utilisé comme proxy inverse, serveur de messagerie ou encore équilibrage de charge.

### **Principes et Buts :**
- **Serveur HTTP :** Permet de servir des pages web statiques et dynamiques.
- **Proxy Inverse :** Relaye les requêtes des clients vers des serveurs backend.
- **Équilibrage de Charge :** Répartit les requêtes sur plusieurs serveurs pour optimiser les performances.
- **Gestion des Connexions Concurentes :** Conçu pour gérer efficacement un grand nombre de connexions simultanées grâce à une architecture événementielle.

### **Installation :**

#### **Sur Ubuntu :**
```bash
sudo apt update
sudo apt install nginx
```

#### **Vérification de l'installation :**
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
  server {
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

## Outils et Références

1. **Documentation HTTP/1.1 :** [RFC 2616](https://www.rfc-editor.org/rfc/rfc2616)
2. **Tests avec NGINX :** Utilisez NGINX comme référence pour valider le comportement de votre serveur.
3. **Analyse mémoire :** Valgrind pour détecter les fuites mémoire.
