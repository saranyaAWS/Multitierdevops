pipeline {
agent any 
stages {
    stage('github clone'){
        steps{
            git branch: 'main', credentialsId: 'github_project', url: 'https://github.com/saranyaAWS/Multitierdevops.git'
        }
    }
    stage('Build Frontend'){
        steps{
            sh 'docker build -t saranya751/frontend:latesh ./Frontend'
        }
    }

    stage('build Backend '){
        steps{
            sh 'docker build -t saranya751/backend:latesh ./Backend'
        }
    }
stage('Dockerhub login'){
  steps{
    withCredentials([
       usernamePassword(
          credentialsId: 'docker_cred',
          usernameVariable: 'DOCKER_USER',
          passwordVariable:  'DOCKER_PASSWORD'
)
]){
            sh '''
            echo "$DOCKER_PASSWORD" | docker login \
     -u "$DOCKER_USER" --password-stdin
            docker push saranya751/frontend:latesh
            docker push saranya751/backend:latesh
            '''
        }
    }
}
    stage('deploy kubernetes'){
        steps{
            sh '''
            export KUBECONFIG=/var/lib/jenkins/.kube/config
            export MINIKUBE_HOME=/var/lib/jenkins/.minikube
            kubectl apply -f k8s/
            '''
        }
    }
}






}
