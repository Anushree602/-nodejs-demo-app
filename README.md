firstly i have created VM and connected with ubuntu. then install java 21, Docker, jenkins, then created one directory node.js.
In that directory I have created  3 files Dockerfile, package.json, index.js.

 create dockerfile 
FROM node:18-alpine 
WORKDIR /app 
COPY package*.json ./ 
RUN npm install --production 
COPY . . 
EXPOSE 3000 
CMD ["node", "index.js"]

 create package.json
{
  "name": "jenkins-node-app",
  "version": "1.0.0",
  "description": "Simple Node.js app for Jenkins CI/CD",
  "main": "index.js",
  "scripts": {
    "start": "node index.js",
    "test": "echo \"Running test...\" && exit 0"
  }
}

 create index.js
const http = require('http');
const port = process.env.PORT || 3000;
const server = http.createServer((req, res) => {
  if (req.url === '/health') {
    res.writeHead(200, { 'Content-Type': 'text/plain' });
    res.end('OK');
  } else {
    res.writeHead(200, { 'Content-Type': 'application/json' });
    res.end(JSON.stringify({ message: 'Hello from Jenkins Node app!' }));
  }
});
server.listen(port, () => {
  console.log(`Server running on port ${port}`);
});

install dependencies npm.

Create a Git repository, commit your files, and push to GitHub. also create dockerhub repository.

then i will connect with jenkins, In jenkins firstly install plugins like, docker, and docker pipeline. then add credential of github and dockerhub in jenkins

In jenkins, i have created jenkins pipeline,
pipeline {
    agent any

    environment {
        DOCKERHUB_REPO = "anushree602/nodejs-demo-app"
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'master',
                    url: 'https://github.com/Anushree602/-nodejs-demo-app.git'
            }
        }

        stage('Install dependencies') {
            steps {
                sh 'npm install'
            }
        }

        stage('Run tests') {
            steps {
                sh 'npm test'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    // Build and tag the image with build number
                    dockerImage = docker.build("${DOCKERHUB_REPO}:${BUILD_NUMBER}")
                }
            }
        }

        stage('Push to DockerHub') {
            steps {
                script {
                    docker.withRegistry('https://index.docker.io/v1/', 'anushree60') {
                        dockerImage.push()
                        dockerImage.push("latest")  
                    }
                }
            }
        }
    }

    post {
        always {
            echo 'Pipeline finished!'
        }
    }
}

It’s a fully automated CI/CD pipeline for a Node.js application using GitHub Actions and Docker.

