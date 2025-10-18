# Ali’s Tech Lab — NGINX on EC2 (Amazon Linux 2023) with Route 53 DNS

This README documents the work completed for the networking assignment:

> Buy a domain (Cloudflare or Route 53), create an **EC2** instance running **NGINX** on **port 80**, and add an **A record** so the NGINX page is reachable via your domain.

---

## ✅ What’s live

- **Domain:** `alistechlab.click` (managed in AWS Route 53)
- **Subdomain:** `nginx.alistechlab.click` (CNAME → `alistechlab.click`)  <!-- If you used an A record, replace this line with: A → 50.17.97.179 -->
- **EC2:** `t3.micro` running **Amazon Linux 2023**
- **Public IPv4 (at setup time):** `50.17.97.179`
- **Web server:** **NGINX** listening on **port 80**
- **DNS:** Route 53 **A record** (apex) → `alistechlab.click → 50.17.97.179`
- **Verification:** `dig/nslookup/curl` show the correct IP and `HTTP/1.1 200 OK`

---

## 1) Architecture

![Route 53 to EC2 to NGINX architecture](docs/diagrams/nginx-ec2-route53.png)

Traffic is allowed by the EC2 **security group** (HTTP open to world, SSH limited to my IP).

---

## 2) Prerequisites

- AWS account with billing enabled
- Route 53 hosted zone for the domain
- SSH access (key pair) or **EC2 Instance Connect**
- CLI tools for validation (`dig`, `nslookup`, `curl`)

---

## 3) Steps Performed

### A) Domain registration & hosted zone (Route 53)

1. Route 53 → **Domains → Register domain** → purchased `alistechlab.click`.
2. Verified a **Public hosted zone** exists for `alistechlab.click` (created automatically on purchase, or created manually if needed).

### B) Launch EC2 (Amazon Linux 2023)

1. EC2 → **Launch instance**
   - **Name:** `nginx-lab`
   - **AMI:** **Amazon Linux 2023**
   - **Type:** **t3.micro** (Free-tier eligible)
   - **Key pair:** created/downloaded
   - **Networking / Security group (inbound):**
     - **HTTP (80)** → `0.0.0.0/0`
     - **SSH (22)** → *My IP only*
   - **Storage:** small gp3 volume (e.g., 8 GB)
   - **Auto-assign Public IPv4:** **Enabled**
2. *(Optional for a static address)* Allocate & **associate an Elastic IP**.  
   *For the assignment we used the auto-assigned public IP.*

### C) Install & start NGINX (on the instance)

Connect (either **EC2 Instance Connect** from the console, or SSH):

```bash
ssh -i /path/to/key.pem ec2-user@50.17.97.179
```

Install and enable NGINX:

```bash
sudo dnf update -y
sudo dnf install -y nginx
sudo systemctl enable --now nginx
```

(Optionally personalize the default page.)

```bash
sudo tee /usr/share/nginx/html/index.html >/dev/null <<'HTML'
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<title>Welcome to nginx! | Ali’s Tech Lab</title>
<style>
html { color-scheme: light dark; }
body { width: 35em; margin: 0 auto; font-family: Tahoma, Verdana, Arial, sans-serif; }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, the nginx web server is successfully installed and working. Further configuration is required.</p>

<p>For online documentation and support please refer to
<a href="http://nginx.org/">nginx.org</a>.<br/>
Commercial support is available at
<a href="http://nginx.com/">nginx.com</a>.</p>

<p><em>Thank you for using nginx.</em></p>

<hr/>

<h2>Ali’s Tech Lab</h2>
<p>
Domain: <a href="http://alistechlab.click">alistechlab.click</a><br/>
Subdomain: <a href="http://nginx.alistechlab.click">nginx.alistechlab.click</a><br/>
Platform: Amazon Linux 2023 on EC2 t3.micro<br/>
Serving from: <code>/usr/share/nginx/html</code> on port 80
</p>
</body>
</html>
HTML

sudo systemctl reload nginx
```

Quick local checks on the instance:

```bash
sudo ss -ltnp | grep :80        # NGINX listening
curl -I http://127.0.0.1        # HTTP/1.1 200 OK
```

### D) Create DNS A record (apex) in Route 53

Route 53 → **Hosted zones → alistechlab.click → Create record**

- **Record name:** *(leave blank for root/apex)*  
- **Record type:** **A – IPv4 address**  
- **Alias:** Off  
- **Value:** `50.17.97.179`  
- **TTL:** `60` (fast while testing; increase later)  
- **Routing policy:** Simple  
- **Create records**

### E) Add subdomain `nginx.alistechlab.click`

**Option 1 — CNAME (recommended for simplicity):**
- **Record name:** `nginx`
- **Type:** **CNAME**
- **Value:** `alistechlab.click`
- **TTL:** `60`

**Option 2 — A record (direct):**
- **Record name:** `nginx`
- **Type:** **A – IPv4 address**
- **Value:** `50.17.97.179`  *(or your Elastic IP)*
- **TTL:** `60`

> This project used **CNAME → alistechlab.click** for the subdomain.

---

## 4) Validation

From a laptop/terminal:

```bash
dig alistechlab.click
# 50.17.97.179

dig nginx.alistechlab.click
# 50.17.97.179  (after following CNAME → A resolution)

nslookup alistechlab.click
# Non-authoritative answer: Address: 50.17.97.179

nslookup nginx.alistechlab.click
# Non-authoritative answer: Name: nginx.alistechlab.click
# Aliases: alistechlab.click
# Address: 50.17.97.179

curl -I http://alistechlab.click
# HTTP/1.1 200 OK
# Server: nginx

curl -I http://nginx.alistechlab.click
# HTTP/1.1 200 OK
# Server: nginx
```

Then open both `http://alistechlab.click` **and** `http://nginx.alistechlab.click` in a browser and confirm the page loads.

---

## 5) Troubleshooting

- **No response on 80**
  - Security group must allow **HTTP (80)** from `0.0.0.0/0`.
  - Check service: `sudo systemctl status nginx` (start if needed).
- **DNS resolves but shows the old IP**
  - If the instance was stopped/started, the public IP may change.  
    Update the A record (or attach an **Elastic IP** to avoid changes).

---

## 6) Cost & Security Notes

- Keep the instance size at **micro**; keep EBS small (≤ 30 GB).
- Free Tier includes 750 instance hours/month. Public IPv4 also includes a Free Tier allowance for new accounts. Avoid **unattached** Elastic IPs.
- Restrict **SSH** to your IP; remove SSH access when not needed.

---

## 7) Change Log

- Registered `alistechlab.click` (Route 53).  
- Launched **EC2 (Amazon Linux 2023, t3.micro)**; opened SG rules (80/22).  
- Installed & enabled **NGINX**.  
- Created **A record** `alistechlab.click → 50.17.97.179`.  
- **Added subdomain** `nginx.alistechlab.click` (CNAME → `alistechlab.click`).  
- Validated with `dig`, `nslookup`, `curl`, and browser.
