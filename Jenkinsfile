pipeline {
    agent {
        label 'Jenkins-Agent'
    }

    environment {
        APP_NAME = 'register-app-pipeline'
        IMAGE_TAG = "${params.IMAGE_TAG}"
        GIT_REPO = 'https://github.com/omkar1993/gitops-register-app.git'
    }

    stages {

        stage('Cleanup Workspace') {
            steps {
                cleanWs()
            }
        }

        stage('Checkout from SCM') {
            steps {
                git branch: 'main',
                    credentialsId: 'register-app-pipeline',
                    url: "${GIT_REPO}"
            }
        }

        stage('Update Deployment Image Tag') {
            steps {
                sh '''
                    set -e

                    echo "Before updating deployment.yaml:"
                    cat deployment.yaml

                    sed -i "s|image: .*register-app-pipeline.*|image: omkar1993/register-app-pipeline:${IMAGE_TAG}|g" deployment.yaml

                    echo "After updating deployment.yaml:"
                    cat deployment.yaml
                '''
            }
        }

        stage('Push Changed Deployment File to Git') {
            steps {
                script {
                    sh '''
                        git config user.name "omkar.jerry"
                        git config user.email "omkar.jerry@gmail.com"

                        git add deployment.yaml

                        if ! git diff --cached --quiet; then
                            git commit -m "Updated Deployment Manifest - ${IMAGE_TAG}"
                        else
                            echo "No changes detected in deployment.yaml"
                        fi
                    '''

                    withCredentials([
                        gitUsernamePassword(
                            credentialsId: 'register-app-pipeline',
                            gitToolName: 'Default'
                        )
                    ]) {
                        sh '''
                            git push origin HEAD:main
                        '''
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'CD Pipeline completed successfully!'
        }

        failure {
            echo 'CD Pipeline failed. Please check the console output.'
        }

        always {
            echo 'GitOps CD pipeline execution completed.'
        }
    }
}
