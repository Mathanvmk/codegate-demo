# CodeGate — Automated Code Quality Guardian

CodeGate stops poor-quality code from reaching production. Every commit pushed to GitHub is automatically built, tested and analysed. If the code does not meet the quality rules, the build is rejected.

**Tech stack:** Git/GitHub · Maven · Jenkins · SonarQube · Docker · Java 21

---

## How it works

```
Developer pushes code to GitHub
        │
        ▼
Jenkins detects the new commit (polls every 2 minutes)
        │
        ▼
Maven builds the code and runs unit tests (JaCoCo measures coverage)
        │
        ▼
SonarQube analyses the code (bugs, code smells, coverage, duplication)
        │
        ▼
Quality Gate checks the results against the rules
        │
   ┌────┴────┐
   ▼         ▼
 PASS ✅    FAIL ❌
 Build is   Build is rejected and
 accepted   the developer sees why
```

| Tool | Role |
|---|---|
| **GitHub** | Stores the code; every push is a new version |
| **Jenkins** | Automation server that runs the pipeline |
| **Maven** | Compiles the Java code and runs the tests |
| **JaCoCo** | Measures test coverage |
| **SonarQube** | Analyses code quality and applies the Quality Gate |
| **Docker** | Runs SonarQube without a manual install |

---

## Prerequisites

| Requirement | Notes |
|---|---|
| Windows 10/11 laptop with **8 GB+ RAM** | SonarQube alone needs ~2 GB |
| **Docker Desktop** | To run SonarQube |
| **Jenkins** (installed on Windows) | Running on `http://localhost:8081` |
| **Java 17 or higher** | Check with `java -version` (this setup used Java 21) |
| **Git** | Used by Jenkins to clone the repo |
| **GitHub account** | Public repository |

> No IDE (Eclipse/IntelliJ) is needed. Jenkins runs Maven for you.

---

## Ports used

| Service | URL |
|---|---|
| Jenkins | `http://localhost:8081` |
| SonarQube | `http://localhost:9000` |

---

## Step 1 — Run SonarQube in Docker

Open **Command Prompt** and run (as one single line):

```
docker run -d --name sonarqube -p 9000:9000 -e SONAR_VALIDATEWEBHOOKS=false sonarqube:community
```

- `-p 9000:9000` → SonarQube is available at `localhost:9000`
- `-e SONAR_VALIDATEWEBHOOKS=false` → allows SonarQube to send a webhook to Jenkins on the same laptop (newer SonarQube versions block local addresses by default)

Check it is running:

```
docker ps
```

You should see `sonarqube` with status **Up**. Wait 1–2 minutes for it to start, then open `http://localhost:9000`.

- Default login: `admin` / `admin`
- Set a new password when asked

---

## Step 2 — Set up SonarQube

### 2.1 Create the project
1. **Projects → Create a local project**
2. Project name and key: `codegate-demo`
3. Main branch: `main`
4. New code setting: **Follow the instance's default**
5. Click **Create project**

### 2.2 Generate a token
1. Click your avatar (top right) → **My Account → Security**
2. Name: `jenkins`, Type: **Global Analysis Token**
3. Click **Generate** and **copy the token** (starts with `sqa_…`). It is shown only once.

### 2.3 Create the webhook (SonarQube → Jenkins)
1. **Administration → Configuration → Webhooks → Create**
2. Name: `jenkins`
3. URL:
   ```
   http://host.docker.internal:8081/sonarqube-webhook/
   ```
4. Leave the secret empty → **Create**

> `host.docker.internal` is used because SonarQube runs **inside Docker**. Inside a container, `localhost` means the container itself, not your laptop.

### 2.4 Create the Quality Gate
1. **Quality Gates → Create** → name it `CodeGate`
2. **Add Condition → On Overall Code:**
   - **Coverage** → is less than → `80`
   - (optional) **Reliability Rating** → is worse than → `A`
3. Click **Set as Default**

> Use **Overall Code** conditions. Conditions on "New Code" are ignored on the very first analysis, so the gate would always pass at first.
>
> This SonarQube version runs in **MQR mode**, so "Bugs" appears as **Reliability** metrics.

---

## Step 3 — Set up Jenkins

### 3.1 Install the plugin
1. **Manage Jenkins → Plugins → Available plugins**
2. Search `sonarqube` → install **SonarQube Scanner**
3. Restart Jenkins if asked

Also make sure **Pipeline** and **Git** plugins are installed (they usually are).

### 3.2 Add the SonarQube token
1. **Manage Jenkins → Credentials → System → Global credentials → Add Credentials**
2. Kind: **Secret text**
3. Secret: paste the `sqa_…` token
4. ID: `sonar-token`
5. Click **Create**

### 3.3 Connect Jenkins to SonarQube
1. **Manage Jenkins → System** (use Ctrl+F → "SonarQube servers")
2. Tick **Environment variables**
3. **Add SonarQube:**
   - Name: `sonar`
   - Server URL: `http://localhost:9000`
   - Server authentication token: `sonar-token`
4. **Save**

### 3.4 Configure Maven
1. **Manage Jenkins → Tools → Maven installations → Add Maven**
2. Name: `maven3`
3. Tick **Install automatically** (Install from Apache, latest 3.x)
4. **Save**

---

## Step 4 — Project files

```
codegate-demo/
├── pom.xml
├── Jenkinsfile
├── README.md
└── src/
    ├── main/java/com/demo/Calculator.java
    └── test/java/com/demo/CalculatorTest.java
```

### `pom.xml`
```xml
<project xmlns="http://maven.apache.org/POM/4.0.0">
  <modelVersion>4.0.0</modelVersion>
  <groupId>com.demo</groupId>
  <artifactId>codegate-demo</artifactId>
  <version>1.0</version>

  <properties>
    <maven.compiler.source>17</maven.compiler.source>
    <maven.compiler.target>17</maven.compiler.target>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
  </properties>

  <dependencies>
    <dependency>
      <groupId>org.junit.jupiter</groupId>
      <artifactId>junit-jupiter</artifactId>
      <version>5.10.2</version>
      <scope>test</scope>
    </dependency>
  </dependencies>

  <build>
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-surefire-plugin</artifactId>
        <version>3.2.5</version>
      </plugin>
      <plugin>
        <groupId>org.jacoco</groupId>
        <artifactId>jacoco-maven-plugin</artifactId>
        <version>0.8.12</version>
        <executions>
          <execution>
            <goals><goal>prepare-agent</goal></goals>
          </execution>
          <execution>
            <id>report</id>
            <phase>verify</phase>
            <goals><goal>report</goal></goals>
          </execution>
        </executions>
      </plugin>
    </plugins>
  </build>
</project>
```

### `src/main/java/com/demo/Calculator.java`
```java
package com.demo;

public class Calculator {

    public int add(int a, int b) {
        return a + b;
    }
}
```

### `src/test/java/com/demo/CalculatorTest.java`
```java
package com.demo;

import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.assertEquals;

class CalculatorTest {

    @Test
    void addsTwoNumbers() {
        Calculator calc = new Calculator();
        assertEquals(5, calc.add(2, 3));
    }
}
```

### `Jenkinsfile`
```groovy
pipeline {
  agent any

  options {
    disableConcurrentBuilds()
  }

  tools {
    maven 'maven3'
  }

  triggers {
    pollSCM('H/2 * * * *')
  }

  stages {
    stage('Build & Test') {
      steps {
        bat 'mvn clean verify'
      }
    }

    stage('SonarQube Analysis') {
      steps {
        withSonarQubeEnv('sonar') {
          bat 'mvn org.sonarsource.scanner.maven:sonar-maven-plugin:5.9.0.7382:sonar -Dsonar.projectKey=codegate-demo'
        }
      }
    }

    stage('Quality Gate') {
      steps {
        timeout(time: 5, unit: 'MINUTES') {
          waitForQualityGate abortPipeline: true
        }
      }
    }
  }
}
```

**What each part does:**

| Part | Purpose |
|---|---|
| `disableConcurrentBuilds()` | Prevents two builds running at the same time |
| `tools { maven 'maven3' }` | Uses the Maven installed in Jenkins Tools |
| `pollSCM('H/2 * * * *')` | Checks GitHub every 2 minutes for new commits |
| `bat` | Runs Windows commands (use `sh` if Jenkins runs on Linux/Docker) |
| `mvn clean verify` | Compiles, runs tests and creates the JaCoCo coverage report |
| `withSonarQubeEnv('sonar')` | Passes the SonarQube URL and token to Maven |
| `sonar-maven-plugin:…:sonar` | Sends the code to SonarQube for analysis |
| `waitForQualityGate abortPipeline: true` | Waits for SonarQube's result and fails the build if the gate fails |

> `pollSCM` is used instead of a GitHub webhook because GitHub (on the internet) cannot reach `localhost:8081`. On a public server, a GitHub webhook would trigger builds instantly.

---

## Step 5 — Create the Jenkins pipeline job

1. **Jenkins Dashboard → New Item**
2. Name: `codegate-demo` → select **Pipeline** → **OK**
3. In the **Pipeline** section:
   - Definition: **Pipeline script from SCM**
   - SCM: **Git**
   - Repository URL: `https://github.com/Mathanvmk/codegate-demo.git`
   - Credentials: none (public repo)
   - Branch Specifier: `*/main`
   - Script Path: `Jenkinsfile`
4. **Save**
5. Click **Build Now** → open the build → **Console Output**

The first build takes 3–5 minutes (Maven downloads dependencies). Later builds take about 1–1.5 minutes.

---

## Step 6 — Demo

### ✅ Passing build
With only the `add` method (fully tested), coverage is 100%. The console ends with:

```
Quality gate is 'OK'
Finished: SUCCESS
```

### ❌ Failing build
Replace `Calculator.java` with code that has untested methods:

```java
package com.demo;

public class Calculator {
    public int add(int a, int b) { return a + b; }
    public int multiply(int a, int b) { return a * b; }
    public int divide(int a, int b) { return a / b; }
    public int subtract(int a, int b) { return a - b; }
}
```

Commit and push. Within ~2 minutes Jenkins builds automatically. Coverage drops below 80%, and the console ends with:

```
Quality gate is 'ERROR'
Finished: FAILURE
```

The bad code is **blocked** and the SonarQube dashboard (`http://localhost:9000/dashboard?id=codegate-demo`) shows exactly why.

---

## Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| `docker: 'docker run' requires at least 1 argument` | Command split over two lines | Paste the `docker run` command as one line |
| Webhook: **Invalid URL** | SonarQube blocks local/private addresses | Run SonarQube with `-e SONAR_VALIDATEWEBHOOKS=false` |
| **SonarQube servers** section missing in Jenkins | Plugin not installed | Install **SonarQube Scanner** plugin |
| `No plugin found for prefix 'sonar'` | Maven does not know the short name | Use the full name `org.sonarsource.scanner.maven:sonar-maven-plugin:sonar` |
| `'sh' is not recognized` | Jenkins runs on Windows | Use `bat` instead of `sh` |
| Quality Gate stage waits until timeout | Webhook missing or wrong | Check the webhook URL uses Jenkins's port (`8081`) and `host.docker.internal` |
| Gate always passes on first run | Conditions only on New Code | Add conditions **On Overall Code** |
| "Bugs" metric not available | SonarQube runs in MQR mode | Use **Reliability Rating** / **Reliability Issues** |
| Token stopped working | SonarQube container was recreated | Generate a new token and update `sonar-token` in Jenkins |
| SonarQube keeps stopping | Not enough RAM | Close other apps; disable Kubernetes in Docker Desktop |

---

## Possible improvements

- **GitHub branch protection** so a failed Quality Gate blocks pull-request merges
- **GitHub webhook** (via a public Jenkins server or ngrok) for instant builds
- **Email/Slack notifications** when a build fails
- **PostgreSQL database** for SonarQube instead of the embedded test database
- More rules in the gate: security hotspots, duplication, maintainability rating
