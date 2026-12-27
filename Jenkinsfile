
def gv

pipeline {
    agent any

    parameters {
        string(
            name: 'ENVIRONMENT',
            defaultValue: '1.1.0',
            description: 'Version to display on prod'
        )

        choice(
            name: 'VERSION',
            choices: ['1.1.0', '1.2.0', '1.3.0'],
            description: 'Select the deployment Version'
        )

        booleanParam(
            name: 'EXEC_TESTS',
            defaultValue: true,
            description: 'Do you want to run tests?'
        )
    }

    stages {
        stage('Init') {
            steps {
                script {
                    gv = load 'script.groovy'
                }
            }
        }

        stage('Build') {
            steps {
                script {
                    gv.buildApp()
                }
            }
        }

        stage('Test') {
            when {
                expression {
                    params.EXEC_TESTS
                }
            }
            steps {
                script {
                    gv.testApp()
                }
            }
        }

        stage('Deploy') {
            steps {
                script {
                    gv.deployApp()
                }
            }
        }
    }
}
