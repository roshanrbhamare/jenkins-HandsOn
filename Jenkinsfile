pipeline {
    agent any
    stages {
        stage('Clone') {
            steps {
                git branch: 'main', url: 'https://github.com/roshanrbhamare/jenkins-HandsOn.git'
            }
        }
        stage('Build') {
            steps {
                sh 'docker build -t roshaniits/two-tier-project:latest .'
            }
        }
        stage('Push') {
    steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub',
                usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
            sh '''
                echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin
                docker push roshaniits/two-tier-project:latest
                docker logout
            '''
        }
    }
}
        stage('Deploy') {
            steps {
                sh 'docker compose down'
                sh 'docker compose up -d'
            }
        }
    }
}
