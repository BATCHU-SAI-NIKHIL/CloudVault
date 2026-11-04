# ── Build Stage ────────────────────────────────────────────────
FROM maven:3.9.6-eclipse-temurin-17 AS builder

WORKDIR /app
COPY pom.xml .
# Download dependencies first (layer cache)
RUN mvn dependency:go-offline -B

COPY src ./src
RUN mvn clean package -DskipTests -B

# ── Runtime Stage (Google Distroless Java 17) ─────────────────────
# Distroless contains only the Java runtime and zero OS bloat (no shell, package manager, or background daemons)
# Significantly reduces image size, attack surface, and baseline RAM footprint.
FROM gcr.io/distroless/java17-debian12:nonroot

WORKDIR /app

COPY --from=builder /app/target/*.jar app.jar

EXPOSE 9090

# Memory Tuning for < 500MB RAM:
# - -Xms128m -Xmx350m: Cap max heap strictly to 350MB
# - -XX:MaxMetaspaceSize=96m: Cap class metadata growth
# - -XX:+UseSerialGC: Eliminates thread and memory overhead of multi-threaded GC (saves ~30-50MB RAM)
# - -XX:+UseStringDeduplication: Saves memory on repeated strings
# - -XX:+ExitOnOutOfMemoryError: Fails fast rather than hanging in low-memory conditions
ENTRYPOINT [ \
  "java", \
  "-Xms128m", \
  "-Xmx350m", \
  "-XX:MaxMetaspaceSize=96m", \
  "-XX:+UseSerialGC", \
  "-XX:+UseStringDeduplication", \
  "-XX:+ExitOnOutOfMemoryError", \
  "-jar", \
  "app.jar" \
]
