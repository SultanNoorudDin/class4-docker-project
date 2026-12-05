```markdown
# Containerizing & Deploying a Flask App on AWS EC2

Hands-on deployment of a Python Flask web application (`flask-app:1.0`) inside a Docker container on an Ubuntu AWS EC2 instance (`ec2-32-237-96-206.ap-southeast-2.compute.amazonaws.com`), running alongside an existing Nginx container (`web` on port `8080`)[cite: 2, 3].

- **LinkedIn Walkthrough:** [https://lnkd.in/p/gCGVvPEi](https://lnkd.in/p/gCGVvPEi)

## Project Structure

```text
flask-app/
├── app.py
├── requirements.txt
└── Dockerfile

```

### Files

**`app.py`**

```python
from flask import Flask

app = Flask(__name__)

@app.route("/")
def home():
    return "Hello from Flask in Docker!"

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)

```

**`requirements.txt`**

```text
Flask==3.0.3

```

**`Dockerfile`**

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 5000
CMD ["python", "app.py"]

```

## Deployment Steps

1. **Create the project folder and files:**
```bash
mkdir -p ~/flask-app && cd ~/flask-app

```


Create `app.py`, `requirements.txt`, and `Dockerfile` inside `~/flask-app`.
2. **Build the Docker image:**
```bash
docker build -t flask-app:1.0 .

```


3. **Run the container on port `5000`:**
```bash
docker run -d -p 5000:5000 --name flask-web flask-app:1.0
docker ps

```


4. **Configure EC2 Security Group inbound rules:**
Ensure the security group attached to the EC2 instance allows inbound TCP traffic from `0.0.0.0/0` on the ports you expose (such as `22`, `80`, `443`, `5000`, and `8080`).


5. **Verify locally and in the browser:**
```bash
curl http://localhost:5000

```


Then open `http://32.237.96.206:5000` in a browser to see `"Hello from Flask in Docker!"`.



## Troubleshooting & Lessons Learned

* **Docker socket permission & shell group refresh:** Running `docker` without `sudo` initially failed with `permission denied` on `/var/run/docker.sock` until `ubuntu` was added to the `docker` group (`sudo usermod -aG docker $USER`) and a fresh login shell (`exec su -l $USER` or reconnecting SSH) loaded the updated group list.
* **Security group & port matching:** External access requires matching host port mappings (`-p 8080:80` for `nginx`, `-p 5000:5000` for `flask-web`) with open inbound rules on the security group actually attached to the EC2 instance.


* **Code syntax & image rebuilds:** Missing indentation or typos like `Flask(name)` / `name == "main"` instead of `__name__` / `"__main__"` caused immediate container exits, and forgetting to rebuild `flask-app:1.0` after editing `app.py` left older code in the image. Always rebuild (`docker build -t flask-app:1.0 .`) and recreate the container (`docker rm -f flask-web` + `docker run ...`) after code changes.

## Screenshots

### Browser Verification

### Terminal Build, Container Status & Local Curl

### EC2 Security Group Inbound Rules

```

```
