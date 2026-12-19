# Deployment Guide: GitHub, cPanel & XAMPP (Zero Dependencies)

This guide explains how to deploy the **Fuldej Integrated Service Ltd** website using **GitHub + cPanel Git™ Version Control**, **direct cPanel File Manager upload**, or **local XAMPP**—without installing Node.js or running npm commands on your hosting server.

---

## 1. Pre-Built Zero-Dependency Output

The production build is **100% pre-compiled** and tracked directly in the repository:
- **Folder**: `dist/` (deployed automatically by `.cpanel.yml`)
- **ZIP File**: `fuldej-cpanel-xampp-ready.zip` (located in the project root, ready for direct upload)

You do **NOT** need Node.js, `npm install`, or build tools on your cPanel server or XAMPP computer.

---

## 2. Deploying via GitHub + cPanel Git™ Version Control

1. Push/sync this project to your GitHub repository.
2. Log into **cPanel** and open **Git™ Version Control**.
3. Click **Create**, paste your GitHub repository URL, choose a repository path (for example, `repositories/fuldej`), and finish cloning.
4. Open the **Manage** page for that repository, go to the **Pull or Deploy** tab:
   - Click **Update from Remote** to pull the latest commits from GitHub.
   - Click **Deploy HEAD Commit** to run `.cpanel.yml`.
5. The included `.cpanel.yml` automatically copies `dist/` and `dist/.htaccess` into `${HOME}/public_html/`.
   - If your host uses an addon domain or subdomain folder instead of `public_html`, update `DEPLOYPATH` in `.cpanel.yml` to that folder (for example, `/home/yourusername/fuldej.com.ng/`).

---

## 3. Direct Upload to cPanel (File Manager)

### Step 1: Upload the ZIP
1. Log into your **cPanel Account** (e.g. Truehost, Namecheap, etc.).
2. Open **File Manager** and navigate to **`public_html/`** (or your domain's document root).
3. Click **Upload** in the toolbar and upload `fuldej-cpanel-xampp-ready.zip` from the project root.

### Step 2: Extract in `public_html/`
1. Right-click `fuldej-cpanel-xampp-ready.zip` and choose **Extract**.
2. Confirm these items are directly inside `public_html/`:
   - `index.html`
   - `.htaccess`
   - `contact-submit.php`
   - `assets/` (CSS, JavaScript, photos, videos, and PDF documents)
   - `robots.txt` & `sitemap.xml`
3. Delete `fuldej-cpanel-xampp-ready.zip` from `public_html/` to save hosting space.

### Step 3: Visit Live Website
Open your domain in a browser:
```
https://fuldej.com.ng
```

---

## 4. Running Locally in XAMPP

1. Create a folder named **`fuldej`** inside your XAMPP `htdocs` directory (e.g. `C:\xampp\htdocs\fuldej\` on Windows or `/Applications/XAMPP/htdocs/fuldej/` on macOS).
2. Extract `fuldej-cpanel-xampp-ready.zip` (or copy the contents of `dist/`) into `htdocs/fuldej/`.
3. Open the **XAMPP Control Panel** and click **Start** next to **Apache**.
4. Open your browser to:
   ```
   http://localhost/fuldej/
   ```

---

## 5. Built-in Performance & Hosting Features

1. **Pre-Minified Production Bundles**:
   - Single optimized CSS and JavaScript bundles in `dist/assets/` with content hashes for safe long-term caching.
   - Relative asset paths (`./assets/...`) so the site works at both a root domain (`https://fuldej.com.ng`) and a subfolder (`http://localhost/fuldej/`).
2. **Apache Compression & Caching (`.htaccess`)**:
   - Gzip/Deflate compression for HTML, CSS, JavaScript, JSON, and SVG.
   - Long-term immutable caching for versioned assets, with `no-cache, must-revalidate` on `index.html` so updates appear immediately.
3. **Dual-Environment Routing (`.htaccess`)**:
   - Forces HTTPS on live `fuldej.com.ng`.
   - Skips SSL redirect on local XAMPP (`localhost`) to avoid local certificate errors.
   - SPA fallback routes requests cleanly to `index.html` without 404 errors.
4. **Contact Form Delivery**:
   - Posts to `contact-submit.php` to send inquiries directly to **`info@fuldej.com.ng`** via server mail on cPanel/XAMPP.
   - Includes email (`mailto:info@fuldej.com.ng`) and WhatsApp (`+234 903 098 6923`) fallback actions.
