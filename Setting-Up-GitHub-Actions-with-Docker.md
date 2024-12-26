# Setting Up GitHub Actions with Docker

This guide will help you set up GitHub Actions to work with Docker using your Docker Hub credentials stored as secrets. We'll break down each step in simple terms.

## Step 1: Create a Docker Hub Account

### What is Docker Hub?
Docker Hub is like a big online library where you can store and share your toy boxes (Docker images). Each toy box can have different toys (software) inside.

### Creating an Account
1. Go to the [Docker Hub website](https://hub.docker.com/).
2. Sign up for an account.

**Explanation:** Just like you need a library card to borrow books, you need an account to use Docker Hub. This account lets you keep your toy boxes safe and share them with others.

## Step 2: Create a Repository on Docker Hub

### What is a Repository?
A repository is like a shelf in the library where you keep your toy boxes. Each shelf can hold different toy boxes (Docker images).

### Creating a Repository
1. Log in to Docker Hub.
2. Click on "Create Repository".
3. Fill in the repository name and other details, then click "Create".

**Explanation:** Think of a repository as a special place where you can organize your toy boxes. You can name it anything you like, just like naming your shelf.

## Step 3: Store Docker Credentials as GitHub Secrets

### What are Secrets?
Secrets are like your personal codes or passwords that you don’t want to share with everyone. They help keep your toy boxes safe.

### Storing Secrets in GitHub
1. Go to your GitHub repository.
2. Click on "Settings".
3. Find "Secrets and variables" and click on "Actions".
4. Click on "New repository secret" to add your secrets:
   - **DOCKER_USERNAME:** Your Docker Hub username.
   - **DOCKER_PASSWORD:** Your Docker Hub password.

**Explanation:** Just like you wouldn’t want to share your diary's password, you keep your Docker Hub username and password secret. This way, only you can access your toy boxes.

## Step 4: Create a GitHub Actions Workflow

### What is a Workflow?
A workflow is like a recipe that tells GitHub how to build and share your toy boxes automatically. It has a list of steps to follow.

### Creating the Workflow File
1. In your GitHub repository, create a folder called `.github/workflows`.
2. Inside that folder, create a new file called `docker-build.yml`.

**Explanation:** A workflow is a set of instructions, just like a recipe tells you how to bake a cake. You need to create a special folder to keep your recipe safe.

## Step 5: Define the Workflow

### Understanding the Workflow Steps
Here’s what each part of the recipe does:

```yaml
name: Build and Push Docker Image
```
- This is the title of your recipe.

```yaml
on:
  push:
    branches:
      - main
```
- This part says, "Whenever I add new toys (code) to the main shelf (branch), follow this recipe."

### Jobs and Steps
```yaml
jobs:
  build:
    runs-on: ubuntu-latest
```
- This means we are going to do a job called "build" on a computer that uses Ubuntu.

**Explanation:** The job is like a task you need to complete. Here, we’re telling GitHub to use a specific type of computer (Ubuntu) to do the work.

### Steps in the Job
1. **Checkout Code:**
   ```yaml
   - name: Checkout code
     uses: actions/checkout@v2
   ```
   - This step opens the toy box to see what toys (code) are inside.

2. **Log in to Docker Hub:**
   ```yaml
   - name: Log in to Docker Hub
     uses: docker/login-action@v2
     with:
       username: ${{ secrets.DOCKER_USERNAME }}
       password: ${{ secrets.DOCKER_PASSWORD }}
   ```
   - This step tells GitHub to use our secret codes to log in to Docker Hub.

3. **Build Docker Image:**
   ```yaml
   - name: Build Docker image
     run: |
       docker build -t your-dockerhub-username/your-repo-name:latest .
   ```
   - This step puts all the toys together in a new toy box.

4. **Push Docker Image:**
   ```yaml
   - name: Push Docker image
     run: |
       docker push your-dockerhub-username/your-repo-name:latest
   ```
   - This step takes your new toy box and puts it on the shelf in the library (Docker Hub).


**Explanation:** Each step in the job is like a part of the recipe. Here’s what each step does:

1. **Checkout Code:** This step is like opening your toy box to see what toys (code) you already have. It makes sure GitHub knows what you’re working with.

2. **Log in to Docker Hub:** This step is like using your library card to check out books. It tells Docker Hub, "Hey, it’s me! Let me in so I can put my toy boxes on the shelf."

3. **Build Docker Image:** This step is where you take all your toys (code) and put them together into a new toy box (Docker image). It’s like assembling a new toy set.

4. **Push Docker Image:** Finally, this step takes your new toy box and puts it on the shelf in the library (Docker Hub) so that everyone can see it and use it.

## Step 6: Customize the Workflow
- Change the names in the recipe to match your own toy boxes and shelves.

**Explanation:** Just like you might want to name your toy boxes after your favorite characters or colors, you can customize the names in your workflow to match your project. This makes it easier for you to understand what each part does.

## Step 7: Commit and Push Changes
- After you finish writing your recipe, save it and tell GitHub to keep it.

**Explanation:** Committing and pushing changes is like telling your librarian, "I’m done with my book, and I want to put it back on the shelf." You save your work and let GitHub know that you want to keep it.

## Step 8: Trigger the Workflow
- The workflow will automatically run whenever you add new code to the specified branch (like `main`). You can check the progress in the "Actions" tab of your GitHub repository.

**Explanation:** This is like saying, "Every time I bring a new toy to the library, I want my recipe to be followed automatically." You don’t have to do anything extra; GitHub will take care of it for you!

## Step 9: Verify the Docker Image
- After the workflow completes, check your Docker Hub repository to see if your new toy box (Docker image) is there.

**Explanation:** Once everything is done, you can go back to the library (Docker Hub) and see if your new toy box is on the shelf. This is how you know that your recipe worked!

## Additional Notes
- Make sure your Dockerfile is in the right place, or adjust the build command accordingly.
- You can customize the workflow further based on your needs.

**Explanation:** A Dockerfile is like a special instruction manual that tells Docker how to build your toy box. If it’s not in the right spot, Docker won’t know where to find it. You can also change the recipe to fit your own style and needs, just like you might change a cake recipe to add your favorite flavors.

This setup allows you to build and push Docker images to Docker Hub.

### Summary
In this guide, we learned how to set up GitHub Actions with Docker in a way that’s easy to understand. We compared the process to organizing toy boxes in a library, making it relatable and fun. Each step was broken down to show how everything works together, from creating accounts to pushing your new toy boxes to Docker Hub. Now you can build and share your own software projects with ease!