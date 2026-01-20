pipeline {
  agent any

  stages {
    stage('Create & Seal Secret') {
      steps {
        sh '''
        kubectl create secret generic db-creds \
          --from-literal=username=admin \
          --from-literal=password=$DB_PASSWORD \
          --dry-run=client -o yaml > db-creds.yaml

        kubeseal \
          --controller-name=sealed-secrets-controller \
          --controller-namespace=kube-system \
          -o yaml < db-creds.yaml > db-creds-sealed.yaml
        '''
      }
    }

    stage('Apply Sealed Secret') {
      steps {
        sh 'kubectl apply -f db-creds-sealed.yaml'
      }
    }
  }
}
