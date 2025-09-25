pipeline {
    agent any
    stages {
        stage("Verify Tooling") {
            steps {
                sh '''
                    docker info
                    docker version
                '''
            }
        }
        stage("Clear Running Containers") {
            steps {
                script {
                    try {
                        sh 'docker rm -f $(docker ps -a -q)'
                    } catch (Exception e) {
                        echo 'No running container to clear up...'
                    }
                }
            }
        }
        stage('Install Composer Dependencies') {
            steps {
                sh '''
                    docker run --rm \
                        -u "$(id -u):$(id -g)" \
                        -v "$(pwd):/var/www/html" \
                        -w /var/www/html \
                        laravelsail/php83-composer:latest \
                        composer install --ignore-platform-reqs
                '''
            }
        }
        stage('Setup Laravel Sail') {
            steps {
                script {
                    sh 'cp .env.example .env'
                }
            }
        }
        stage('Start Sail') {
            steps {
                script {
                    // Start Sail services in detached mode
                    sh './vendor/bin/sail up -d'
                }
            }
        }
        stage('Install NPM Dependencies') {
            steps {
                script {
                    // Install and build npm dependencies
                    sh './vendor/bin/sail npm install'
                    sh './vendor/bin/sail npm run build'
                }
            }
        }
        stage('Laravel Setup') {
            steps {
                script {
                    // Generate application key
                    sh './vendor/bin/sail artisan key:generate'
                    
                    // Run database migrations
                    sh './vendor/bin/sail artisan migrate --force'
                    
                    // Clear caches
                    sh './vendor/bin/sail artisan config:clear'
                    sh './vendor/bin/sail artisan cache:clear'
                    sh './vendor/bin/sail artisan view:clear'
                }
            }
        }
        stage('Run Tests') {
            steps {
                script {
                    // Run PHPUnit tests
                    sh './vendor/bin/sail artisan test'
                }
            }
        }
    }
    post {
        always {
            // Clean up - stop Sail containers
            sh './vendor/bin/sail down'
            
            // Clean workspace
            cleanWs()
        }
        success {
            echo 'Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed!'
        }
    }
}