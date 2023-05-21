For CI/CD, we used GitHub actions by specifying tasks in deploy.yml.

deploy.yml:
```bash
name: build
on:
  push:
    branches:
      - "CICD"
      - "main"
      - "dev"
jobs:
  docker:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v3
        with:
          ref: ${{ github.ref }}

      - name: Login to Docker Hub
        uses: docker/login-action@v2
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}
          
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v2
        
      - name: Build and push
        uses: docker/build-push-action@v4
        with:
          context: .
          file: ./Dockerfile
          push: true
          tags: ${{ secrets.DOCKERHUB_USERNAME }}/post_server:latest
  sonarqube:
    runs-on: ubuntu-latest
    env:
      GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
      SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
    steps:
      - name: Checkout
        uses: actions/checkout@v3
        with:
          ref: ${{ github.ref }}
      - name: Change wrapper permissions
        run: chmod +x ./gradlew
      - name: test the project and upload test report -> sonarqube
        run: ./gradlew test jacocoTestReport sonarqube --info
```
Once the "Main", "Dev", "CICD" branches are pushed commits, two tasks will be executed:
- docker: 
    - 1. checkout the current branch 
    - 2. login to Dockerhub with predefined Credentials 
    - 3. build and push the docker image to dockerhub
        - Dockerfile:
            - [Dockerfile for client](https://github.com/ASE-SpaghettiCode/Plan2Go-client/blob/main/Dockerfile)
            - [Dockerfile for server e.g. user server](https://github.com/ASE-SpaghettiCode/Plan2Go-user-server/blob/main/Dockerfile)
- sonarqube: 
    - 1. checkout the current branch 
    - 2. test the project and upload test report
    ![SonarCloud test result](https://github.com/ASE-SpaghettiCode/Plan2Go/assets/49683560/08d18fc4-6306-44d7-b5d0-8c6fef6dcf8f)
