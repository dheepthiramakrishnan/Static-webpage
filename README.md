# Hosting this on Azure

This is a single self-contained `index.html` (no build step, no dependencies to install). Two easy ways to host it on Azure:

## Option A — Azure Static Web Apps (recommended, free tier available)

**Via the Azure Portal (no CLI needed):**
1. Put `index.html` in a GitHub repo (even a new empty one works).
2. In the [Azure Portal](https://portal.azure.com), create a new resource → search **"Static Web App"** → Create.
3. Sign in with GitHub, pick your repo/branch.
4. Build details:
   - App location: `/`
   - Api location: *(leave blank)*
   - Output location: *(leave blank)*
5. Click **Review + Create**. Azure adds a GitHub Actions workflow to your repo automatically — every push redeploys the site.
6. Your site is live at `https://<random-name>.azurestaticapps.net` within a minute or two.

**Via CLI**, if you have the Azure CLI installed and are logged in (`az login`):
```bash
az staticwebapp create \
  --name my-portfolio \
  --resource-group my-resource-group \
  --source https://github.com/<you>/<repo> \
  --location "Central US" \
  --branch main \
  --app-location "/" \
  --login-with-github
```

## Option B — Azure Blob Storage static website (simplest for a single file, pay-as-you-go)

```bash
# 1. Create a storage account (skip if you already have one)
az storage account create --name mystaticsite --resource-group my-resource-group --sku Standard_LRS

# 2. Turn on static website hosting
az storage blob service-properties update \
  --account-name mystaticsite \
  --static-website \
  --index-document index.html

# 3. Upload the file
az storage blob upload \
  --account-name mystaticsite \
  --container-name '$web' \
  --name index.html \
  --file index.html

# 4. Get the public URL
az storage account show -n mystaticsite -g my-resource-group --query "primaryEndpoints.web" -o tsv
```

For a custom domain + free HTTPS, put **Azure CDN** or **Azure Front Door** in front of the storage endpoint (Static Web Apps gives you free HTTPS + custom domains out of the box, so Option A is less setup overall).

## Before you deploy
Swap the placeholder email/GitHub/LinkedIn links in the **Contact** section (`#contact`, near the bottom of `index.html`) for your real ones.
