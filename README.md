# Docker Day 2: Custom Apache Website

A simple HTML page packaged into a custom Docker image and served using Apache (`httpd`).

## Project Files
- `index.html`: The custom static webpage.
- `Dockerfile`: Instructions to build the Apache image and copy the webpage into the server directory.

## Prerequisites
- [Docker](https://docker.com) installed and running on your machine.

## How to Run It

1. **Clone this repository:**
   ```bash
   git clone https://github.com
   cd My-first-docker-image
   ```

2. **Build the Docker image:**
   ```bash
   docker build -t my-website .
   ```

3. **Run the container:**
   ```bash
   docker run -d -p 8080:80 --name my-site my-website
   ```

4. **Verify running containers:**
   ```bash
   docker ps
   docker ps -a
   ```

5. **View the site:**
   Open [http://localhost:8080](http://localhost:8080) in your browser.

## Screenshots

### 1. Terminal Output (`docker build`, `docker run` & `docker ps`)
<img width="960" height="540" alt="Screenshot 2026-12-02 203835" src="https://github.com/user-attachments/assets/dc948800-86bf-4f98-a6ac-a75afaddb4cc" />


### 2. Live Website in Browser (`http://localhost:8080`)
<img width="960" height="540" alt="Screenshot 2026-12-02 203851" src="https://github.com/user-attachments/assets/0e481840-97d7-4d49-9c2e-bc40373f2d85" />


## Cleanup
To stop and remove the container and image when you're done:
```bash
docker stop my-site
docker ps -a
docker rm my-site
docker rmi my-website
```

## What I Learned
- **Image vs. Container:** An image is a read-only snapshot built from a `Dockerfile`; a container is the live, running instance of that image.
- **Port Mapping:** `-p 8080:80` maps port `8080` on my host machine to Apache's default port `80` inside the container.
- **Detached Mode:** `-d` runs the container in the background so the terminal stays free.
- **Container Lifecycle Commands:** I practiced managing the full container lifecycle using `docker build`, `docker run`, `docker ps` (to check active containers), `docker ps -a` (to inspect both running and stopped/exited containers), `docker stop`, `docker rm`, and `docker rmi`.

## Day 3: Docker Volumes

Instead of rebuilding the image after every change, I mounted my project folder into the official Apache image:

```bash
docker run -d --name lrn-volumes-ctrn -p 8080:80 -v $(pwd):/usr/local/apache2/htdocs/ httpd
```

- `-v` links my folder to Apache's web root, so edits show up on refresh.
- No rebuild or restart is needed.
