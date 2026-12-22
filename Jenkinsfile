
pipeline {
    agent {
        label 'java-slave'
    }

    options {
        skipDefaultCheckout(true)
    }

    environment {
        DOCKERHUB_NAMESPACE = 'pulkitsrivastava1521'
        DOCKERHUB_REPOSITORY = 'pl-java-web-app'
        DOCKERHUB_CREDENTIALS = credentials('dockerloginid')
    }

    stages {

        stage('SCM Checkout') {
            steps {
                echo 'Checking out source code from GitHub'
                git branch: 'master',
                    url: 'https://github.com/Pulkit1521/java-webapp-project.git'
            }
        }

        stage('Check Environment') {
            steps {
                sh '''
                    hostname
                    java -version
                    mvn -version
                    docker --version
                    kubectl version --client
                '''
            }
        }

        stage('Build JAR') {
            steps {
                sh 'mvn -B clean package'
                sh 'ls -lh target/pulkit_service1.jar'
            }
        }

        stage('Build WAR') {
            steps {
                sh 'mvn -B -f pom-war.xml package'
                sh 'ls -lh target/pulkit_project1.war'
            }
        }

        stage('Archive Artifacts') {
            steps {
                archiveArtifacts(
                    artifacts: 'target/pulkit_service1.jar,target/pulkit_project1.war',
                    fingerprint: true
                )
            }
        }

        stage('Build JAR Docker Image') {
            steps {
                sh '''
                    docker build \
                    -f Dockerfile.jar \
                    -t ${DOCKERHUB_NAMESPACE}/${DOCKERHUB_REPOSITORY}:jar-${BUILD_NUMBER} \
                    -t ${DOCKERHUB_NAMESPACE}/${DOCKERHUB_REPOSITORY}:jar-latest .
                '''
            }
        }

        stage('Build WAR Docker Image') {
            steps {
                sh '''
                    docker build \
                    -f Dockerfile.war \
                    -t ${DOCKERHUB_NAMESPACE}/${DOCKERHUB_REPOSITORY}:war-${BUILD_NUMBER} \
                    -t ${DOCKERHUB_NAMESPACE}/${DOCKERHUB_REPOSITORY}:war-latest .
                '''
            }
        }

        stage('Login to Docker Hub') {
            steps {
                sh '''
                    echo "$DOCKERHUB_CREDENTIALS_PSW" | docker login \
                    --username "$DOCKERHUB_CREDENTIALS_USR" \
                    --password-stdin
                '''
            }
        }

        stage('Push Images to Docker Hub') {
            steps {
                sh '''
                    docker push ${DOCKERHUB_NAMESPACE}/${DOCKERHUB_REPOSITORY}:jar-${BUILD_NUMBER}
                    docker push ${DOCKERHUB_NAMESPACE}/${DOCKERHUB_REPOSITORY}:jar-latest

                    docker push ${DOCKERHUB_NAMESPACE}/${DOCKERHUB_REPOSITORY}:war-${BUILD_NUMBER}
                    docker push ${DOCKERHUB_NAMESPACE}/${DOCKERHUB_REPOSITORY}:war-latest
                '''
            }
        }

        stage('Verify Docker Images') {
            steps {
                sh 'docker image ls'
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                withEnv(['KUBECONFIG=/home/devopsadmin/jenkins-kubeconfig']) {
                    sh '''
                        echo "Checking Kubernetes permissions"

                        kubectl auth can-i patch deployments -n pulkit-apps

                        echo "Updating JAR deployment"

                        kubectl set image deployment/pulkit-jar-deployment \
                        pulkit-jar-container=${DOCKERHUB_NAMESPACE}/${DOCKERHUB_REPOSITORY}:jar-${BUILD_NUMBER} \
                        -n pulkit-apps

                        echo "Updating WAR deployment"

                        kubectl set image deployment/pulkit-war-deployment \
                        pulkit-war-container=${DOCKERHUB_NAMESPACE}/${DOCKERHUB_REPOSITORY}:war-${BUILD_NUMBER} \
                        -n pulkit-apps

                        echo "Waiting for JAR rollout"

                        kubectl rollout status deployment/pulkit-jar-deployment \
                        -n pulkit-apps --timeout=180s

                        echo "Waiting for WAR rollout"

                        kubectl rollout status deployment/pulkit-war-deployment \
                        -n pulkit-apps --timeout=180s

                        echo "Final deployment status"

                        kubectl get deployments -n pulkit-apps
                        kubectl get pods -n pulkit-apps -o wide
                    '''
                }
            }
        }
    }

    post {
        always {
            sh 'docker logout || true'
        }

        success {
            echo 'SUCCESS: JAR and WAR built, pushed and deployed to Kubernetes.'
        }

        failure {
            echo 'FAILURE: Check the Jenkins console output.'
        }
    }
}
