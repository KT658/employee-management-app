pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                bat 'dotnet build'
            }
        }

        stage('Publish') {
            steps {
                bat 'dotnet publish -c Release -o publish'
            }
        }
        stage('Deploy') {
    steps {
        bat 'xcopy publish C:\\Temp\\EMS /E /Y /I'
    }
}
    }
}
