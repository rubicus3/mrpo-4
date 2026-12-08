pipeline {
  agent any
  environment { MY_GLOBAL_VARIABLE = 'demo' }
  stages {
    stage('Build') {
      steps { echo 'Сборка приложения...' }
    }
    stage('Test') {
      steps { echo 'Тестирование приложения...' }
    }
    stage('Deploy to Staging') {
      steps { echo 'Развёртывание в Staging...' }
    }
    stage('Deploy to Production') {
      steps {
        echo "Развёртывание в Production, переменная: ${env.MY_GLOBAL_VARIABLE}"
      }
    }
  }
  post {
    success { echo 'Pipeline выполнен успешно' }
    failure { echo 'Pipeline завершился с ошибкой' }
  }
}
