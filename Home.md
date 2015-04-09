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
/apps/tomcat/bin/startup.sh 
* Stop:
/apps/tomcat/bin/shutdown.sh 
* Log:
tail -f /apps/tomcat/logs/catalina.out

### Apache
en mode root
* Start:
service apache2 start
* Stop:
service apache2 stop 
* Restart:
service apache2 restart 
* Reload:
service apache2 reload 
* Log:
/var/log/apache2/*.log

## Structure des dossiers

# Conception

# Développement

# Tests
