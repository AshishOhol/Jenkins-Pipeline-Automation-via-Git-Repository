pipeline {
  agent any
  stages {
    stage('Pull Image') {
      steps {
        sh 'docker pull ubuntu'
      }
    }
    stage('Run Container') {
      steps {
        sh 'docker run --rm ubuntu echo "Hello from Ubuntu container!"'
      }
    }
  }
}
