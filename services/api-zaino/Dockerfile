# services/api-zaino/Dockerfile

# Usamos apenas a imagem leve para rodar o Java (sem Maven!)
FROM eclipse-temurin:21-jre-alpine

WORKDIR /app

# Copia o .jar que O GITHUB ACTIONS já gerou antes
COPY target/*.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]