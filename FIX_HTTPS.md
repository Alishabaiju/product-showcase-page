# 🔒 Fix HTTPS Connection Issue

## Problem
You're seeing: `ERR_SSL_VERSION_OR_CIPHER_MISMATCH` or "Unsupported protocol"

## Solution - Follow These Steps:

### Step 1: Stop the Current Server
- Go to your terminal
- Press `Ctrl + C` to stop the server

### Step 2: Install the HTTPS Plugin
Run this command:
```bash
npm install --save-dev @vitejs/plugin-basic-ssl
```

### Step 3: Restart the Server
```bash
npm run dev
```

### Step 4: Clear Browser Cache (Important!)
1. **Chrome/Edge:** Press `Ctrl + Shift + Delete` → Clear cached images and files
2. **Firefox:** Press `Ctrl + Shift + Delete` → Clear cache
3. Or use **Incognito/Private mode** to test

### Step 5: Open the Site
- Go to `https://localhost:5173`
- You may still see a warning - click **"Advanced"** → **"Proceed to localhost"**

---

## Alternative: Use HTTP (If HTTPS Still Doesn't Work)

If you continue having issues, you can temporarily use HTTP:

1. Edit `vite.config.js`
2. Remove or comment out the `https: true` line
3. Restart server
4. Use `http://localhost:5173` instead

---

## Why This Happens

The error occurs because Vite's basic HTTPS setup needs a proper SSL plugin. The `@vitejs/plugin-basic-ssl` plugin creates certificates that browsers can accept.


