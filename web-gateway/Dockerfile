# ===== build stage =====
FROM maven:3.9-eclipse-temurin-17 AS build
WORKDIR /src
COPY . .
RUN mvn -q -DskipTests package
RUN JAR_FILE=$(ls target/*-SNAPSHOT.jar || ls target/*.jar | head -n 1) && cp "$JAR_FILE" /app.jar

# ===== runtime stage (multi-arch) =====
FROM eclipse-temurin:17-jre-jammy
ENV JAVA_OPTS="-XX:MaxRAMPercentage=75.0 -XX:+UseZGC"
ENV SERVER_PORT=8080
EXPOSE 8080
COPY --from=build /app.jar /app.jar
RUN apt-get update && apt-get install -y wget && rm -rf /var/lib/apt/lists/*
HEALTHCHECK --interval=10s --timeout=3s --retries=20 \
  CMD wget -qO- http://localhost:${SERVER_PORT}/actuator/health | grep -q UP || exit 1
ENTRYPOINT ["sh","-c","java $JAVA_OPTS -jar /app.jar --server.port=${SERVER_PORT}"]
