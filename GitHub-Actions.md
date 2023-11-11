## Docker Image CI Workflow

This GitHub Actions workflow is designed to build a Docker image and push it to Docker Hub on changes to the main branch, excluding changes to the README.md file.

### Workflow Triggers

- **Event:** Push
- **Branch:** main
- **Paths Ignored:** README.md and ./github/workflows

### Workflow Steps

1. **Copy Project Code**

   - Action: `actions/checkout@v3`
   - Purpose: Checkout the project code from the repository.

2. **Docker Login**

   - Action: Custom script
   - Purpose: Log in to Docker Hub using provided secrets.

   ```yaml
   - name: Docker login
     env:
       DOCKER_USER: ${{secrets.DOCKERHUB_USER}}
       DOCKER_PASS: ${{secrets.DOCKERHUB_PASS}}
     run: |
       docker login -u $DOCKER_USER -p $DOCKER_PASS

3. **Build Docker Image**

    - Action: Custom script
    - Purpose: Build the Docker image using the Dockerfile and tag it as msosav/toysnt:latest.

    ```yaml
    - name: Build the Docker image
      run: docker build . --file Dockerfile --tag msosav/toysnt:latest
    ```

4. **Push Docker Image to Docker Hub**

    - Action: Custom script
    - Purpose: Push the built Docker image to Docker Hub.

    ```yaml
    - name: Docker Push
      run: docker push msosav/toysnt
    ```

## Laravel Lint GitHub Actions Workflow

This GitHub Actions workflow checks the linting of a Laravel project. It runs on the main branch and ignores changes to the README.md file.

### Workflow Triggers

- **Event:** Push
- **Branch:** main
- **Paths Ignored:** README.md

### Workflow Steps

1. **Copy Project Code**

   - Action: `actions/checkout@v3`
   - Purpose: Checkout the project code from the repository.

   ```yaml
   - name: Copy Project Code
     uses: actions/checkout@v3
   ```

2. **Setup PHP**
   - Action: `shivammathur/setup-php@v2`
   - Purpose: Set up PHP version 8.2.

   ```yaml
   - name: Setup PHP
     uses: shivammathur/setup-php@v2
     with:
       php-version: '8.2'
   ```

3. **Copy .env**

   - Purpose: Copy the .env.example file to .env if it doesn't exist.

   ```yaml
   - name: Copy .env
     run: php -r "file_exists('.env') || copy('.env.example', '.env');"
   ```

4. 