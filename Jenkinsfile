pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo "Compiling source code..."
                bat 'echo Simulating build on Windows'
            }
        }

        stage('Test') {
            steps {
                echo "Running test cases..."
                bat 'echo Simulating tests on Windows'
            }
        }

        stage('Deploy') {
            steps {
                echo "Deploying application..."
                bat 'echo Simulating deployment step'
            }
        }
    }

    post {
        always {
            echo "Pipeline execution completed."
        }
    }
}
