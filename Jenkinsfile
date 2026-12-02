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
            sh '''
            cd Frontend 
            docker build -t saranya751/frontend:latesh
            '''
        }
    }

    stage('build Backend '){
        steps{
            sh '''
            cd Backend
            docker build -t saranya751/backend:latesh 
            '''
        }
    }
    stage('Docker push'){
        steps{
            sh '''
            docker push saranya751/frontend:latesh
            docker push saranya751/backend:latesh
            '''
        }
    }
    stage('deploy kubernetes'){
        steps{
            sh '''
            kubectl apply -f k8s/
            '''
        }
    }
}






}
