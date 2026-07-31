# Jenkins Pipelines

## Jenkinsfile (Pipeline as Code)

```groovy
// Declarative Pipeline (modern, recommended)
pipeline {
    agent any
    
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://bitbucket.org/company/infra-repo.git'
            }
        }
        stage('Validate') {
            steps {
                sh 'terraform init'
                sh 'terraform validate'
                sh 'terraform fmt -check'
                sh 'tflint'
            }
        }
        stage('Plan') {
            steps {
                sh 'terraform plan -out=tfplan'
                archiveArtifacts artifacts: 'tfplan'
            }
        }
        stage('Approve') {
            when { branch 'main' }
            steps {
                input message: 'Apply this plan?', ok: 'Apply'
            }
        }
        stage('Apply') {
            when { branch 'main' }
            steps {
                sh 'terraform apply tfplan'
            }
        }
    }
    post {
        failure {
            slackSend channel: '#infra-alerts', message: "Pipeline FAILED: ${env.JOB_NAME}"
        }
    }
}
```

## Key Concepts

```
Declarative vs Scripted:
├── Declarative: structured, easier to read (pipeline { } block)
├── Scripted: Groovy code, more flexible but harder to maintain
└── Use: Declarative for 90% of cases

Agents:
├── Built-in: runs on Jenkins master (don't do this in production)
├── Agents/nodes: dedicated build servers (EC2, VMs)
├── Docker agent: run build inside container (clean, reproducible)
└── Kubernetes plugin: spin up pod per build (auto-scale)

Shared Libraries:
├── Common pipeline code shared across teams
├── Stored in Git repo, loaded by Jenkinsfile
├── Use for: standard stages (lint, scan, deploy), notifications
└── Prevents: copy-paste of same pipeline code across 50 repos
```

## Key Interview Points

1. "Pipeline as Code (Jenkinsfile in repo). Never configure pipelines in Jenkins UI."
2. "Declarative pipeline with manual approval gate before production apply."
3. "Shared libraries for common stages (lint, scan, deploy) - DRY across teams."
4. "Docker/K8s agents for clean, reproducible builds (not installing tools on master)."
5. "Plan → archive → approve → apply (same plan applied that was reviewed)."
