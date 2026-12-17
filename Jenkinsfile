pipeline {
  agent { label 'built-in' }

  environment {
    IMAGE_NAME = "riyacn/github-profile-summarizer"
    IMAGE_TAG = "v${env.BUILD_NUMBER}"
    MAX_REPOS = "50"
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Build (Node)') {
      steps {
        sh 'npm install'
        sh 'npm run build'
      }
    }

    stage('Docker Build') {
      steps {
        withCredentials([string(
          credentialsId: 'github-secret-token',
          variable: 'GITHUB_TOKEN_VALUE'
        )]) {
          sh '''
            docker build \
              --build-arg VITE_GITHUB_TOKEN="$GITHUB_TOKEN_VALUE" \
              --build-arg VITE_MAX_REPOS="$MAX_REPOS" \
              -t "$IMAGE_NAME:$IMAGE_TAG" .
          '''
        }
      }
    }

    stage('Docker Login & Push') {
      steps {
        withCredentials([usernamePassword(
          credentialsId: 'DockerHub',
          usernameVariable: 'DOCKER_USER',
          passwordVariable: 'DOCKER_PASS'
        )]) {
          sh '''
            echo "$DOCKER_PASS" | docker login \
              -u "$DOCKER_USER" --password-stdin
          '''
        }

        sh 'docker push $IMAGE_NAME:$IMAGE_TAG'
        sh 'docker tag $IMAGE_NAME:$IMAGE_TAG $IMAGE_NAME:latest'
        sh 'docker push $IMAGE_NAME:latest'
      }
    }

    stage('Deploy image') {
      steps {
        sh 'docker run -d -p 8081:80 $IMAGE_NAME:$IMAGE_TAG'
      }
    }
  }

  post {
    success {
      echo "✅ Image successfully built and pushed: ${IMAGE_NAME}:${IMAGE_TAG}"
    }
    failure {
      echo "❌ Pipeline failed. Check the console output."
    }
  }
}
