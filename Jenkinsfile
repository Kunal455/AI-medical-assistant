
pipeline {
    agent any

    tools {
        nodejs 'NodeJS20'
    }

    environment {
        NODE_API_URL         = 'http://host.docker.internal:5000'
        PYTHON_API_URL       = 'http://host.docker.internal:8001'
        COMPOSE_PROJECT_NAME = 'medassist-ci'

        FRONTEND_CONTAINER_NAME = 'medassist-ci-frontend'
        NODE_CONTAINER_NAME     = 'medassist-ci-node-backend'
        PYTHON_CONTAINER_NAME   = 'medassist-ci-python-backend'

        CI = 'true'
    }

    stages {

        // Stage 1: Checkout source code
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        // Stage 2: Install frontend dependencies
        stage('Frontend Dependencies') {
            steps {
                dir('frontend') {
                    sh 'npm install'
                }
            }
        }

        // Stage 3: Install Node backend dependencies
        stage('Node Backend Dependencies') {
            steps {
                dir('node-backend') {
                    sh 'npm install'
                }
            }
        }

        // Stage 4: Verify Python availability
        stage('Python Backend') {
            steps {
                dir('backend') {
                    sh 'python3 --version'
                }
            }
        }

        // Stage 5: Create environment files from Jenkins credentials
        stage('Create CI Environment') {
            environment {
                MONGO_URI      = credentials('MONGO_URI')
                JWT_SECRET     = credentials('JWT_SECRET')
                GEMINI_API_KEY = credentials('GEMINI_API_KEY')
            }
            steps {
                sh '''
                    set +x

                    printf '%s\\n' \
                      "MONGO_URI=${MONGO_URI}" \
                      "JWT_SECRET=${JWT_SECRET}" \
                      "GEMINI_API_KEY=${GEMINI_API_KEY}" \
                      "PORT=5000" \
                      "PYTHON_BACKEND_URL=http://python-backend:8000" \
                      > node-backend/.env

                    printf '%s\\n' \
                      "GEMINI_API_KEY=${GEMINI_API_KEY}" \
                      > backend/.env

                    echo "Environment files created."
                '''
            }
        }

        // Stage 6: Build Docker images
        stage('Build Docker Images') {
            steps {
                sh 'docker compose build --no-cache'
            }
        }

        // Stage 7: Start backend services
        stage('Start Services') {
            steps {
                sh 'docker compose up -d node-backend python-backend'
            }
        }

        // Stage 8: Wait for APIs to become available
        stage('Wait for Services') {
            steps {
                sh '''
                    echo "Waiting for Node API..."

                    for i in $(seq 1 30); do
                        STATUS=$(curl -s -o /dev/null -w "%{http_code}" \
                          "$NODE_API_URL/api/v1/user/profile" || true)

                        if [ "$STATUS" = "401" ]; then
                            echo "Node API is ready."
                            break
                        fi

                        echo "Node API attempt $i/30: $STATUS"
                        sleep 2
                    done

                    if [ "$STATUS" != "401" ]; then
                        echo "Node API did not become ready."
                        exit 1
                    fi

                    echo "Waiting for Python FastAPI..."

                    for i in $(seq 1 30); do
                        STATUS=$(curl -s -o /dev/null -w "%{http_code}" \
                          "$PYTHON_API_URL/" || true)

                        if [ "$STATUS" = "200" ]; then
                            echo "Python API is ready."
                            break
                        fi

                        echo "Python API attempt $i/30: $STATUS"
                        sleep 2
                    done

                    if [ "$STATUS" != "200" ]; then
                        echo "Python API did not become ready."
                        exit 1
                    fi
                '''
            }
        }

        // Stage 9: Install Playwright
        stage('Install Playwright') {
            steps {
                dir('e2e-tests') {
                    sh 'npm install'
                    sh 'npx playwright install chromium'
                }
            }
        }

        // Stage 10: Run automated tests
        stage('Playwright Tests') {
            steps {
                dir('e2e-tests') {
                    sh 'npx playwright test --reporter=list,html'
                }
            }
            post {
                always {
                    archiveArtifacts(
                        artifacts: 'e2e-tests/playwright-report/**',
                        allowEmptyArchive: true
                    )
                }
                success {
                    echo 'Playwright tests PASSED.'
                }
                failure {
                    echo 'Playwright tests FAILED. Deployment stopped.'
                }
            }
        }

        // Stage 11: Deploy application
        stage('Deploy') {
            steps {
                sh 'docker compose up -d'
                echo 'MedAssist deployment completed.'
            }
        }
    }

    post {
        always {
            sh 'docker compose ps || true'
        }

        failure {
            echo 'Pipeline FAILED.'
            sh 'docker compose down || true'
        }

        success {
            echo 'Pipeline SUCCEEDED. MedAssist is running.'
        }
    }
}
