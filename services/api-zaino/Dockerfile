# services/api-zaino/Dockerfile

# Não precisamos mais do Maven aqui, pois o GitHub Actions já compilou!
# Usamos apenas a imagem leve para rodar o Java
FROM eclipse-temurin:21-jre-alpine

WORKDIR /app

# Copia o .jar que foi gerado pelo passo anterior do GitHub Actions
# O caminho é relativo à pasta onde o Dockerfile está
COPY target/*.jar app.jar

# Define a porta
EXPOSE 8080

# Comando para rodar
ENTRYPOINT ["java", "-jar", "app.jar"]