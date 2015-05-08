Welcome to the DUTIL_FORCONT wiki!

# Configuration
## Structure des dossiers

```
/apps/
├── apache-maven-3.3.1
│   ├── bin
│   ├── boot
│   ├── conf
│   └── lib
├── dist
│   ├── extensions
│   └── ressources
├── eclipse
├── jdk1.7.0_75
├── ksup
│   ├── adminsite
│   ├── extensions
│   ├── fc
│   ├── images
│   ├── jsp
│   ├── medias
│   ├── META-INF
│   └── WEB-INF
├── ssh
└── tomcat
    ├── bin
    ├── conf
    ├── lib
    ├── logs
    ├── temp
    ├── webapps
    └── work
```

## Arret/relance
### Tomcat
* Start:

```/apps/tomcat/bin/startup.sh ```
* Stop:

```/apps/tomcat/bin/shutdown.sh ```

### Apache
en mode root
* Start:

```service apache2 start```
* Stop:

```service apache2 stop``` 
* Restart:

```service apache2 restart ```
* Reload:

```service apache2 reload ```

### Base de données
Pour modifier la base de données liée à l'application, il faut éditer le fichier de configuration _jtf.properties_ disponible sous ksup/webinf/classes
* Pour utiliser la base locale:

``` datastore.default.url=jdbc:mysql://localhost/KPORTAL_62?useUnicode=true&characterEncoding=UTF-8 ```
* Pour utiliser la base distante:

``` datastore.default.url=jdbc:mysql://127.0.0.1:3307/KSUP_DEMO_BITNAMI?useUnicode=true&characterEncoding=UTF-8 ```

Note: pour utiliser la base distante, il est nécessaire d'ouvrir un tunnel vers le serveur distant.

``` cd /apps/ssh/ ```

``` ssh -N -L 3307:127.0.0.1:3306 -i bitnami-hosting.pem bitnami@dutil1.bitnamiapp.com ```

## LOG
* Tomcat:

Dans le dossier ``` /apps/tomcat/logs ```

```tail -f /apps/tomcat/logs/catalina.out```

* Apache:

Dans le dossier ``` /var/log/apache2 ```

* Ksup:

Dans le dossier ``` /apps/ksup/WEB-INF/logs ```

## SSH

# Conception

# Développement

# Tests
