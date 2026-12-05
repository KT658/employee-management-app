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
                bat 'start cmd /c "dotnet run"'
            }
        }
    }
}
