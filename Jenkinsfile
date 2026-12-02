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
            sh '
           
            docker build -t saranya751/backend:latesh ./Backend
            '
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
