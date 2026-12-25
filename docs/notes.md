# Project Development Notes

## 1. Docker Build Issue

During the Docker build process, I faced an error when running `npm ci`.

The error indicated that the package `yaml@2.9.1` was missing from the `package-lock.json` file.

## 2. How I Solved It

I updated the `package-lock.json` file using the same Node.js version used in the Docker build environment.

I ran the following command:

```bash
docker run --rm -v "${PWD}:/app" -w /app node:22-alpine npm install --package-lock-only
```

Then, I rebuilt the Docker image:

```bash
docker compose build --no-cache
```

The build completed successfully.

## 3. Ubuntu and Docker Deployment

I used the Ubuntu Playground provided by iximiuz Labs to practice deploying the project.

I verified the operating system and checked whether Git was installed.

Docker was not initially installed, so I installed it using:

```bash
sudo apt-get update
sudo apt-get install -y docker.io
```

I started the Docker service and verified the installation by running the Hello World container:

```bash
sudo service docker start
sudo docker run hello-world
```

I also installed Docker Compose:

```bash
sudo apt-get update
sudo apt-get install -y docker-compose-v2
```

## 4. Cloning, Building, and Running the Project

I cloned the GitHub repository:

```bash
git clone https://github.com/basharswerih-a11y/TodoList-Docker.git
cd TodoList-Docker
```

I built the Docker image:

```bash
sudo docker compose build
```

I started the application:

```bash
sudo docker compose up -d
```

I verified that the container was running:

```bash
sudo docker compose ps
```

The container was running, and the application was accessible through port 3000.

I checked the local response using:

```bash
curl -I http://localhost:3000
```

The server returned `HTTP/1.1 200 OK`, confirming that the application was responding successfully.

I exposed port 3000 through the playground interface and opened the website in a browser.

## 5. What I Learned

- How to write a Dockerfile for a React application.
- How to build and run Docker containers.
- How to use Docker Compose.
- How to install and verify Docker on Ubuntu.
- How to clone a GitHub repository on a Linux environment.
- How to troubleshoot Docker build errors.
- How to verify a running container and test an HTTP response.
- Why `package-lock.json` must be synchronized with `package.json`.
- How to expose an application port for browser access.

## 6. GitHub

Repository: https://github.com/basharswerih-a11y/TodoList-Docker

## 7. Production Deployment on Render

The project was deployed on Render using the GitHub repository.

**Production URL:** https://todolist-docker-6cc9.onrender.com

The website was opened successfully in a browser.

Render is a cloud hosting platform, and its free service may sleep after inactivity. This deployment is separate from the Ubuntu Docker deployment.

## 8. Ubuntu Playground Limitations

The Ubuntu environment was provided by iximiuz Labs as a temporary playground.

The Docker deployment was tested successfully, but the playground is not a permanent VPS. Its availability and stored data may be limited by the playground session.

If a permanent VPS is required by the instructor, a separate VPS deployment may still be necessary.

## 9. Screenshots

The deployment screenshots are saved in:

`docs/screenshots/`

The screenshots include:

- `docker-verification.png` — Docker Hello World verification.
- `docker-build.png` — Successful Docker image build.
- `docker-container-running.png` — Running Docker container.
- `production-vps.png` — Application opened in a browser through the exposed playground port.

The Render production screenshot is also available as:

`docs/screenshots/production.png`
