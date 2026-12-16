pipeline {
    agent {
        label 'java-slave'
    }

    options {
        skipDefaultCheckout(true)
    }

    environment {
        DOCKERHUB_NAMESPACE = 'pulkitsrivastava1521'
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
                    echo "===== HOSTNAME ====="
                    hostname
                    echo "===== JAVA ====="
                    java -version
                    echo "===== MAVEN ====="
                    mvn -version
                    echo "===== DOCKER ====="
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
                    -t ${DOCKERHUB_NAMESPACE}/pulkit-service1:latest .
                '''
            }
        }

        stage('Build WAR Docker Image') {
            steps {
                sh '''
                    docker build \
                    -f Dockerfile.war \
                    -t ${DOCKERHUB_NAMESPACE}/pulkit-project1:latest .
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
        success {
            echo 'SUCCESS: Both applications built and Docker images created.'
        }

        failure {
            echo 'FAILURE: Check the Jenkins console output.'
        }
    }
}
