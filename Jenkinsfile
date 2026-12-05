pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                bat 'dotnet build'
            }
        }

        stage('Run') {
            steps {
                bat 'dotnet run --urls=http://localhost:5005'
           }
        }
    }
}
