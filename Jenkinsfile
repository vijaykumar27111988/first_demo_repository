pipeline {
  agent any

 environment {
    IMAGE     = "first-demo:${env.BUILD_NUMBER}"
    CONTAINER = "first-demo"
    PORT      = "4400"
  }

stages {
    stage('Docker build') {
      steps {
        bat 'docker build -t %IMAGE% .'
      }
    }

 stage('Stop old container') {
      steps {
        bat 'docker rm -f %CONTAINER% || exit 0'
      }
    }

stage('Run new container') {
      steps {
        bat 'docker run -d --name %CONTAINER% -p %PORT%:80 %IMAGE%'
      }
    }

  stage('Smoke test') {
      steps {
        bat 'ping -n 4 127.0.0.1 > nul'
        bat 'curl -f http://localhost:%PORT%'
      }
    }
  }
 
 post {
    success { echo "Site is live at http://localhost:${env.PORT}" }
    failure { echo "Build failed - check the Console Output above" }
  }
 
  
}