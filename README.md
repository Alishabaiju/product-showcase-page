# 👜 Luxury Bags Collection

A modern, responsive luxury bags showcase page built with React, featuring Flexbox/Grid layouts, image cards, and smooth hover effects.

## Features

- ✅ Display of 6 premium bag products
- ✅ CSS Grid layout for responsive design
- ✅ Beautiful image cards with hover effects
- ✅ Smooth animations and transitions
- ✅ Mobile-responsive design
- ✅ Delivery date calculation
- ✅ Stock status indicators
- ✅ Product details (size, color, material)
- ✅ Ratings and reviews
- ✅ Shopping cart functionality
- ✅ Warranty information
- ✅ Discount badges

## Technologies Used

- **React** - UI library
- **Vite** - Build tool and dev server
- **CSS Grid** - Layout system
- **Flexbox** - Component alignment
- **CSS Transitions** - Hover effects and animations

## Getting Started

### Quick Start (Step-by-Step)

**📖 For detailed step-by-step instructions, see [SETUP_INSTRUCTIONS.md](./SETUP_INSTRUCTIONS.md)**

### Installation

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm run dev
```

3. Open your browser and navigate to the URL shown in the terminal (usually `https://localhost:5173`)

**🔒 Note:** The server runs with HTTPS (secure connection). Your browser may show a certificate warning - this is normal for development. Click "Advanced" → "Proceed to localhost" to continue.

### What You'll See

- **6 Premium Bag Products** with full details
- **Delivery Dates** - Automatically calculated
- **Product Information** - Size, color, material, stock status
- **Interactive Features** - Shopping cart, hover effects, quick view
- **Responsive Design** - Works on all devices

### Build for Production

```bash
npm run build
```

### Preview Production Build

```bash
npm run preview
```

## Project Structure

```
product-showcase/
├── index.html          # HTML entry point
├── package.json        # Dependencies and scripts
├── vite.config.js      # Vite configuration
├── src/
│   ├── main.jsx        # React entry point
│   ├── App.jsx         # Main component with product data
│   ├── App.css         # Styles with Grid/Flexbox and hover effects
│   └── index.css       # Global styles
└── README.md           # This file
```

## Key Features Explained

### CSS Grid Layout
The products are displayed using CSS Grid with `grid-template-columns: repeat(auto-fit, minmax(280px, 1fr))`, which automatically adjusts the number of columns based on available space.

### Hover Effects
- Cards lift up on hover (`transform: translateY(-8px)`)
- Images zoom in slightly (`transform: scale(1.1)`)
- Enhanced shadow for depth
- Button scale animation

### Responsive Design
The layout adapts to different screen sizes:
- Desktop: Multiple columns
- Tablet: 2-3 columns
- Mobile: Single column

## Product Features

Each product card displays:
- **Price** - Current and original (if on sale)
- **Delivery Date** - Calculated based on delivery days
- **Size** - Dimensions in inches
- **Color** - Available color options
- **Material** - Bag material type
- **Stock Status** - In Stock / Low Stock / Out of Stock
- **Rating** - Star rating with review count
- **Warranty** - Warranty period included
- **Category** - Bag type (Tote, Crossbody, etc.)

## Learning Objectives

This project helps you practice:
- React component structure and state management
- CSS Grid and Flexbox layouts
- Hover effects and transitions
- Responsive design principles
- Component mapping with arrays
- Date calculations and formatting
- Conditional rendering
- Interactive UI elements

