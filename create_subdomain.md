# Creating a Subdomain with Namecheap and Nginx

A step-by-step guide to routing a subdomain via Namecheap DNS, configuring an Nginx server block from scratch, and securing the site with HTTPS.

> **Note:** Replace `demo.sahanaya.net` with your actual subdomain throughout this guide.

---

## Phase 1: Point the Subdomain to Your Server (Namecheap)

Before Nginx can serve a subdomain, the internet needs to know which server IP address owns that subdomain.

1. **Open DNS Settings:** Log into Namecheap, go to **Domain List**, and click **Manage** next to your domain (`sahanaya.net`).
2. **Navigate to Host Records:** Click the **Advanced DNS** tab at the top.
3. **Create an A Record:** Under **Host Records**, click **Add New Record** and enter the following values:
   * **Type:** `A Record` *(Maps a domain name directly to an IPv4 address)*
   * **Host:** The subdomain prefix only *(e.g., enter `demo` to create `demo.sahanaya.net`)*
   * **Value:** Your server's public IPv4 address
   * **TTL:** `Automatic` *(Controls how long DNS resolvers cache the record)*
4. **Save:** Click the green checkmark to save the record.

---

## Phase 2: Prepare the Web Directory (Linux Server)

Create a dedicated folder to store the files for this subdomain and set standard permissions so you can edit files and Nginx can read them.

1. **Create the directory:**
   ```bash
   sudo mkdir -p /var/www/demo.sahanaya.net
   ```

2. **Set ownership and permissions:**
   ```bash
   sudo chown -R $USER:$USER /var/www/demo.sahanaya.net
   sudo chmod -R 755 /var/www/demo.sahanaya.net
   ```

   <details>
   <summary><strong>Teaching Note: How <code>chown</code> and <code>chmod 755</code> work together</strong></summary>

   * **`sudo chown -R $USER:$USER ...`** transfers ownership of the folder from `root` to your current user (`$USER`), allowing you to create and edit files without needing `sudo` every time.
   * **`sudo chmod -R 755 ...`** sets read/write/execute permissions (`7` = `rwx` for the owner; `5` = `r-x` for the group and everyone else). Because Nginx runs as the `www-data` user (part of "everyone else"), the `5` (`r-x`) ensures Nginx can read and serve your web files without being able to modify them.
   </details>

3. **Create a test webpage:**
   ```bash
   echo "<h1>Hello from demo.sahanaya.net</h1>" > /var/www/demo.sahanaya.net/index.html
   ```

---

## Phase 3: Create the Nginx Configuration from Scratch

Nginx uses **server blocks** to route incoming traffic based on the requested domain name.

1. **Create a new configuration file:**
   ```bash
   sudo nano /etc/nginx/sites-available/demo.sahanaya.net
   ```

2. **Write the server block:** Paste the following clean HTTP configuration into the file:
   ```nginx
   server {
       # Listen on standard HTTP port 80
       listen 80;
       listen [::]:80;

       # The subdomain this block responds to
       server_name demo.sahanaya.net;

       # Where the website files live
       root /var/www/demo.sahanaya.net;
       index index.html;

       # Serve requested files or return a 404 Not Found error
       location / {
           try_files uri uri/ =404;
       }
   }
   ```

3. **Save and exit `nano`:** Press `Ctrl + O`, then `Enter`, then `Ctrl + X`.

---

## Phase 4: Enable and Activate the Site

Nginx separates available configurations (`sites-available`) from live ones (`sites-enabled`) using symbolic links.

1. **Link the configuration to enable it:**
   ```bash
   sudo ln -s /etc/nginx/sites-available/demo.sahanaya.net /etc/nginx/sites-enabled/
   ```

2. **Test the configuration for syntax errors:**
   ```bash
   sudo nginx -t
   ```
   > Ensure the output reads `syntax is ok` and `test is successful` before proceeding.

3. **Reload Nginx to apply changes:**
   ```bash
   sudo systemctl reload nginx
   ```

---

## Phase 5: Secure the Subdomain with HTTPS (Certbot)

Once `http://sahanaya.net` loads in a browser, use Certbot to automatically obtain a free SSL certificate and update your Nginx file to enforce HTTPS.

1. **Run Certbot:**
   ```bash
   sudo certbot --nginx -d demo.sahanaya.net
   ```

2. **Verify:** Visit `https://sahanaya.net` in your browser to confirm the padlock icon appears.
