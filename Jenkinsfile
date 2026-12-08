pipeline {
    agent any
    tools { maven 'M2_HOME' }

    options { timeout(time: 30, unit: 'MINUTES') }

    stages {
        stage('Checkout Git') {
            steps { checkout scm }
        }

        stage('Build Maven') {
            steps {
                dir('backend') {
                    sh 'mvn clean package -DskipTests'
                }
            }
        }

        // ===== NOUVEAU STAGE : déploiement avec docker-compose =====
        stage('Deploy Docker Compose') {
            steps {
                sh '''
                    # docker-compose (v1) ou docker compose (v2)
                    if command -v docker-compose >/dev/null 2>&1; then DC="docker-compose"; else DC="docker compose"; fi

                    # nettoyage d'un éventuel ancien déploiement
                    $DC down || true
                    docker rm -f backend mysql-db || true

                    # déploiement de la base + du backend
                    $DC up -d --build db backend
                    $DC ps
                '''
            }
        }

        stage('Verify Deployment (logs)') {
            steps {
                sh '''
                    ok=0
                    for i in $(seq 1 30); do
                        if docker logs backend 2>&1 | grep -q "Started BackendApplication"; then ok=1; break; fi
                        sleep 5
                    done
                    docker ps
                    echo "===== docker logs backend ====="
                    docker logs --tail 60 backend
                    if [ "$ok" != "1" ]; then
                        echo "Backend non démarré"
                        exit 1
                    fi
                '''
            }
        }

        stage('Test Endpoint') {
            steps {
                sh '''
                    # appel depuis l'intérieur du conteneur (fonctionne même si Jenkins est lui-même dans Docker)
                    RESP=$(docker exec backend wget -qO- http://localhost:8080/entreprise/all)
                    echo "Réponse /entreprise/all : $RESP"
                    echo "$RESP" | grep -q '^[[]'
                '''
            }
        }
    }

    post {
        success { echo 'Déploiement réussi : http://<ip-serveur>:8089/entreprise/all' }
        failure {
            echo 'Échec du déploiement'
            sh 'docker logs --tail 100 backend || true'
        }
    }
}
