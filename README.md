# Nova website

A responsive dark-themed website starter. This package is a regular website; it does not include proxy or URL-fetching functionality.

## Run locally

1. Install Node.js 18 or newer.
2. Open a terminal in this folder.
3. Run `npm install`.
4. Run `npm start`.
5. Visit `http://localhost:3000`.

## Deploy to Render

1. Create a GitHub repository and upload these files.
2. In Render, choose **New +** → **Web Service** and connect the repository.
3. Choose **Node** as the runtime.
4. Set the build command to `npm install`.
5. Set the start command to `npm start`.
6. Deploy. Render will provide a public `onrender.com` address.

## Connect a domain you own (BYOD)

1. In your Render service, open **Settings** → **Custom Domains**.
2. Add the domain or subdomain you own, such as `www.example.com`.
3. Render will show the exact DNS record(s) required for your service.
4. Sign in to the company where you manage your domain and add those records exactly as Render displays them.
5. Return to Render and wait for DNS verification and HTTPS certificate provisioning.

DNS values vary by service and domain, so use the values shown in your own Render dashboard. A dedicated IP is not normally required for a custom domain; DNS points your domain to the hosting provider.
