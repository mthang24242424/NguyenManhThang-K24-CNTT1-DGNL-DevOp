# Giai đoạn build: có JDK 17 và Gradle, chỉ dùng để tạo jar.
FROM gradle:8.10.2-jdk17-alpine AS build
WORKDIR /workspace

COPY build.gradle settings.gradle ./
COPY src ./src

RUN gradle bootJar --no-daemon

# Nguồn JRE 17 (chỉ runtime, không có JDK/Gradle).
FROM eclipse-temurin:17-jre-alpine AS jre

# Bỏ archive CDS cho heap lớn (không cần cho container) để giảm kích thước.
RUN rm -f /opt/java/openjdk/lib/server/classes_nocoops.jsa

# Giai đoạn runtime: Alpine tối giản + JRE 17 + jar.
FROM alpine:3.24

# Khai báo lại ARG trong stage cuối để build-arg từ CI có hiệu lực ở đây.
ARG APP_VERSION=dev

RUN addgroup -S shop && adduser -S -G shop shop

COPY --from=jre /opt/java/openjdk /opt/java/openjdk
ENV JAVA_HOME=/opt/java/openjdk \
    PATH="/opt/java/openjdk/bin:$PATH" \
    APP_VERSION=${APP_VERSION}

WORKDIR /app
COPY --chown=shop:shop --from=build /workspace/build/libs/shoplite.jar ./app.jar

USER shop

EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
