pipeline {
	
	tools {
  git 'Default'
}
		agent {
				label {
							label "qa"
							customWorkspace "/mnt/pipeline"
				}
		}
		
		stages {
			stage ("mkdir") {
				steps {
						sh "rm -rf *"
						sh "mkdir velocity"
				}
			}
		
		}
		
		
}

