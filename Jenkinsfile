pipeline {
      agent any

      stages {

          stage('Checkout') {
              steps {
                  echo "Code checked out from GitHub"
              }
          }

          stage('Build Image') {
              steps {
                  sh 'docker build -t static-website .'
                  echo "Docker image built successfully"
              }
          }

          stage('Test') {
              steps {
                  sh '''
                      docker run -d --name test-web -p 8082:80 static-website
                      sleep 3
                      STATUS=$(curl -s -o /dev/null -w "%{http_code}" http://localhost:8082)
                      echo "Test HTTP Status: $STATUS"
                      docker rm -f test-web
                      [ "$STATUS" = "200" ] || exit 1
                  '''
              }
          }

          stage('Deploy') {
              steps {
                  sh '''
                      docker rm -f web || true
                      docker run -d --name web -p 80:80 static-website
                      echo "Container deployed on port 80"
                  '''
              }
          }

          stage('Verify') {
              steps {
                  sh '''
                      sleep 2
                      STATUS=$(curl -s -o /dev/null -w "%{http_code}" http://localhost:80)
                      echo "Live site HTTP Status: $STATUS"
                      [ "$STATUS" = "200" ] || exit 1
                  '''
              }
          }
      }

      post {
          success {
              echo "SUCCESS — Site is live at http://3.110.115.209:80"
          }
          failure {
              echo "FAILED — Check Console Output for errors"
              sh 'docker rm -f test-web || true'
          }
      }
  }
