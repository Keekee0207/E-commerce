# LUXE - Modern E-Commerce Website

A fully functional, responsive e-commerce shopping website built with pure HTML, CSS, and JavaScript. Features a luxurious design aesthetic with complete shopping cart functionality, product filtering, checkout process, and order management.



## 🌟 Features

### Core Functionality
- **Homepage with Hero Section** - Eye-catching landing page with featured products and promotional banners
- **Product Catalog** - Complete product listing with grid layout
- **Advanced Filtering** - Filter by category, price range, and search functionality
- **Product Detail Pages** - Detailed product views with image galleries, size/color selection
- **Shopping Cart** - Full cart management with quantity controls and real-time total calculation
- **Checkout System** - Multi-step checkout form with validation for billing and shipping
- **Order History** - Track past orders with status updates
- **Customer Reviews** - Dynamic star ratings and customer feedback sections
- **Promotional Popup** - Welcome modal with discount codes

### User Experience
- 🎨 **Elegant Design** - Luxury aesthetic with premium typography
- 📱 **Fully Responsive** - Optimized for mobile, tablet, and desktop
- ⚡ **Smooth Animations** - Polished transitions and hover effects
- 🔍 **Real-time Search** - Instant product search results
- 💾 **Persistent Data** - Cart and orders saved in localStorage
- 🎯 **Easy Navigation** - Intuitive dropdown menus and navigation

## 🚀 Demo

Simply open `ecommerce-website.html` in any modern web browser to see the website in action.

## 📋 Requirements

- Modern web browser (Chrome, Firefox, Safari, Edge)
- No server or backend required - runs entirely in the browser
- No installation or dependencies needed

## 🛠️ Technologies Used

- **HTML5** - Semantic markup and structure
- **CSS3** - Advanced styling with:
  - CSS Grid & Flexbox for layouts
  - CSS Variables for theming
  - CSS Animations and Transitions
  - Media Queries for responsiveness
- **JavaScript (ES6+)** - Client-side functionality:
  - DOM Manipulation
  - LocalStorage for data persistence
  - Event handling
  - Dynamic content rendering

## 📁 Project Structure

```
ecommerce-website/
│
├── ecommerce-website.html    # Single-file application (all code included)
│
└── README.md                  # Project documentation
```

## 🎯 Key Features Breakdown

### 1. Homepage
- Animated hero section with parallax effect
- Featured products grid
- Promotional banner
- Call-to-action buttons

### 2. Product Catalog
- **Filter Sidebar:**
  - Search by product name
  - Filter by category (Men's, Women's, Accessories, Shoes)
  - Filter by price range
  - Multiple filter combinations
- **Product Grid:**
  - Responsive card layout
  - Product images, titles, prices
  - Star ratings and review counts
  - "Add to Cart" functionality
  - Sale badges and labels

### 3. Product Detail Page
- **Image Gallery:**
  - Large main product image
  - Thumbnail carousel
  - Click to switch images
- **Product Options:**
  - Size selector (XS, S, M, L, XL)
  - Color selector with visual swatches
- **Actions:**
  - Add to Cart
  - Buy Now (direct checkout)
- **Customer Reviews:**
  - Star ratings
  - Review text and dates
  - Reviewer names

### 4. Shopping Cart
- **Cart Items Display:**
  - Product images and details
  - Size and color selections
  - Quantity controls (+/-)
  - Remove item option
- **Order Summary:**
  - Subtotal calculation
  - Shipping costs (Free over $100)
  - Tax calculation (8%)
  - Grand total
  - Sticky sidebar on desktop

### 5. Checkout Process
- **Billing Information:**
  - First name, last name
  - Email, phone number
  - Form validation
- **Shipping Address:**
  - Street address
  - City, state, ZIP code
  - Country selection
- **Payment Method:**
  - Card number (16 digits)
  - Expiry date (MM/YY)
  - CVV (3 digits)
  - Real-time validation

### 6. Order History
- List of all placed orders
- Order number and date
- Order status (Processing/Delivered)
- Order items with images
- Total amount

### 7. Promotional Features
- Welcome popup modal with discount code
- Promotional banner at top
- Sale badges on products
- Dynamic pricing display

## 🎨 Design System

### Color Palette
```css
Primary: #1a1a1a (Black)
Secondary: #d4af37 (Gold)
Accent: #c9a961 (Light Gold)
Background Light: #fafafa
Background Dark: #0f0f0f
Text Dark: #1a1a1a
Text Light: #ffffff
Text Muted: #666666
Border: #e0e0e0
```

### Typography
- **Display Font:** Cormorant Garamond (Serif) - For headings and luxury feel
- **Body Font:** Outfit (Sans-serif) - For readability and modern look

### Responsive Breakpoints
- Desktop: 1024px and above
- Tablet: 768px - 1023px
- Mobile: Below 768px

## 📱 Responsive Design

The website automatically adapts to different screen sizes:

- **Desktop (1024px+)**
  - Full navigation menu
  - Multi-column layouts
  - Sticky sidebars
  - Large product images

- **Tablet (768px - 1023px)**
  - Adjusted grid columns
  - Stacked layouts where needed
  - Touch-friendly elements

- **Mobile (< 768px)**
  - Hamburger menu navigation
  - Single column layouts
  - Optimized touch targets
  - Simplified forms

## 🔧 Customization

### Adding New Products

Modify the `products` array in the JavaScript section:

```javascript
const products = [
    {
        id: 1,
        title: "Product Name",
        category: "men", // men, women, accessories, shoes
        price: 99,
        originalPrice: 129,
        image: "https://example.com/image.jpg",
        images: ["url1", "url2", "url3"], // Multiple images for gallery
        rating: 4.5,
        reviews: 100,
        badge: "New", // Optional: "New", "Sale", "Best Seller", etc.
        description: "Product description here..."
    },
    // Add more products...
];
```

### Changing Colors

Update CSS variables in the `:root` selector:

```css
:root {
    --primary: #1a1a1a;
    --secondary: #d4af37;
    /* Modify other colors... */
}
```

### Modifying Layout

The website uses CSS Grid and Flexbox for layouts. Key classes:
- `.product-grid` - Product card layout
- `.catalog-layout` - Filter sidebar + products
- `.checkout-grid` - Checkout form layout

## 💡 Usage Instructions

1. **Download the file**
   ```bash
   git clone https://github.com/yourusername/luxe-ecommerce.git
   cd luxe-ecommerce
   ```

2. **Open in browser**
   - Simply double-click `ecommerce-website.html`
   - Or right-click → Open with → Your browser

3. **Start shopping!**
   - Browse products
   - Add items to cart
   - Complete checkout process
   - View order history

## 🔒 Data Storage

The website uses browser `localStorage` to persist data:

- **Cart Items:** Saved when adding/removing products
- **Order History:** Saved when checkout is completed
- **User Preferences:** Can be extended for user settings

**Note:** Data is stored locally in your browser and is not sent to any server.

## 🌐 Browser Compatibility

Tested and working on:
- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ✅ Opera (latest)

## 🚀 Deployment

### GitHub Pages
1. Push code to GitHub repository
2. Go to Settings → Pages
3. Select branch (main/master)
4. Save and wait for deployment
5. Access at: `https://yourusername.github.io/luxe-ecommerce/`

### Netlify
1. Drag and drop the HTML file to Netlify
2. Get instant deployment
3. Custom domain available

### Vercel
1. Import GitHub repository
2. Deploy with one click
3. Automatic HTTPS and CDN

## 📝 Future Enhancements

Potential features for future versions:

- [ ] User authentication system
- [ ] Backend integration (Node.js/Express)
- [ ] Database storage (MongoDB/PostgreSQL)
- [ ] Payment gateway integration (Stripe/PayPal)
- [ ] Email notifications for orders
- [ ] Admin dashboard for product management
- [ ] Wishlist functionality
- [ ] Product comparison feature
- [ ] Live chat support
- [ ] Multi-language support
- [ ] Currency converter
- [ ] Social media integration
- [ ] Product recommendations AI
- [ ] Inventory management
- [ ] Coupon/discount code system

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request


## 🙏 Acknowledgments

- Product images from [Unsplash](https://unsplash.com)
- Fonts from [Google Fonts](https://fonts.google.com)
- Icons: Unicode emoji characters
- Inspiration from modern e-commerce websites

## 📞 Support

If you have any questions or need help, please:
- Open an issue on GitHub
- Contact: your.email@example.com
- Join our [Discord community](#)

## ⭐ Show Your Support

If you found this project helpful, please give it a ⭐️ on GitHub!
