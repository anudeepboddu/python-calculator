pipeline { agent { label 'Agent 1' }

stages {

    stage('GIT Checkout') {
        steps {
            checkout scmGit(
                branches: [[name: '*/main']],
                extensions: [],
                userRemoteConfigs: [[
                    credentialsId: 'GitHub-Cred',
                    url: 'https://github.com/anudeepboddu/python-calculator.git'
                ]]
            )
        }
    }

    stage('Create Virtual Environment') {
        steps {
            sh '''
                python3 -m venv venv
                . venv/bin/activate
                pip install --upgrade pip
                pip install -r requirements.txt
            '''
        }
    }

    stage('Run Tests') {
        steps {
            sh '''
                . venv/bin/activate
                export PYTHONPATH="${WORKSPACE}"
                python -m pytest -v
            '''
        }
    }

    stage('Build Success') {
        steps {
            echo 'Python Calculator successful!'
        }
    }
}


}
