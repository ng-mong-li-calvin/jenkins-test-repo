pipeline {
    agent any
    parameters {
        choice(name: 'BRANCH', choices: ['main', 'dev', 'bug_fixes'], description: 'Branch to clone')
    }
    stages {
        stage('Hello') {
            steps {
                git branch: "${params.BRANCH}", credentialsId: 'e6778e80-6b61-47aa-81db-981a66b7e8ac', url: 'git@github.com:ng-mong-li-calvin/jenkins-test-repo.git'
            }
        }
    }
}

