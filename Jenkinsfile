pipeline {
    agent any
    environment {
        IMAGE = 'fareszakraoui/studentmang-app'
        TAG   = '1.0.0'
    }
    stages {
        stage('Build Maven') {
            steps {
                dir('backend') {
                    sh 'mvn clean package -DskipTests'
                }
            }
        }
        stage('Création image Docker') {
            steps {
                dir('backend') {
                    sh 'docker build -t $IMAGE:$TAG .'
                }
            }
        }
        stage('Push Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS')]) {
                    sh 'echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin'
                    sh 'docker push $IMAGE:$TAG'
                }
            }
        }
    }
}
