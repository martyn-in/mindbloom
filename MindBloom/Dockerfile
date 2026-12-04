FROM eclipse-temurin:21-jdk AS build
WORKDIR /app
COPY src/ ./src/
RUN javac -encoding UTF-8 -d build src/MindBloom.java && jar --create --file MindBloom.jar --main-class MindBloom -C build .
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=build /app/MindBloom.jar ./MindBloom.jar
ENV PUBLIC_DEMO=true
ENV PORT=10000
EXPOSE 10000
CMD ["java", "-jar", "MindBloom.jar"]
