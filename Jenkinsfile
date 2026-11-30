pipeline {
  agent any

  parameters {
    string(name: 'IMAGE_TAG', defaultValue: 'latest', description: 'Tag des images Docker Hub a deployer')
  }

  environment {
    DOCKERHUB_USER = 'emnatouzri'
    TAG = "${params.IMAGE_TAG ?: 'latest'}"
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Verifier le cluster') {
      steps {
        withCredentials([file(credentialsId: 'kubeconfig', variable: 'KUBECONFIG')]) {
          sh 'kubectl get nodes'
        }
      }
    }

    stage('Deployer sur Kubernetes') {
      steps {
        withCredentials([file(credentialsId: 'kubeconfig', variable: 'KUBECONFIG')]) {
          sh '''
            echo "Deploiement avec le tag: $TAG"
            kubectl apply -f k8s/00-config.yaml
            kubectl apply -f k8s/01-mysql.yaml
            sed "s|image: emnatouzri/spring:v1|image: $DOCKERHUB_USER/spring:$TAG|" k8s/02-backend.yaml | kubectl apply -f -
            sed "s|image: emnatouzri/angular:v1|image: $DOCKERHUB_USER/angular:$TAG|" k8s/03-frontend.yaml | kubectl apply -f -
            kubectl apply -f k8s/04-ingress.yaml
            if [ "$TAG" = "latest" ]; then
              kubectl rollout restart deployment/spring-boot-app deployment/angular-app
            fi
          '''
        }
      }
    }

    stage('Verifier le deploiement') {
      steps {
        withCredentials([file(credentialsId: 'kubeconfig', variable: 'KUBECONFIG')]) {
          sh '''
            kubectl rollout status deployment/mysql --timeout=180s
            kubectl rollout status deployment/spring-boot-app --timeout=180s
            kubectl rollout status deployment/angular-app --timeout=180s
            kubectl get pods
          '''
        }
      }
    }
  }
}
