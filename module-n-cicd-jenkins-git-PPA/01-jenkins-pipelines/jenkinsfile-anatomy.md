# Jenkinsfile Anatomy - Every Section Explained

## Complete Jenkinsfile Structure

```groovy
@Library('shared-libraries') _          // Load shared library

pipeline {                              // Start of pipeline definition
    agent { }                           // WHERE it runs
    parameters { }                      // USER INPUTS (Build with Parameters form)
    environment { }                     // ENVIRONMENT VARIABLES (available to all stages)
    options { }                         // PIPELINE SETTINGS (timeout, concurrency, log retention)
    triggers { }                        // AUTO-TRIGGERS (cron, webhook, upstream)
    stages {                            // THE WORK (ordered list of stages)
        stage('Name') {
            when { }                    // CONDITIONAL (skip this stage if condition false)
            steps { }                   // COMMANDS to execute
            post { }                    // AFTER this stage (success/failure actions)
        }
    }
    post { }                            // AFTER ALL STAGES (cleanup, notifications)
}
```

---

## @Library (Shared Library Import)

```groovy
@Library('dvps-shared-libraries') _
@Library('dvps-shared-libraries@v1.18.0') _     // pinned version
@Library(['lib-one', 'lib-two@main']) _          // multiple libraries
```

**What it does:** Loads reusable pipeline code from a separate Git repo. The `_` is required syntax (tells Groovy to import but not assign to a variable).

**Why:** Teams don't write pipeline logic themselves. They call pre-built functions from the shared library. One line in their Jenkinsfile = full CI/CD pipeline.

**Where it's configured:** Jenkins Controller → Manage → Configure System → Global Pipeline Libraries → repo URL + credentials.

---

## agent (Where the Pipeline Runs)

```groovy
// Run on a Kubernetes pod (ephemeral, enterprise pattern)
agent {
    kubernetes {
        defaultContainer 'iac'                    // which container runs commands
        yaml podTemplate                          // YAML defining the pod spec
    }
}

// Run on any available static agent
agent any

// Run on agent with specific label
agent { label 'linux' }

// Run inside a Docker container (on any agent)
agent {
    docker {
        image 'node:18'
        args '-v /tmp:/tmp'
    }
}

// No agent at top level (each stage picks its own)
agent none
```

**What it does:** Tells Jenkins WHERE to execute the pipeline steps. Determines what tools are available (whatever's installed on that agent/container).

**Enterprise pattern:** Kubernetes agent with pod template. Fresh pod per build. Pre-built image with all tools. Deleted after build. Clean every time.

---

## Pod Templates (Kubernetes Agent Definition)

```yaml
# podtemplate-iac.yaml
apiVersion: v1
kind: Pod
metadata:
  name: iac-agent
spec:
  containers:
  - name: iac                              # container name (referenced in defaultContainer)
    image: 123456789012.dkr.ecr.us-east-1.amazonaws.com/ci-tools:1.18.0
    command: ['cat']                        # keep container alive (Jenkins sends commands to it)
    tty: true
    workingDir: /home/jenkins/agent
    resources:
      requests:
        cpu: "2"
        memory: 4Gi
      limits:
        cpu: "4"
        memory: 8Gi
  - name: docker                           # second container for Docker builds
    image: docker:24-dind
    securityContext:
      privileged: true                     # needed for Docker-in-Docker
  tolerations:
  - key: "NodeType"
    operator: "Equal"
    value: "agents"
    effect: "NoSchedule"                   # only schedule on agent nodes
  nodeSelector:
    NodeType: agents                       # force to agent node group
```

**What it does:** Defines the Kubernetes pod that runs your pipeline. Specifies: what containers (with what tools), how much CPU/memory, which nodes to run on.

**Why multiple containers:**
- `iac` container: has terraform, aws-cli, helm, kubectl, tfsec
- `docker` container: can build Docker images (Docker-in-Docker)
- Pipeline switches between containers per stage

**Image contains (pre-built):** terraform, aws-cli, helm, kubectl, tfsec, tflint, jfrog-cli, git, python. Rebuilt weekly with latest tool versions.

---

## parameters (Build with Parameters Form)

```groovy
parameters {
    // Dropdown menu
    choice(name: 'ENV', 
           choices: ['dev', 'qa', 'preview', 'prod'],
           description: 'Environment to deploy to')
    
    // Checkbox (boolean)
    booleanParam(name: 'TERRAFORM_APPLY', 
                 defaultValue: false,
                 description: 'Select to actually apply (default: plan only)')
    
    // Text input
    string(name: 'CHANGE', 
           defaultValue: '', 
           trim: true,
           description: 'ServiceNow Change Request for production (CHG*******)')
    
    // Version input
    string(name: 'VERSION',
           defaultValue: 'latest',
           description: 'Image version to deploy')
    
    // Multi-line text
    text(name: 'NOTES',
         defaultValue: '',
         description: 'Deployment notes')
    
    // Password (hidden in logs)
    password(name: 'SECRET',
             defaultValue: '',
             description: 'One-time secret')
}
```

**What it does:** Creates a form in Jenkins UI. User fills it in before clicking "Build." Values available as `env.ENV`, `env.CHANGE`, etc. in pipeline.

**Enterprise usage:**
- `ENV`: which environment to deploy to (dropdown prevents typos)
- `TERRAFORM_APPLY`: off by default (safe: plan-only unless deliberately enabled)
- `CHANGE`: ServiceNow ticket number (required for production, validated by pipeline)
- `VERSION`: which image/artifact version to deploy

---

## environment (Global Variables)

```groovy
environment {
    // Static values
    APP_NAME = 'my-application'
    REGION = 'us-east-1'
    
    // From Jenkins credentials store (masked in logs)
    AWS_CREDS = credentials('aws-credentials-id')
    
    // Computed values
    BUILD_TIMESTAMP = new Date().format('yyyyMMddHHmmss')
    
    // From parameters
    DEPLOY_ENV = "${params.ENV}"
    
    // Artifactory tracking
    JFROG_CLI_BUILD_NAME = "${env.JOB_NAME}"
    JFROG_CLI_BUILD_NUMBER = "${BUILD_TIMESTAMP}"
}
```

**What it does:** Sets environment variables available to ALL stages. Like `export` in bash but for the entire pipeline. Credentials are automatically masked in console output.

**Credentials:** `credentials('id')` fetches from Jenkins credential store. Username/password split into `_USR` and `_PSW` suffixes. Never appears in logs (masked with `****`).

---

## options (Pipeline Settings)

```groovy
options {
    // Kill build if it takes too long
    timeout(time: 30, unit: 'MINUTES')
    
    // Keep build logs for X days
    buildDiscarder(logRotator(daysToKeepStr: '400'))
    
    // Only one build at a time (prevent concurrent deploys)
    disableConcurrentBuilds()
    
    // Can't restart from a specific stage (must run full pipeline)
    disableRestartFromStage()
    
    // Retry entire pipeline if it fails
    retry(2)
    
    // Add timestamps to console output
    timestamps()
    
    // Skip checkout (if you do it manually in a stage)
    skipDefaultCheckout()
}
```

**What each does:**

| Option | Why It Matters |
|--------|---------------|
| timeout | Prevents: hung build waiting for approval nobody gives (holds agent forever) |
| buildDiscarder | Audit trail: keep 400 days for compliance. Auto-delete after. |
| disableConcurrentBuilds | Prevents: two people deploying simultaneously (state corruption) |
| disableRestartFromStage | Safety: must run ALL stages (init, validate, scan) not skip to apply |
| timestamps | Debugging: know exactly when each step ran |

---

## triggers (Auto-Trigger Pipeline)

```groovy
triggers {
    // Webhook (GitHub/Bitbucket push triggers build)
    githubPush()
    
    // Poll SCM every 5 minutes (if webhook not available)
    pollSCM('H/5 * * * *')
    
    // Cron schedule (run at specific times)
    cron('0 3 * * *')    // daily at 3AM
    
    // Trigger when upstream job completes
    upstream(upstreamProjects: 'ci-build', threshold: hudson.model.Result.SUCCESS)
}
```

**Enterprise pattern:** Webhook for CI (auto on push). NO trigger for CD (manual "Build with Parameters"). Cron for scheduled tasks (nightly cleanup, reports).

---

## stages (The Actual Work)

```groovy
stages {
    stage('Initialize') {
        steps {
            script {
                // Groovy code here
                echo "Starting build for ${env.APP_NAME}"
            }
        }
    }
    
    stage('Checkout') {
        steps {
            git branch: 'main', 
                url: 'https://github.com/org/repo.git',
                credentialsId: 'github-creds'
        }
    }
    
    stage('Build') {
        steps {
            sh 'mvn clean package -DskipTests'
        }
    }
    
    stage('Test') {
        parallel {                          // run test types simultaneously
            stage('Unit Tests') {
                steps { sh 'mvn test' }
            }
            stage('Integration Tests') {
                steps { sh 'mvn verify -Pintegration' }
            }
        }
    }
    
    stage('Security Scan') {
        steps {
            sh 'sonar-scanner'
        }
    }
    
    stage('Docker Build & Push') {
        steps {
            container('docker') {           // switch to docker container
                sh 'docker build -t my-app:${VERSION} .'
                sh 'docker push ${ECR_URL}/my-app:${VERSION}'
            }
        }
    }
    
    stage('Deploy') {
        when {
            expression { params.TERRAFORM_APPLY == true }   // only if user selected
        }
        steps {
            input message: 'Approve deployment?', ok: 'Deploy'   // wait for human
            sh 'helm upgrade my-app chart/ --values values-${ENV}.yaml'
        }
    }
}
```

**Key concepts:**
- **Stages run in ORDER** (top to bottom)
- **parallel {}**: run multiple stages simultaneously (save time)
- **container('name')**: switch to different container in the pod
- **input**: PAUSE pipeline, wait for human approval
- **when**: conditionally skip a stage

---

## when (Conditional Stage Execution)

```groovy
stage('Deploy to Prod') {
    when {
        // Only on main branch
        branch 'main'
        
        // Only if parameter is true
        expression { params.TERRAFORM_APPLY == true }
        
        // Only if environment is prod
        environment name: 'ENV', value: 'prod'
        
        // Only if a specific file changed
        changeset '**/*.tf'
        
        // Combine conditions (ALL must be true)
        allOf {
            branch 'main'
            expression { params.ENV == 'prod' }
        }
        
        // Any condition true
        anyOf {
            branch 'main'
            branch 'release/*'
        }
    }
    steps { ... }
}
```

**What it does:** Skip stages that don't apply. Example: don't run "Deploy to Prod" on a PR branch. Don't run "Terraform Apply" if user didn't tick the checkbox.

---

## steps (Commands to Execute)

```groovy
steps {
    // Shell command (Linux)
    sh 'terraform plan -out=tfplan'
    
    // Shell with multi-line
    sh '''
        aws ecr get-login-token | docker login --stdin ${ECR_URL}
        docker build -t my-app .
        docker push ${ECR_URL}/my-app:${VERSION}
    '''
    
    // Windows command
    bat 'msbuild solution.sln'
    
    // Groovy script block (for logic)
    script {
        def result = sh(script: 'terraform output -json', returnStdout: true)
        def outputs = readJSON(text: result)
        echo "VPC ID: ${outputs.vpc_id.value}"
    }
    
    // Use credentials securely
    withCredentials([usernamePassword(
        credentialsId: 'github-creds',
        usernameVariable: 'GIT_USER',
        passwordVariable: 'GIT_TOKEN'
    )]) {
        sh 'git clone https://${GIT_USER}:${GIT_TOKEN}@github.com/org/repo.git'
    }
    
    // Wait for human approval
    input message: 'Deploy to production?', ok: 'Approve'
    
    // Archive artifacts (save files from build)
    archiveArtifacts artifacts: 'tfplan', fingerprint: true
    
    // Publish test results
    junit 'target/surefire-reports/*.xml'
}
```

---

## post (After Pipeline/Stage Completes)

```groovy
post {
    always {
        // ALWAYS runs (success or failure)
        cleanWs()                                    // delete workspace
        sh 'docker logout'                           // cleanup
    }
    success {
        // Only on SUCCESS
        slackSend channel: '#deploys', message: "✅ ${JOB_NAME} #${BUILD_NUMBER} succeeded"
    }
    failure {
        // Only on FAILURE
        slackSend channel: '#alerts', message: "❌ ${JOB_NAME} #${BUILD_NUMBER} FAILED"
        emailext to: 'team@company.com', subject: "Build Failed: ${JOB_NAME}"
    }
    unstable {
        // Tests failed but build continued
        slackSend message: "⚠️ ${JOB_NAME} unstable (test failures)"
    }
    aborted {
        // Someone cancelled the build
        echo "Build was aborted"
    }
}
```

**What it does:** Cleanup and notifications AFTER the pipeline finishes. `always` for cleanup (delete files, logout). `failure` for alerting. `success` for celebration.

---

## Variables (@Field Declarations)

```groovy
import groovy.transform.Field

@Field def agentOS                // global: accessible from ALL stages
@Field def gitCommit
@Field def applyTerraform

def call(Map params = []) {
    agentOS = 'linux'             // set once, use everywhere
    gitCommit = ''                // will be set during pipeline
    
    pipeline {
        stages {
            stage('Init') {
                steps {
                    script {
                        gitCommit = sh(script: 'git rev-parse HEAD', returnStdout: true).trim()
                        // gitCommit now accessible in ALL subsequent stages
                    }
                }
            }
            stage('Deploy') {
                steps {
                    echo "Deploying commit: ${gitCommit}"    // works because @Field
                }
            }
        }
    }
}
```

**What it does:** `@Field` makes variables global across all stages in a shared library script. Without it, variables are local to the function they're declared in and can't be read from stages.

**Only needed in shared libraries** (not in regular Jenkinsfiles where pipeline {} variables are naturally scoped to the pipeline).

---

## Credentials (How Secrets Are Handled)

```groovy
// Method 1: environment block (auto-masked in logs)
environment {
    AWS_CREDS = credentials('aws-role-creds')    // ${AWS_CREDS_USR} and ${AWS_CREDS_PSW}
}

// Method 2: withCredentials block (scoped to specific steps)
withCredentials([
    usernamePassword(credentialsId: 'git-creds', usernameVariable: 'USER', passwordVariable: 'TOKEN'),
    string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN'),
    file(credentialsId: 'kubeconfig', variable: 'KUBECONFIG')
]) {
    sh 'git clone https://${USER}:${TOKEN}@github.com/org/repo.git'
    sh 'sonar-scanner -Dsonar.login=${SONAR_TOKEN}'
    sh 'kubectl --kubeconfig=${KUBECONFIG} get pods'
}
// Outside this block: variables don't exist (scoped, secure)
```

**Key rules:**
- Never `echo` credentials (even if masked, don't risk it)
- Use `withCredentials` not raw environment variables (scoped, auto-cleaned)
- Credential stored in Jenkins Credential Store (encrypted at rest)
- Or: fetch from HashiCorp Vault at runtime (even more secure)
- Best: IAM roles on agents (no credentials needed at all)

---

## Interview Answer: "How Would You Build a Jenkinsfile?"

> "A Jenkinsfile defines the pipeline as code. It has:
> - **agent**: where it runs (K8s pod with pre-built tools image)
> - **parameters**: user inputs (environment, version, change ticket)
> - **environment**: global variables and credentials
> - **options**: timeout, no concurrent builds, log retention
> - **stages**: the work in order (checkout → build → test → scan → deploy)
> - **when**: conditions to skip stages (only deploy on main, only apply if ticked)
> - **post**: cleanup and notifications (always clean workspace, notify on failure)
>
> In enterprise, teams don't write this themselves. They call a shared library function in ONE line. The library handles all the stages, gates, and security scanning. Teams just pass parameters (repo name, app name, environment)."
