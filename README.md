# Website Monitoring and Recovery

## Project Description

This project demonstrates how to implement an automated monitoring and recovery system for a web application hosted in a Docker container on a Linode cloud server. The Python script is designed to:

- Monitor the health of an NGINX website running in a Docker container
- Send an email alert when the website is down
- Automatically restart the Docker container if the application becomes unresponsive
- Reboot the Linode server and restart the container if needed

This project was developed based on the lessons from the TechWorld with Nana course, specifically Lessons 13–15.

---

## Technologies Used

- Python
- Linode Cloud Platform
- Docker
- Linux (Ubuntu)
- Paramiko (SSH)
- Boto3 (for AWS-based projects)
- `requests`, `smtplib`, `schedule`, and `os` Python modules

---

## Steps Overview

### 1. Infrastructure Setup

- Created a new Linode instance (Ubuntu distribution)
- Installed Docker inside the server

```bash
apt-get update && apt-get install docker.io -y
systemctl start docker && systemctl enable docker
```

- Ran an NGINX container on port 8080

```bash
docker run -d -p 8080:80 nginx
```

---

### 2. Initial Application Monitoring Script

Created `monitor-website.py` in PyCharm with the following minimal implementation:

```python
import requests
response = requests.get('http://<your-linode-ip>:8080/')
print(response)
```

Upon running:

```
<Response [200]>
```

This confirms that the application is reachable and healthy (2xx = success).

---

### 3. Enhanced Monitoring and Recovery Script

Implemented full monitoring and recovery in `monitor-website.py`:

```python
import smtplib
import os
import paramiko
import linode_api4
import time
import schedule
import requests

EMAIL_ADDRESS = os.environ.get('EMAIL_ADDRESS')
EMAIL_PASSWORD = os.environ.get('EMAIL_PASSWORD')
LINODE_TOKEN = os.environ.get('LINODE_TOKEN')

# Linode Instance ID must be customized for your server
LINODE_INSTANCE_ID = 81365800
LINODE_HOSTNAME = '172.235.130.117'  # change to your IP
CONTAINER_ID = 'f740598470c1'
SSH_KEY_PATH = '/Users/stevenlaskin/.ssh/id_ed25519.pub'


def restart_server_and_container():
    print('Rebooting the server...')
    client = linode_api4.LinodeClient(LINODE_TOKEN)
    nginx_server = client.load(linode_api4.Instance, LINODE_INSTANCE_ID)
    nginx_server.reboot()

    while True:
        nginx_server = client.load(linode_api4.Instance, LINODE_INSTANCE_ID)
        if nginx_server.status == 'running':
            time.sleep(5)
            restart_container()
            break


def send_notification(email_msg):
    print('Sending an email...')
    with smtplib.SMTP('smtp.gmail.com', 587) as smtp:
        smtp.starttls()
        smtp.ehlo()
        smtp.login(EMAIL_ADDRESS, EMAIL_PASSWORD)
        message = f"Subject: SITE DOWN\n{email_msg}"
        smtp.sendmail(EMAIL_ADDRESS, EMAIL_ADDRESS, message)


def restart_container():
    print('Restarting the application...')
    ssh = paramiko.SSHClient()
    ssh.set_missing_host_key_policy(paramiko.AutoAddPolicy())
    ssh.connect(hostname=LINODE_HOSTNAME, username='root', key_filename=SSH_KEY_PATH)
    stdin, stdout, stderr = ssh.exec_command(f'docker start {CONTAINER_ID}')
    print(stdout.readlines())
    ssh.close()


def monitor_application():
    try:
        response = requests.get(f'http://{LINODE_HOSTNAME}.ip.linodeusercontent.com:8080/')
        if response.status_code == 200:
            print('Application is running successfully!')
        else:
            print('Application Down. Fix it!')
            msg = f'Application returned {response.status_code}'
            send_notification(msg)
            restart_container()
    except Exception as ex:
        print(f'Connection error happened: {ex}')
        msg = 'Application not accessible at all'
        send_notification(msg)
        restart_server_and_container()


schedule.every(5).minutes.do(monitor_application)

while True:
    schedule.run_pending()
```

### Sample Output:

```
Application is running successfully!
```

---

## Key Concepts and Takeaways

- Using Python `requests` for endpoint validation
- Handling exceptions with `try/except`
- Reading credentials from environment variables with `os.environ.get()`
- Sending email alerts using `smtplib`
- Connecting and executing remote SSH commands using `paramiko`
- Rebooting Linode instances with the `linode_api4` SDK
- Automating checks using `schedule.every(5).minutes`

### Best Practices from Nana:

- Never store credentials in your source code. Use environment variables.
- Use `with` statements for managing resources like SMTP sessions.
- Automate recovery logic where feasible to minimize downtime.
- Extend the script to visualize status in a web UI (future enhancement).

---

## How to Run This Project

1. Install dependencies:

```bash
pip install requests schedule paramiko linode_api4
```

2. Set environment variables:

```bash
export EMAIL_ADDRESS='your_email@example.com'
export EMAIL_PASSWORD='your_app_password'
export LINODE_TOKEN='your_linode_api_token'
```

3. Run the script:

```bash
python3 monitor-website.py
```

---

## Future Enhancements

- Add support for multiple containers or endpoints
- Implement a Flask web UI to display app status
- Use encrypted secret managers (e.g., AWS Secrets Manager)

---

## Author

Steven Laskin (@shlaskin101)
Based on training by TechWorld with Nana
