## Basic Docker Commands Explained Easy, Docker CLI (Command Line Interface)

### 1. `docker pull [image]`
- This command is like going to the store to get a new recipe. You tell Docker which image (recipe) you want, and it brings it to your toy box (your computer).

### 2. `docker images`
- This command shows you all the recipes you have in your toy box. It’s like looking at all the cake recipes you can choose from.

### 3. `docker run [options] [image]`
- This command is like baking a cake using a recipe. You tell Docker to take an image and create a [container](https://github.com/thaumaturgists/jubilant-adventure/wiki/Docker-Containers) (the cake) from it. You can also add options, like how you want to serve it (e.g., making it available on a specific plate).

### 4. `docker ps`
- After baking, you want to see all the cakes you have on the table. You use the command `docker ps`, and it shows you that your cake is ready and being served!

### 5. `docker exec -it [container_name] [command]`
- This command is like going to a cake and adding some frosting or sprinkles. You can go inside a running [container](https://github.com/thaumaturgists/jubilant-adventure/wiki/Docker-Containers) and do something special, like running a command or changing something.

### 6. `docker stop [container_name]`
- If you’re done serving the cake for now, you can put it back in the fridge. You use the command `docker stop [container_name]`, and it stops the [container](https://github.com/thaumaturgists/jubilant-adventure/wiki/Docker-Containers) (the cake) from being served.

### 7. `docker start [container_name]`
- This command is like taking the cake out of the fridge to eat again. It starts a stopped [container](https://github.com/thaumaturgists/jubilant-adventure/wiki/Docker-Containers).

### 8. `docker rm [container_name]`
- This command is like cleaning up and throwing away a cake you don’t want anymore. It removes the [container](https://github.com/thaumaturgists/jubilant-adventure/wiki/Docker-Containers) from your toy box.

### 9. `docker logs [container_name]`
- This command lets you read the story of what happened with your cake while it was being made. You can see the logs to understand what the [container](https://github.com/thaumaturgists/jubilant-adventure/wiki/Docker-Containers) did.

### 10. `docker build [options] [path]`
- This command is like baking a new cake from a recipe you wrote down. You tell Docker where to find the recipe ([Dockerfile](https://github.com/thaumaturgists/jubilant-adventure/wiki/Docker-Dockerfile)) and what to name the cake (image).

## Example Workflow

1. **Pull an image**:
   - Imagine you want to bake a chocolate cake. You go to the store ([Docker Hub](https://github.com/thaumaturgists/jubilant-adventure/wiki/Docker-Hub)) and say, “I want the chocolate cake recipe!” You use the command `docker pull chocolate_cake_image`, and Docker brings that recipe to your toy box.

2. **Run a [container](https://github.com/thaumaturgists/jubilant-adventure/wiki/Docker-Containers)**:
   - Now that you have the chocolate cake recipe, you want to bake it. You use the command `docker run -d -p 80:80 --name my_chocolate_cake chocolate_cake_image`. This tells Docker to bake the cake (create a [container](https://github.com/thaumaturgists/jubilant-adventure/wiki/Docker-Containers)) using the chocolate cake recipe. The `-d` means you want to bake it in the background (detached), and `-p 80:80` means you want to serve it on a specific plate (port) so that your friends can enjoy it.

3. **Check running [containers](https://github.com/thaumaturgists/jubilant-adventure/wiki/Docker-Containers)**:
   - After baking, you want to see all the cakes you have on the table. You use the command `docker ps`, and it shows you that your chocolate cake is ready and being served!

4. **View logs**:
   - If you want to know how the baking process went, you can check the logs. You use the command `docker logs my_chocolate_cake`, and it tells you everything that happened while the cake was being baked. Maybe it tells you how long it took or if there were any problems.

5. **Stop the [container](https://github.com/thaumaturgists/jubilant-adventure/wiki/Docker-Containers)**:
   - If you’re done serving the cake for now, you can put it back in the fridge. You use the command `docker stop my_chocolate_cake`, and it stops the [container](https://github.com/thaumaturgists/jubilant-adventure/wiki/Docker-Containers) (the cake) from being served.

6. **Remove the [container](https://github.com/thaumaturgists/jubilant-adventure/wiki/Docker-Containers)**:
   - If you decide you don’t want the chocolate cake anymore, you can clean up and throw it away. You use the command `docker rm my_chocolate_cake`, and it removes the [container](https://github.com/thaumaturgists/jubilant-adventure/wiki/Docker-Containers) from your toy box.

## Summary

So, to sum it all up:

- **[Docker](https://github.com/thaumaturgists/jubilant-adventure/wiki/Docker-Basics)** is like a super cool toy box for computer programs, helping you keep everything organized.
- **[Images](https://github.com/thaumaturgists/jubilant-adventure/wiki/Docker-Images)** are like recipes that tell you how to make a program.
- **[Containers](https://github.com/thaumaturgists/jubilant-adventure/wiki/Docker-Containers)** are the actual programs running, just like cakes made from recipes.
- **[Dockerfiles](https://github.com/thaumaturgists/jubilant-adventure/wiki/Docker-Dockerfile)** are detailed recipes that explain how to create [images](https://github.com/thaumaturgists/jubilant-adventure/wiki/Docker-Images).
- **[Volumes](https://github.com/thaumaturgists/jubilant-adventure/wiki/Docker-Volumes)** are special boxes for keeping important data safe.
- **[Networks](https://github.com/thaumaturgists/jubilant-adventure/wiki/Docker-Networking)** are like groups of friends that allow [containers](https://github.com/thaumaturgists/jubilant-adventure/wiki/Docker-Containers) to talk to each other.

With Docker, you can easily pull [images](https://github.com/thaumaturgists/jubilant-adventure/wiki/Docker-Images), run [containers](https://github.com/thaumaturgists/jubilant-adventure/wiki/Docker-Containers), check what’s running, and manage everything just like you would with your toys and cakes. It makes it super easy to work with programs, and you can share them with others without worrying about whether they’ll work on their computers.

If you have any more questions or want to learn about something specific, feel free to ask!
