stage('Detect Maven Project') {
    steps {
        script {
            // Local variable banaya
            def pomDir = sh(
                script: "find . -name 'pom.xml' -exec dirname {} \\; | head -n 1",
                returnStdout: true
            ).trim()

            if (!pomDir) {
                error "❌ No pom.xml found in workspace!"
            } else {
                echo "📁 Maven project detected at: ${pomDir}"
            }

            // Set environment variable for next stage
            env.POM_DIR = pomDir
        }
    }
}
