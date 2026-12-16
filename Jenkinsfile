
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
                    -t ${DOCKERHUB_NAMESPACE}/${DOCKERHUB_REPOSITORY}:jar-1 .
                '''
            }
        }

        stage('Build WAR Docker Image') {
            steps {
                sh '''
                    docker build \
                    -f Dockerfile.war \
                    -t ${DOCKERHUB_NAMESPACE}/${DOCKERHUB_REPOSITORY}:war-1 .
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
                    docker push ${DOCKERHUB_NAMESPACE}/${DOCKERHUB_REPOSITORY}:jar-1
                    docker push ${DOCKERHUB_NAMESPACE}/${DOCKERHUB_REPOSITORY}:war-1
                '''
            }
        }

        stage('Verify Docker Images') {
            steps {
                sh 'docker image ls'
            }
        }
    }

    post {
        always {
            sh 'docker logout || true'
        }

        success {
            echo 'SUCCESS: Both applications built and pushed to Docker Hub.'
        }

        failure {
            echo 'FAILURE: Check the Jenkins console output.'
        }
    }
}
