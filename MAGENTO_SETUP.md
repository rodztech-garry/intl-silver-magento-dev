# Magento 2 Cloud Setup Guide 
## Using GitHub Codespaces + Mark Shust's docker-magento

Follow these steps exactly in order. This will give you a full, working Magento 2 store
running in the cloud in roughly 15-20 minutes.

---

## STEP 1 — Upload this project to GitHub

If you have not already done so:

1. Go to https://github.com/new and create a **new public or private repository**.
2. Name it something like `intl-silver-magento-dev`.
3. Open Terminal on your Mac and run:
   ```bash
   cd /Users/garry-acha/Desktop/Internatiional-silver-landing-page-ai-assisted
   git init
   git add .
   git commit -m "Initial landing page + Codespaces config"
   git branch -M main
   git remote add origin https://github.com/YOUR_GITHUB_USERNAME/intl-silver-magento-dev.git
   git push -u origin main
   ```
   *(Replace YOUR_GITHUB_USERNAME with your actual Github username)*

---

## STEP 2 — Open the Repository in GitHub Codespaces

1. Go to your repository on GitHub.
2. Click the green **"< > Code"** button.
3. Click the **"Codespaces"** tab.
4. Click **"Create codespace on main"**.
5. When prompted for machine type, select **"4-core · 16GB RAM · 32GB"**.

> **Wait** — the Codespace will open automatically in your browser.  
> A VS Code-like editor will appear in the browser. This is your cloud machine!

---

## STEP 3 — Install Magento Using docker-magento

Once the Codespace is open, a terminal will be at the bottom of your screen.  
Click on it and run this single command:

```bash
curl -s https://raw.githubusercontent.com/markshust/docker-magento/master/lib/onelinesetup \
  | bash -s -- magento.test community 2.4.7
```

> This single command will:
> - Download and configure Docker containers (Web, PHP, MySQL, Redis, Elasticsearch)
> - Download Magento Open Source 2.4.7
> - Run the Magento installer
> - Set up the Admin panel
> 
> **This takes 10–20 minutes.** Wait for it to finish fully.

---

## STEP 4 — Get Your Admin Credentials

After the installation finishes, the terminal will print your Magento Admin credentials.  
**Save these immediately!** They look like:

```
Magento Admin URI:  /admin
Admin Username:     admin
Admin Password:     [auto-generated]
```

---

## STEP 5 — Access Your Magento Store

In the Codespace, your ports are auto-forwarded so you can access the store.

1. In the VS Code sidebar, click the **"PORTS"** tab (or press `Ctrl+Shift+P` → "Ports: Focus on Ports View").
2. Find Port **80** and click the **Globe icon** to open it in your browser.
3. Your Magento store is now live in your browser! 🎉

To access the Admin Panel, add `/admin` to the URL.

---

## STEP 6 — Upload Your Custom Template File

In the Codespace terminal, run these commands to copy your custom `.phtml` template
into the correct Magento theme directory:

```bash
# Create the directory if it doesn't exist
mkdir -p src/app/design/frontend/Magento/luma/Magento_CatalogWidget/templates/product/widget/content/

# Copy our custom template into the theme
cp custom_landing_grid.phtml src/app/design/frontend/Magento/luma/Magento_CatalogWidget/templates/product/widget/content/

# Flush the cache so Magento picks up the new template
bin/magento cache:flush
```

> **Note:** If your live site uses a custom theme (not the default Luma theme),
> replace `Magento/luma` with `YourVendor/YourThemeName`.

---

## STEP 7 — Create the Landing Page in Magento Admin

1. Log in to Magento Admin (`/admin`).
2. Go to **Content > Elements > Pages**.
3. Click **"Add New Page"**.
4. Give it a title (e.g., "Sterilized Jewelry Landing Page").
5. In the **Content** tab, switch WYSIWYG to **"Insert Widget"**.
6. Paste all the CSS and HTML from your `test-landing-page.html` file (**between the copy markers**).
7. For the product grid section, click **"Insert Widget"**:
   - Widget Type: **Catalog Products List**
   - Template: select **custom_landing_grid.phtml**
   - Conditions: set to your category or specific SKUs
8. Click **Save**.

---

## Done! 🎉

Your full Magento store with the custom landing page and dynamic product grid is running.

