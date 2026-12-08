pipeline {
  agent any

  stages {
    stage('Show files') {
      steps {
        bat 'dir'
      }
    }

    stage('Build') {
      steps {
        echo 'Building the project...Vijay'
      }
    }

    stage('Done') {
      steps {
        echo "Build #${env.BUILD_NUMBER} finished successfully..Vijay"
      }
    }
  }
}