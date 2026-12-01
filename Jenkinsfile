pipeline {
  agent any
  stages {
    stage('checkout') {
       steps {
       git branch: 'main',
         url: "https://github.com/Ramya-Padala/static-website-cicd.git"
    }
  }
      stage('Build') {
    steps {
        echo 'building docker image'
        sh 'docker build -t httpd:latest .'
      }
      }
    stage('Stop Old Container') {
            steps {
                echo 'Removing previous container...'
                sh 'docker rm -f ${CONTAINER} || true'
            }
        }
      stage('Deploy') {
            steps {
              echo 'Deploy Apache Application'
              sh 'docker run -d --name apache-website -p 8090:80 httpd:latest'
      }
    } 
    stage('Deploy with Docker Compose') {
    steps {
        sh '''
            docker compose config
            docker compose up -d --build
            docker compose ps
        '''
    }
}
  }
}
