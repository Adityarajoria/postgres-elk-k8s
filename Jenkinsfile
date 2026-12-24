pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Starting PostgreSQL ELK CI/CD Pipeline'

                checkout scm

                echo 'Checkout completed successfully'

                sh 'ls -la'
            }
        }
        stage('Validate Kubernetes YAML') {
            steps{
                echo 'Validating Kubernetes YAML files...'

        sh '''
            find postgres elasticsearch logstash kibana \
            -name "*.yaml" -type f -print
        '''

        sh '''
            kubectl apply --dry-run=client \
            -f postgres/ --recursive

            kubectl apply --dry-run=client \
            -f elasticsearch/ --recursive

            kubectl apply --dry-run=client \
            -f logstash/ --recursive

            kubectl apply --dry-run=client \
            -f kibana/ --recursive
        '''
            }
       }
       stage('Approval for Deployment') {
            steps {
                input message: 'Do you want to proceed with the deployment?', ok: 'Deploy'
            }
        }
        stage('Deploy to Kubernetes') {
            steps {
                echo 'Deploying to Kubernetes...'

                sh '''
                   kubectl apply -f elasticsearch/ -n postgres-elk
                   kubectl apply -f logstash/ -n postgres-elk
                   kubectl apply -f postgres/ -n postgres-elk
                   kubectl apply -f kibana/ -n postgres-elk
                '''
            }
        }
        stage('verify Deployment'){
            steps {
        echo 'Checking Kubernetes resources...'

        sh '''
            kubectl get pods -n postgres-elk
            kubectl get services -n postgres-elk
            kubectl get statefulsets -n postgres-elk
            kubectl get deployments -n postgres-elk
            kubectl get pvc -n postgres-elk
        '''
    }
        }
    }
}
