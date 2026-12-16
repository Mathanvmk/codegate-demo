pipeline {
  agent any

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
         bat 'mvn org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -Dsonar.projectKey=codegate-demo'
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

    stage('Release') {
      steps {
        archiveArtifacts artifacts: 'target/*.jar'
        echo 'Quality gate passed - release artifact created.'
      }
    }
  }
}
