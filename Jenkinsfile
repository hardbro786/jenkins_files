@Library('maven-shared-lib') _

pipeline {
    agent any

    stages {
        stage('Maven Build & Notify') {
            steps {
                script {
                    mavenBuildAndNotify(
                        repoUrl: 'https://github.com/opstree/spring3hibernate.git',
                        branch: 'master',
                        mvnCommand: 'clean package',
                        recipient: 'modihardik19@gmail.com'
                    )
                }
            }
        }
    }
}
