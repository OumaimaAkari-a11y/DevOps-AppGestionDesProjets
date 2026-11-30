pipeline {
    agent any
    tools { maven 'M2_HOME' }

    options { timeout(time: 45, unit: 'MINUTES') }

    environment {
        REGISTRY_USER = 'oumaimaakari'
        IMAGE_LOCAL   = 'backend-app:latest'
        IMAGE_REMOTE  = "${REGISTRY_USER}/backend-app:latest"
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

        stage('Déploiement Compose') {
            steps {
                sh '''
                    docker rm -f mysql backend-app mysql-db backend frontend || true
                    docker compose down || true
                    docker compose up -d --build
pipeline {
    agent any
    tools { maven 'M2_HOME' }

    options { timeout(time: 45, unit: 'MINUTES') }

    environment {
        REGISTRY_USER  = 'oumaimaakari'
        IMAGE_LOCAL    = 'backend-app:latest'
        IMAGE_REMOTE   = "${REGISTRY_USER}/backend-app:latest"
        NETWORK        = 'app-net'
        MYSQL_ROOT_PWD = 'root'
        MYSQL_DB       = 'test_db'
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
                sh 'docker build -t ${IMAGE_LOCAL} ./backend'
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'registry-creds',
                                                  usernameVariable: 'REG_USER',
                                                  passwordVariable: 'REG_PASS')]) {
                    sh '''
                        echo "$REG_PASS" | docker login -u "$REG_USER" --password-stdin
                        docker tag ${IMAGE_LOCAL} ${IMAGE_REMOTE}
                        docker push ${IMAGE_REMOTE}
                    '''
                }
            }
        }

        stage('Déploiement MySQL') {
            steps {
                sh '''
                    docker network create ${NETWORK} || true

                    if [ -z "$(docker ps -q -f name=^mysql$)" ]; then
                        docker rm -f mysql || true
                        docker run -d --name mysql \
                          --network ${NETWORK} \
                          -e MYSQL_ROOT_PASSWORD=${MYSQL_ROOT_PWD} \
                          -e MYSQL_DATABASE=${MYSQL_DB} \
                          -p 3306:3306 \
                          -v mysql_data:/var/lib/mysql \
                          mysql:8
                    fi

                    echo "Attente de MySQL..."
                    for i in $(seq 1 30); do
                        docker exec mysql mysqladmin ping -uroot -p${MYSQL_ROOT_PWD} --silent && break
                        sleep 3
                    done
                '''
            }
        }

        stage('Déploiement backend-app') {
            steps {
                sh '''
                    docker stop backend-app || true
                    docker rm backend-app || true

                    docker pull ${IMAGE_REMOTE}

                    docker run -d --name backend-app \
                      --network ${NETWORK} \
                      -p 8081:8080 \
                      -e SPRING_DATASOURCE_URL="jdbc:mysql://mysql:3306/${MYSQL_DB}?useSSL=false&allowPublicKeyRetrieval=true" \
                      -e SPRING_DATASOURCE_USERNAME=root \
                      -e SPRING_DATASOURCE_PASSWORD=${MYSQL_ROOT_PWD} \
                      ${IMAGE_REMOTE}
                '''
            }
        }

        stage('Vérification') {
            steps {
                sh '''
                    ok=0
                    for i in $(seq 1 30); do
                        if docker logs backend-app 2>&1 | grep -q "Started"; then ok=1; break; fi
                        sleep 5
                    done
                    docker ps
                    docker logs backend-app
                    if [ "$ok" != "1" ]; then
                        echo "Backend non démarré"
                        exit 1
                    fi
                '''
            }
        }
    }

    post {
        always  { sh 'docker logout || true' }
        success { echo 'Pipeline CD terminé avec succès' }
        failure { echo 'Échec du pipeline' }
    }
}
