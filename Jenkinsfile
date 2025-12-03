pipeline {
  agent { label 'ec2-agent' }

  stages {
    stage('Build') {
      steps {
        sh 'mvn clean package'
      }
    }

    stage('Upload') {
      steps {
        sh 'echo "Demo complete!"'
      }
    }
  }
}
