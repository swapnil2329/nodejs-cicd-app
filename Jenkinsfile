pipeline {
  agent any

  environment {
    DOCKER_IMAGE = 'swapnil2329/nodejs-cicd-app'
    DOCKERHUB_CREDENTIALS = 'dockerhub-creds'
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Install Dependencies') {
      steps {
        sh 'npm install'
      }
    }

    stage('Run Tests') {
      steps {
        sh 'npm test'
      }
    }

    stage('Build Docker Image') {
      steps {
        sh "docker build -t $DOCKER_IMAGE ."
      }
    }

    stage('Push to DockerHub') {
      steps {
        withCredentials([usernamePassword(
          credentialsId: "${DOCKERHUB_CREDENTIALS}",
          usernameVariable: 'USERNAME',
          passwordVariable: 'PASSWORD'
        )]) {
          sh '''
             echo "$PASSWORD" | docker login -u "$USERNAME" --password-stdin
            docker push $DOCKER_IMAGE
          '''
        }
      }
    }

    stage('Simulated Deploy') {
      steps {
        sh 'echo "Simulating deployment..."'
        sh 'docker run -d -p 3000:3000 --name nodeapp $DOCKER_IMAGE || true'
      }
    }
  }

  post {
    success {
      echo "✅ Build Successful"
    }
    failure {
      echo "❌ Build Failed"
    }
  }
}
