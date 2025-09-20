pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/lakshmanvpg/HelloWorld-Java.git'
            }
        }

        stage('Build') {
            steps {
                echo "Compiling Java Program..."
                bat 'javac HelloWorld.java'
            }
        }

        stage('Run') {
            steps {
                echo "Running Java Program..."
                bat 'java HelloWorld'
            }
        }
    }
}

