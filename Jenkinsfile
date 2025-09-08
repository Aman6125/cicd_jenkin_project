pipeline {
    agent any

stages{
    stage('build'){
        agent{
            docker{
                image 'node:18-alpine'
                reuseNode true // reuse the node for the next stage

            }
        }
        steps{
            sh'''
             ls -l
             node --version
             npm --verion
             npm install 
             npm run build
             ls -l

            '''
        }
    }
}