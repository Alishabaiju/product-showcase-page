# 👜 Luxury Bags Collection - Setup & Viewing Instructions

## Step-by-Step Guide to View Your Product Showcase Page

### Prerequisites
- Node.js installed on your computer (Download from: https://nodejs.org/)
- npm (comes with Node.js)

---

## 📋 Step 1: Open Terminal/Command Prompt

**For Windows:**
- Press `Windows Key + R`
- Type `cmd` or `powershell` and press Enter
- OR right-click in your project folder and select "Open in Terminal"

**For Mac/Linux:**
- Press `Cmd + Space` (Mac) or `Ctrl + Alt + T` (Linux)
- Type `Terminal` and press Enter

---

## 📂 Step 2: Navigate to Your Project Folder

In the terminal, type:
```bash
cd "C:\Users\alish\OneDrive\Desktop\product showcase"
```

**Note:** Make sure you're in the correct folder. You should see files like `package.json`, `index.html`, and a `src` folder.

---

## 📦 Step 3: Install Dependencies

This will download all the necessary packages (React, Vite, etc.):

```bash
npm install
```

**What to expect:**
- You'll see a progress bar downloading packages
- This may take 1-3 minutes
- Wait until you see "added X packages" message
- If you see any errors, make sure you have Node.js installed

---

## 🚀 Step 4: Start the Development Server

Once installation is complete, start the server:

```bash
npm run dev
```

**What to expect:**
- You'll see a message like: `Local: https://localhost:5173`
- The server is now running with **HTTPS (secure connection)**!

---

## 🌐 Step 5: Open in Your Browser

1. **Copy the URL** from the terminal (usually `https://localhost:5173`)
2. **Open your web browser** (Chrome, Firefox, Edge, etc.)
3. **Paste the URL** in the address bar and press Enter

**🔒 Security Note:** 
- Your browser may show a warning about the certificate being "not secure" or "untrusted"
- This is **NORMAL** for development servers with self-signed certificates
- Click **"Advanced"** → **"Proceed to localhost"** (or similar option)
- This is safe because it's running on your own computer

**OR** simply:
- Press `Ctrl + Click` (Windows) or `Cmd + Click` (Mac) on the URL in the terminal
- It will open automatically!

---

## ✅ Step 6: View Your Luxury Bags Collection!

You should now see:
- ✨ Beautiful header with "Luxury Bags Collection"
- 🛍️ 6 premium bag products displayed in a grid
- 📦 Delivery dates for each product
- 💰 Prices with discounts
- ⭐ Ratings and reviews
- 📏 Size, color, and material information
- 🛒 Shopping cart icon in the header

---

## 🎯 Features You Can Test:

1. **Hover over products** - See smooth animations and quick view button
2. **Click "Add to Cart"** - See the cart counter increase
3. **View product details** - Each card shows:
   - Delivery date
   - Size dimensions
   - Color options
   - Material type
   - Stock status
   - Warranty information

---

## 🛑 To Stop the Server

When you're done viewing:
- Go back to the terminal
- Press `Ctrl + C` (Windows/Linux) or `Cmd + C` (Mac)
- Type `Y` if asked to confirm

---

## 🔄 To View Again Later

Just run this command:
```bash
npm run dev
```

Then open `https://localhost:5173` in your browser (remember to accept the security certificate if prompted)!

---

## ❓ Troubleshooting

### Problem: "npm is not recognized"
**Solution:** Install Node.js from https://nodejs.org/

### Problem: "Port already in use"
**Solution:** 
- Stop any other running servers
- Or change the port in `vite.config.js`

### Problem: Page shows blank/errors
**Solution:**
- Make sure you ran `npm install` first
- Check the terminal for error messages
- Try refreshing the browser (F5)

### Problem: Images not loading
**Solution:**
- Check your internet connection
- Images are loaded from Unsplash (online service)

### Problem: Browser shows "Not Secure" or certificate warning
**Solution:**
- This is normal for development HTTPS with self-signed certificates
- Click "Advanced" → "Proceed to localhost" or "Accept the Risk"
- The connection is still encrypted and secure for local development

---

## 📱 Viewing on Mobile/Other Devices

1. Find your computer's IP address:
   - Windows: Run `ipconfig` in terminal, look for "IPv4 Address"
   - Mac/Linux: Run `ifconfig` in terminal
2. In the terminal, you'll see a "Network" URL like `https://192.168.x.x:5173`
3. Open this URL on your phone/tablet (must be on same WiFi network)
4. Accept the security certificate warning on your mobile device (safe for local development)

---

## 🎨 What's Included:

✅ **6 Premium Bag Products:**
- Classic Leather Tote Bag
- Designer Crossbody Bag
- Luxury Backpack Purse
- Elegant Clutch Bag
- Vintage Shoulder Bag
- Modern Messenger Bag

✅ **Product Information:**
- Prices (with original prices for discounts)
- Delivery dates (calculated automatically)
- Size dimensions
- Color options
- Material type
- Stock status
- Ratings & reviews
- Warranty information

✅ **Interactive Features:**
- Shopping cart counter
- Hover effects on products
- Quick view overlay
- Add to cart functionality
- Responsive design (works on mobile too!)

---

## 🎉 You're All Set!

Enjoy exploring your Luxury Bags Collection showcase page!

For any issues, check the terminal for error messages or refer to the troubleshooting section above.

