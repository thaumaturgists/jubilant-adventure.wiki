# Understanding Docker Compose for Kids

## What is Docker?

Imagine you have a toy box. In this toy box, you can keep all your toys organized. **Docker** is like that toy box, but instead of toys, it holds applications and all the things they need to run. Each application is like a different toy, and Docker makes sure they don’t get mixed up.

## [What is Docker Compose?](https://github.com/thaumaturgists/jubilant-adventure/wiki/Docker-Compose)

Now, let’s say you have a big playset with different toys that need to work together, like a castle, knights, and dragons. **[Docker Compose](https://github.com/thaumaturgists/jubilant-adventure/wiki/Docker-Compose)** is like a set of instructions that tells you how to set up all those toys together so they can play nicely. It helps you manage multiple toys (or applications) at once.

## The `docker-compose.yml` File

This is like a recipe card. It tells Docker Compose what toys (applications) you want to use, how they should be set up, and how they should talk to each other. 

Here’s what each part of the recipe card means:

1. **Version**: This is like saying which version of the recipe you’re using. Just like some recipes change over time, Docker Compose has different versions. We usually use the latest one.

   ```yaml
   version: '3.8'
   ```

2. **Services**: Think of services as the different toys in your playset. Each service is a separate toy that does something special. In our example, we have two services: a web server (like a castle where people can visit) and a Redis database (like a treasure chest that stores information).

   ```yaml
   services:
   ```

3. **Web Service**: This is one of our toys. It’s like a castle where people can come and see things. We use a special toy called Nginx, which helps show web pages.

   ```yaml
     web:
       image: nginx:latest
   ```

   - **Image**: This is like saying which toy you want to use. The "nginx:latest" means we want the newest version of the Nginx toy.

   - **Ports**: This is like the door to the castle. It tells us how to get inside. We say we want to open door number 8080 on our house (the computer) and connect it to door number 80 on the castle (the web server).

   ```yaml
       ports:
         - "8080:80"
   ```

   - **Volumes**: This is like a special storage area where we can keep our toys. We tell it to look in a folder called `html` on our computer and use it to show the web pages.

   ```yaml
       volumes:
         - ./html:/usr/share/nginx/html
   ```

4. **Redis Service**: This is our treasure chest. It’s a special toy that keeps track of things we want to remember, like scores in a game.

   ```yaml
     redis:
       image: redis:latest
   ```

## Running Docker Compose

When we want to play with our toys, we need to set them up. We do this by running a command that tells Docker Compose to start everything.

```bash
docker-compose up
```

This is like saying, “Let’s set up the castle and the treasure chest so we can start playing!”

## Stopping Docker Compose

When we’re done playing, we need to clean up. We can stop everything with another command:

```bash
docker-compose down
```

This is like saying, “Okay, let’s put the toys back in the box.”

## Additional Commands

- **Logs**: If we want to see what’s happening in our castle or treasure chest, we can check the logs. It’s like looking at a diary that tells us what the toys have been doing.

```bash
docker-compose logs
```

- **Scaling Services**: If we want more castles (web servers) to play with, we can ask Docker Compose to make more copies of the web service. It’s like saying, “Let’s have three castles instead of one!”

```bash
docker-compose up --scale web=3
```

## Conclusion

So, Docker Compose helps us organize and play with our applications (toys) in a fun and easy way. We can set them up, run them, and clean them up whenever we want, just like playing with our favorite toys!
