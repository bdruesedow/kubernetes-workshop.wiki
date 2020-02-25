## CI-Pipeline with Jenkins:

* Deploy Jenkins-CI Server and a local Docker-Registry:

    ```
    cd environment
    ```

    ```
    docker-compose up -d
    ```

* Check if it works:

    Jenkins: `localhost:8090`

    Registry: `localhost:5000/v2/\_catalog`

* Setup Jenkins:
    * Open `localhost:8090` in a browser
    * Look for the admin passwort with `docker logs -f jenkins` or with
        ```
        docker exec -ti jenkins bash
        cat /var/jenkins_home/secrets/initialAdminPassword
        ```
    * After account setup, choose "*Install suggested plugins*"
    ![Jenkins Welcome Screen](https://raw.githubusercontent.com/bdruesedow/kubernetes-workshop/master/lecture/images/jenkins.PNG)
    * Create Username/Password Credentials based on your GitHub Login
    ![Jenkins Credentials](https://raw.githubusercontent.com/bdruesedow/kubernetes-workshop/master/lecture/images/jenkins_credentials.PNG)

* Create a new Multibranch Pipeline
    * Add Branch Sources -> GitHub
    * Enter Repository URL (https://github.com/bdruesedow/kubernetes-workshop.git)
    * Jenkinsfile path is `greeting-service/Jenkinsfile`
* Scan Multibranch Pipeline