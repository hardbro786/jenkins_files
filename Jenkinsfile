@Library('maven-shared-lib') _

pipeline {
    agent any

    environment {
        MAVEN_CMD = 'clean package'
        EMAIL_TO = 'modihardik19@gmail.com'
    }

    stages {
        stage('Checkout Maven Project') {
            steps {
                git(
                    url: 'https://github.com/hardbro786/jenkins_files.git',
                    branch: 'main'
                )
            }
        }

        stage('Detect Maven Project') {
            steps {
                script {
                    // Find the directory containing pom.xml
                    pomDir = sh(
                        script: "find . -name 'pom.xml' -exec dirname {} \\; | head -n 1",
                        returnStdout: true
                    ).trim()

                    if (!pomDir) {
                        error "❌ No pom.xml found in workspace!"
                    } else {
                        echo "📁 Maven project detected at: ${pomDir}"
                    }
                }
            }
        }

        stage('Maven Build & Notify') {
            steps {
                dir("${pomDir}") {
                    mavenBuildAndNotify(
                        to: EMAIL_TO,
                        mavenCommand: MAVEN_CMD,
                        repo: env.GIT_URL
                    )
                }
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
