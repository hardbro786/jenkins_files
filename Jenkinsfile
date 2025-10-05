@Library('maven-shared-lib') _

pipeline {
    agent any

    environment {
        MAVEN_CMD = 'mvn clean package'
        EMAIL_TO = 'modihardik19@gmail.com'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Maven Build & Notify') {
            steps {
                mavenBuildAndNotify(
                    to: EMAIL_TO,
                    mavenCommand: MAVEN_CMD
                )
            }
        }
    }

    post {
        failure {
            echo "❌ Build failed!"
        }
        success {
            echo "✅ Build succeeded!"
        }
    }
}
