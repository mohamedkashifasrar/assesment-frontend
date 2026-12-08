pipeline {
    agent any
    
    tools {
      nodejs 'assesment-frontend'
    }
    
     environment {
        AWS_DEFAULT_REGION = 'ap-northeast-2'
        S3_BUCKET = 'asrari-front-buck'
        CLOUDFRONT_DIST_ID= 'E1JJEEQ7FY2LA9'
        AWS_CREDENTIALS= credentials('aws-id')
        }
    
    stages {
 
        stage('Checkout') {
            steps {
                git branch: 'main',
                    credentialsId: 'git-creds',
                    url: 'https://github.com/mohamedkashifasrar/assesment-frontend.git'
            }
         }
  
         stage('Install') {
              steps { 
                      sh 'npm ci'
            }
         }
        
         stage('build') {
              steps {
                       sh 'npm run build'
                }
             }   
           
          stage('Sonarqube Analysis') {
            steps {
                script {
                    def scannerhome = tool name: 'sonarqube', type: 'hudson.plugins.sonar.SonarRunnerInstallation'
                    
                withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                    sh """
                            ${scannerhome}/bin/sonar-scanner \
                            -Dsonar.projectKey=assesment-frontend \
                            -Dsonar.sources=assesment-frontend \
                            -Dsonar.host.url=http://localhost:9000 \
                            -Dsonar.login=${SONAR_TOKEN}
                            """
                 }
             }
         }
      }   
      
           stage('Deploy S3 Bucket'){
              steps{
                  echo 'updating S3 Bucket'
                  sh ''' 
                  aws s3 sync assesment-frontend/dist/ \
                  s3://${S3_BUCKET}/ \
                  --delete \
                  --region ap-northeast-2
                  '''
                  echo 'Frontend Uploaded Successfully'
       }      
     }
        stage('Cloudfront Deployment'){
            steps{
                echo 'Deploying...'
                sh ''' 
                  aws cloudfront create-invalidation \
                  --distribution-id ${CLOUDFRONT_DIST_ID} \
                  --paths "/*"
                  '''
  
        }
     }
  }
}
