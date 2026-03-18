pipeline {
    agent any
    
    stages {
        stage('Checkout') {
            steps {
                // Apna Git repository URL daalein
                git url: 'https://github.com/mohsinirshad67/tumhara-repo-name.git', 
                    branch: 'main'
            }
        }
        
        stage('Build') {
            steps {
                echo 'Building application...'
                sh 'mvn clean compile'
            }
        }
        
        stage('Test') {
            steps {
                echo 'Running tests...'
                sh 'mvn test'
            }
            post {
                always {
                    // Test reports publish honge
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }
        
        stage('Package') {
            steps {
                echo 'Creating JAR file...'
                sh 'mvn package'
            }
        }
        
        stage('Deploy') {
            steps {
                echo 'Deploying to server...'
                // Agar deployment karna hai to yahan script likhein
                // sh 'scp target/*.jar user@server:/path/to/deploy/'
            }
        }
    }
    
    post {
        always {
            echo 'Pipeline finished!'
            cleanWs()
        }
        success {
            echo '✅ Pipeline succeeded!'
        }
        failure {
            echo '❌ Pipeline failed!'
        }
    }
}
