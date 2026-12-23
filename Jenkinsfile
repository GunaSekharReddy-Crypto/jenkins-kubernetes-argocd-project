
pipeline {
    agent any

    environment {
        AWS_REGION = 'us-east-1'
        ECR_REGISTRY = '006635110692.dkr.ecr.us-east-1.amazonaws.com'
        ECR_REPOSITORY = 'jenkins-cicd-project'
        GITOPS_REPO = 'https://github.com/GunaSekharReddy-Crypto/jenkins-project5-gitops.git'
    }

    stages {

        stage('Checkout Application') {
            steps {
                checkout scm
                script {
                    env.IMAGE_TAG = "${env.BUILD_NUMBER}-${env.GIT_COMMIT.take(7)}"
                    env.IMAGE_URI = "${env.ECR_REGISTRY}/${env.ECR_REPOSITORY}:${env.IMAGE_TAG}"
                }
            }
        }

        stage('Build and Test') {
            steps {
                dir('application') {
                    sh 'mvn clean package'
                }
            }
            post {
                always {
                    junit testResults: 'application/target/surefire-reports/*.xml',
                          allowEmptyResults: true
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t "$IMAGE_URI" application'
            }
        }

        stage('Push Image to ECR') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'aws-ecr-credentials',
                        usernameVariable: 'AWS_ACCESS_KEY_ID',
                        passwordVariable: 'AWS_SECRET_ACCESS_KEY'
                    )
                ]) {
                    sh '''
                        export AWS_DEFAULT_REGION="$AWS_REGION"

                        aws sts get-caller-identity

                        aws ecr get-login-password --region "$AWS_REGION" |
                        docker login --username AWS --password-stdin "$ECR_REGISTRY"

                        docker push "$IMAGE_URI"
                    '''
                }
            }
        }

        stage('Load Image into Kind') {
            steps {
                sh 'kind load docker-image "$IMAGE_URI" --name project5'
            }
        }

        stage('Update GitOps Repository') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'github-gitops-credentials',
                        usernameVariable: 'GIT_USERNAME',
                        passwordVariable: 'GIT_PASSWORD'
                    )
                ]) {
                    sh '''
                        cat > "$WORKSPACE/git-askpass.sh" <<'EOF'
#!/bin/sh
case "$1" in
    *Username*) printf '%s\\n' "$GIT_USERNAME" ;;
    *Password*) printf '%s\\n' "$GIT_PASSWORD" ;;
esac
EOF
                        chmod 700 "$WORKSPACE/git-askpass.sh"

                        export GIT_ASKPASS="$WORKSPACE/git-askpass.sh"
                        export GIT_TERMINAL_PROMPT=0

                        git clone "$GITOPS_REPO" gitops

                        cd gitops

                        sed -i "s/^  tag: .*/  tag: \\"${IMAGE_TAG}\\"/" values.yaml

                        git config user.name "Jenkins"
                        git config user.email "jenkins@example.com"

                        git add values.yaml
                        git commit -m "Update application image to ${IMAGE_TAG}"
                        git push origin main

                        rm -f "$WORKSPACE/git-askpass.sh"
                    '''
                }
            }
        }

        stage('Verify Kubernetes Deployment') {
            steps {
                sh '''
                    kubectl rollout status deployment/java-app-gitops \
                    -n java-app-gitops --timeout=240s

                    kubectl get pods -n java-app-gitops
                '''
            }
        }
    }

    post {
        success {
            echo 'Project 5 CI/CD and GitOps pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed. Check the stage logs to identify the issue.'
        }
    }
}
