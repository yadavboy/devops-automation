pipeline {
    agent any

    tools {
        maven 'Maven-3.10.3'
        jdk 'jdk21'
    }

    stages {

        stage('Build Maven') {
            steps {
                checkout scmGit(
                    branches: [[name: '*/main']],
                    extensions: [],
                    userRemoteConfigs: [[
                        url: 'https://github.com/yadavboy/devops-automation'
                    ]]
                )

                sh 'mvn clean install'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t vkyyadav007/devops-integration .'
            }
        }

        stage('Push Image to Hub') {
            steps {
                withCredentials([
                    string(
                        credentialsId: 'dockerhub-pwd',
                        variable: 'dockerhubpwd'
                    )
                ]) {
                    sh '''
                        echo "$dockerhubpwd" | docker login \
                        -u vkyyadav007 --password-stdin
                    '''
                }

                sh 'docker push vkyyadav007/devops-integration'
            }
        }
    }
}

//         stage('Deploy to Kubernetes') {
//             steps {
//                 script {
//                     kubernetesDeploy(
//                         configs: 'deploymentservice.yaml',
//                         kubeconfigId: 'k8sconfigpwd'
//                     )
//                 }
//             }
//         }
//     }
//
//     post {
//         success {
//             echo 'Build and deployment successful!'
//         }
//
//         failure {
//             echo 'Build or deployment failed!'
//         }
//     }
// }