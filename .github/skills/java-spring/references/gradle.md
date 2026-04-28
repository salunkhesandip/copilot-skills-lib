# Gradle Build Conventions

## Standard Project Layout

```
project-root/
├── build.gradle              # Module build config
├── settings.gradle           # Project name declaration
├── gradlew / gradlew.bat     # Gradle wrapper (always commit)
└── gradle/
    ├── wrapper/
    │   ├── gradle-wrapper.jar
    │   └── gradle-wrapper.properties
    ├── dependencies.gradle   # Centralized dependency versions
    └── libs.versions.toml    # (alternative) Version catalog
```

## build.gradle Template

```groovy
plugins {
    id 'java'
    id 'org.springframework.boot' version '3.3.0'
    id 'io.spring.dependency-management' version '1.1.5'
    id 'jacoco'
}

group = 'com.example'
version = '0.0.1-SNAPSHOT'

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}

configurations {
    compileOnly {
        extendsFrom annotationProcessor
    }
}

repositories {
    mavenCentral()
}

apply from: 'gradle/dependencies.gradle'

test {
    useJUnitPlatform()
    finalizedBy jacocoTestReport
}

jacocoTestReport {
    dependsOn test
    reports {
        xml.required = true
        html.required = true
    }
}

jacocoTestCoverageVerification {
    violationRules {
        rule {
            limit {
                minimum = 0.80
            }
        }
    }
}
```

## gradle/dependencies.gradle

```groovy
dependencies {
    // Core
    implementation 'org.springframework.boot:spring-boot-starter-web'
    implementation 'org.springframework.boot:spring-boot-starter-validation'
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
    implementation 'org.springframework.boot:spring-boot-starter-actuator'

    // Utilities
    compileOnly 'org.projectlombok:lombok'
    annotationProcessor 'org.projectlombok:lombok'
    implementation 'org.mapstruct:mapstruct:1.5.5.Final'
    annotationProcessor 'org.mapstruct:mapstruct-processor:1.5.5.Final'

    // Database
    runtimeOnly 'org.postgresql:postgresql'

    // Testing
    testImplementation 'org.springframework.boot:spring-boot-starter-test'
    testRuntimeOnly 'com.h2database:h2'
}
```

## libs.versions.toml (Version Catalog)

```toml
[versions]
spring-boot = "3.3.0"
mapstruct = "1.5.5.Final"
lombok = "1.18.32"

[libraries]
mapstruct = { module = "org.mapstruct:mapstruct", version.ref = "mapstruct" }
mapstruct-processor = { module = "org.mapstruct:mapstruct-processor", version.ref = "mapstruct" }
lombok = { module = "org.projectlombok:lombok", version.ref = "lombok" }

[plugins]
spring-boot = { id = "org.springframework.boot", version.ref = "spring-boot" }
```

## Common Gradle Commands

| Command | Purpose |
|---------|---------|
| `./gradlew build` | Compile, test, and package |
| `./gradlew test` | Run tests only |
| `./gradlew bootRun` | Start app locally |
| `./gradlew bootJar` | Build executable JAR |
| `./gradlew dependencies` | Show dependency tree |
| `./gradlew dependencyUpdates` | Check for newer versions (requires plugin) |
| `./gradlew jacocoTestReport` | Generate coverage report |
| `./gradlew clean build` | Clean and rebuild |

## Wrapper Version

Always use the Gradle wrapper — never require a global Gradle install.

```properties
# gradle/wrapper/gradle-wrapper.properties
distributionUrl=https\://services.gradle.org/distributions/gradle-8.8-bin.zip
```

## Multi-Module Projects

```groovy
// settings.gradle
rootProject.name = 'my-app'
include 'core', 'api', 'persistence'
```

```groovy
// core/build.gradle
dependencies {
    implementation project(':persistence')
}
```

## Anti-patterns

- Do NOT hardcode dependency versions inline — use the version catalog or `dependencies.gradle`
- Do NOT commit `build/` or `.gradle/` directories (add to `.gitignore`)
- Do NOT use `compile` scope (removed in Gradle 7) — use `implementation`
- Do NOT skip the wrapper — always use `./gradlew`
