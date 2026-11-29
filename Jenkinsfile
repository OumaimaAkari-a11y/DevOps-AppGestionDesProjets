pipeline {
    agent any
    tools { maven 'M2_HOME' }

    options { timeout(time: 45, unit: 'MINUTES') }

    environment {
        REGISTRY_USER = 'TON_USER_DOCKERHUB'
        IMAGE_LOCAL   = 'backend-app:latest'
        IMAGE_REMOTE  = "${REGISTRY_USER}/backend-app:latest"
        NETWORK       = 'devops-net'
    }

    stages {
        stage('Checkout Git') {
            steps { checkout scm }
        }

        stage('Build & Test Maven') {
            steps {
                dir('backend') {
                    sh 'mvn clean package -DskipTests'
                }
            }
        }

        stage('Docker Build') {
            steps {
                sh "docker build -t ${IMAGE_LOCAL} ./backend"
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'registry-creds',
                                                  usernameVariable: 'REG_USER',
                                                  passwordVariable: 'REG_PASS')]) {
                    sh 'echo "$REG_PASS" | docker login -u "$REG_USER" --password-stdin'
                    sh "docker tag ${IMAGE_LOCAL} ${IMAGE_REMOTE}"
                    sh "docker push ${IMAGE_REMOTE}"
                    sh 'docker logout'
                }
            }
        }

        stage('Déploiement MySQL') {
            steps {
                sh '''
                    docker network create devops-net || true
                    docker rm -f mysql || true
                    docker run -d --name mysql --network devops-net \
                      -e MYSQL_ROOT_PASSWORD=root \
                      -e MYSQL_DATABASE=test_db \
                      -v mysql-data:/var/lib/mysql \
                      -p 3306:3306 mysql:8.0
                '''
                sh '''
                    for i in $(seq 1 90); do
                      if docker exec mysql mysqladmin ping -h 127.0.0.1 -uroot -proot --silent; then
                        echo "MySQL prêt"; exit 0
                      fi
                      echo "Attente de MySQL ($i/90)..."; sleep 10
                    done
                    echo "MySQL n'a pas démarré"; exit 1
                '''
            }
        }

        stage('Déploiement backend-app') {
            steps {
                sh 'docker stop backend-app || true'
                sh 'docker rm backend-app || true'
                sh "docker pull ${IMAGE_REMOTE}"
                sh """
                    docker run -d --name backend-app --network ${NETWORK} \
                      -p 8089:8080 \
                      -e SPRING_DATASOURCE_URL='jdbc:mysql://mysql:3306/test_db?createDatabaseIfNotExist=true&useSSL=false&allowPublicKeyRetrieval=true' \
                      -e SPRING_DATASOURCE_USERNAME=root \
                      -e SPRING_DATASOURCE_PASSWORD=root \
                      ${IMAGE_REMOTE}
                """
            }
        }

        stage('Vérification') {
            steps {
                sh 'docker ps'
                sh '''
                    for i in $(seq 1 18); do
                      docker logs backend-app 2>&1 | grep -q "Started" && break
                      sleep 5
                    done
                '''
                sh 'docker logs backend-app'
            }
        }
    }

    post {
        success { echo 'Pipeline CD terminé avec succès' }
        failure { echo 'Échec du pipeline' }
    }
}
