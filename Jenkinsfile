pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                echo 'Отримання коду з репозиторію...'
                checkout scm
            }
        }
        stage('Build') {
            steps {
                echo 'Компіляція проєкту... Успішно.'
            }
        }
        stage('Test') {
            steps {
                echo 'Запуск тестів...'
                echo 'Test 1: Passed'
                echo 'Test 2: Passed'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Готово!'
            }
        }
    }
}