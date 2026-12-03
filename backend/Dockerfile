# Image de base : Java 17 (version du projet), JRE seulement = image plus légère
FROM eclipse-temurin:17-jre-alpine

# Dossier de travail dans le conteneur
WORKDIR /app

# Copie du livrable généré par "mvn clean package -DskipTests"
COPY target/backend-1.0.0.jar app.jar

# Port utilisé par l'application Spring Boot
EXPOSE 8080

# Commande lancée au démarrage du conteneur
ENTRYPOINT ["java", "-jar", "app.jar"]
