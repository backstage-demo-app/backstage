FROM eclipse-temurin:${{ values.javaVersion }}-jre-alpine

WORKDIR /app

COPY target/*.jar app.jar

EXPOSE ${{ values.port }}

HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
  CMD wget -qO- http://localhost:${{ values.port }}/actuator/health || exit 1

ENTRYPOINT ["java", "-jar", "app.jar"]
