pipeline {
    agent any 
    stages {
        stage('checkout'){
            steps{
                git branch: 'main', url: 'https://github.com/GHULAMMUSTAFA-DEV-tech/pipeline-test.git'
            }
        }
          stage('Build'){
            steps{
                sh 'docker build -t myjob .'
                
            }
        }
         stage('container stop'){
            steps{
                sh 'docker stop myjob || true'
                sh 'docker rm -f myjob || true'
            }
        }
          stage('container Run'){
            steps{
                sh ''' docker run -d \
                --name myjob \
                -p 8081:80 myjob
                '''
            }
        }
          stage('alrt '){
            steps{
                echo 'success full deploy'
            }
        }
    }
}