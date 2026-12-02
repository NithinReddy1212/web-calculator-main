pipeline {

    agent any

    tools {
        maven 'maven'
    }

    stages {

        stage("checkout-scm") {
            steps {
                git branch: 'main',
                    url: 'https://github.com/NithinReddy1212/web-calculator-main.git'
            }
        }

        stage("package") {
            steps {
                sh 'mvn clean package'
            }
        }

        stage("quality-analysis") {
            steps {
                withSonarQubeEnv(
                    installationName: 'sonar',
                    credentialsId: 'sonar-token'
                ) {
                    sh '''
                        mvn org.sonarsource.scanner.maven:sonar-maven-plugin:sonar
                    '''
                }
            }
        }
        stage("publish-to-nexus") {
    steps {
        withCredentials([usernamePassword(
            credentialsId: 'nexus',
            usernameVariable: 'NEXUS_USERNAME',
            passwordVariable: 'NEXUS_PASSWORD'
        )]) {
            sh '''
                mvn deploy -s settings.xml
            '''
        }
    }
}
            
        
    }
}
