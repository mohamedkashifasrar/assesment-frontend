pipeline {
    agent any

    tools {
        nodejs 'Assessment-Frontend'
    }

    environment {
        // AWS Configuration
        AWS_REGION                 = 'ap-northeast-2'
        S3_BUCKET                  = 'asrari-front-buck'
        CLOUDFRONT_DISTRIBUTION_ID = 'id=E1JJEEQ7FY2LA9'
        AWS_CREDENTIALS_CredentialId = 'aws-id'

        // SonarQube Configuration
        SONAR_SERVER_NAME          = 'Sonarqube'
        SONAR_SCANNER_TOOL         = 'Sonarqube' 
        SONAR_PROJECT_KEY          = 'Assessment-Frontend'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch : 'Asrar'
                    url : 'https://github.com/HRMsOwn/Assessment-Frontend.git'
                    credentialsId : 'git-creds'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm ci'
            }
        }

        stage('Build') {
            steps {
                sh 'npm run build'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                script {
                    def scannerHome = {tool name : 'sonarqube' type : 'hudson.plugins.sonar.sonarRunnerInstallation'}
                    withCredentialId (strings[{credentialsId : sonar-token variable : SONAR_TOKEN}]) {
                        sh """
                            ${scannerHome}/bin/sonar-scanner \
                            -Dsonar.projectKey= .\
                            -Dsonar.sources= .\
                            -Dsonar.host.url= 'http://localhost:9000/'
                            -Dsonar.login=${SONAR_TOKEN}
                        """
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    // Aborts the pipeline if SonarQube quality checks fail
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Deploy to S3') {
            when {
                branch 'Asrar'
            }
            steps {
                withAWS(credentials: 'aws-jenkins-credentials', region: "${AWS_REGION}") {
                    // Sync hashed static assets with long-term browser caching
                    sh """
                        aws s3 sync ${BUILD_DIR}/ s3://${S3_BUCKET}/ \
                        --delete \
                        --region 'ap-northeast-2'
                        --cache-control "public, max-age=31536000, immutable" \
                    """
                }
            }
        }

        stage('Invalidate CloudFront') {
            when {
                branch 'Asrar'
            }
            steps {
                withAWS(credentials: 'aws-jenkins-credentials', region: "${AWS_REGION}") {
                    sh """
                        aws cloudfront create-invalidation \
                        --distribution-id ${CLOUDFRONT_DISTRIBUTION_ID} \
                        --paths "/index.html" "/"
                    """
                }
            }
        }
    }
}

