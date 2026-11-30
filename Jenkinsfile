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
                '''
            }
        }

        stage('Vérification') {
            steps {
                sh 'docker compose ps'
                sh '''
                    ok=0
                    for i in $(seq 1 30); do
                      if docker logs backend 2>&1 | grep -q "Started"; then ok=1; break; fi
                      sleep 5
                    done
                    if [ "$ok" != "1" ]; then
                      echo "Backend non démarré"
                      docker logs backend
                      exit 1
                    fi
                    curl -s -o /dev/null -w "Frontend HTTP %{http_code}\\n" http://localhost:4200/
                '''
            }
        }
    }

    post {
        success { echo 'Pipeline CD terminé avec succès' }
        failure { echo 'Échec du pipeline' }
    }
}
