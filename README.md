# Easy to Buy - E-Commerce Platform

A modern, full-featured e-commerce platform built with Next.js, React, and Tailwind CSS. This is a complete shopping application with 15+ pages including product browsing, shopping cart, checkout, user authentication, and an admin dashboard.

## Features

### Customer Features
- **Home Page** - Featured products and categories
- **Product Shop** - Browse all products with filtering and sorting
- **Product Details** - Detailed view with ratings and reviews
- **Categories** - Browse by Electronics, Fashion, Accessories, Home
- **Search** - Search products by name, category, or description
- **Shopping Cart** - Add/remove items, update quantities
- **Wishlist** - Save favorite products for later
- **Checkout** - Multi-step checkout with shipping and payment
- **User Dashboard** - View orders, track shipments, manage profile
- **Order History** - See all past purchases
- **About Us** - Company information
- **Contact Us** - Get in touch with support

### Admin Features
- **Admin Dashboard** - Overview of sales, orders, and products
- **Product Management** - View and edit products
- **Order Management** - Track and update order statuses
- **Analytics** - Sales metrics and business insights

## Technology Stack

- **Frontend**: React 19, Next.js 15 (App Router)
- **Styling**: Tailwind CSS v4, Dark Theme
- **State Management**: React Hooks, localStorage
- **Authentication**: Simple JWT-based auth system
- **Icons**: Inline SVGs (no external dependencies)

## Project Structure

\`\`\`
easy-to-buy/
├── app/
│   ├── (pages)/
│   │   ├── page.tsx                 # Home page
│   │   ├── shop/page.tsx            # Product shop
│   │   ├── categories/page.tsx       # Categories listing
│   │   ├── categories/[category]/   # Category detail
│   │   ├── product/[id]/page.tsx    # Product detail
│   │   ├── search/page.tsx          # Search results
│   │   ├── cart/page.tsx            # Shopping cart
│   │   ├── wishlist/page.tsx        # Wishlist
│   │   ├── checkout/page.tsx        # Checkout flow
│   │   ├── login/page.tsx           # Login/signup
│   │   ├── dashboard/page.tsx       # User dashboard
│   │   ├── order-confirmation/[id]/ # Order confirmation
│   │   ├── admin/page.tsx           # Admin panel
│   │   ├── about/page.tsx           # About page
│   │   └── contact/page.tsx         # Contact page
│   ├── layout.tsx                   # Root layout
│   └── globals.css                  # Global styles
├── components/
│   ├── navbar.tsx                   # Navigation bar
│   ├── footer.tsx                   # Footer
│   └── product-card.tsx             # Product card component
├── hooks/
│   ├── useCart.ts                   # Cart state management
│   ├── useUser.ts                   # User state management
│   └── useWishlist.ts               # Wishlist state management
├── lib/
│   └── store.ts                     # Mock data and utilities
├── public/
│   └── (product images)             # Product images
└── README.md                        # This file
\`\`\`

## Getting Started

### Installation

1. **Clone the repository**
   \`\`\`bash
   git clone <repository-url>
   cd easy-to-buy
   \`\`\`

2. **Install dependencies**
   \`\`\`bash
   npm install
   \`\`\`
   Or if using yarn/pnpm:
   \`\`\`bash
   yarn install
   # or
   pnpm install
   \`\`\`

3. **Run development server**
   \`\`\`bash
   npm run dev
   \`\`\`
   The app will be available at `http://localhost:3000`

### Build for Production

\`\`\`bash
npm run build
npm start
\`\`\`

## Usage Guide

### Testing Demo Accounts

The app uses a simple authentication system. You can log in with any email and password:

**Regular User:**
- Email: `user@example.com`
- Password: Any password

**Admin User:**
- Email: `admin@example.com`
- Password: Any password

### Features Guide

#### Shopping
1. Browse products on the **Home** or **Shop** page
2. Click on a product to see details
3. Click "Add to Cart" to add items
4. View your cart by clicking the cart icon in the navbar
5. Proceed to checkout when ready

#### Checkout Process
1. Enter shipping address (Step 1)
2. Select shipping method (Step 2)
3. Enter payment details (Step 3)
   - Demo card: 4242 4242 4242 4242
   - Any future expiry date and CVV
4. Complete order and view confirmation

#### User Dashboard
- View order history
- Track order status
- Manage profile information
- See total spending

#### Admin Panel
- Access by logging in with an email containing "admin"
- View sales analytics
- Manage products and inventory
- Update order statuses

## Data Storage

This app uses **localStorage** for persistent data:
- `cart` - Shopping cart items
- `user` - Logged-in user information
- `orders` - Order history
- `wishlist` - Saved favorite products

**Note**: Data persists only in the browser. Clearing browser data will reset everything.

## Product Data

The app includes 12 pre-loaded products:
1. Premium Wireless Headphones - ₹10,789.17
2. Classic Denim Jacket - ₹6,639.17
3. Stainless Steel Watch - ₹16,599.17
4. Organic Cotton T-Shirt - ₹2,489.17
5. Portable Phone Charger - ₹3,319.17
6. Leather Messenger Bag - ₹13,279.17
7. Smart Water Bottle - ₹4,149.17
8. Wool Blend Sweater - ₹7,469.17
9. Bamboo Cutting Board Set - ₹2,904.17
10. Canvas Sneakers - ₹5,809.17
11. USB-C Hub - ₹4,149.17
12. Sunglasses UV Protection - ₹8,299.17

## Styling & Theme

The app features a professional dark theme with:
- **Primary Color**: Blue (#3b82f6)
- **Accent Color**: Amber (#f59e0b)
- **Success Color**: Green (#10b981)
- **Background**: Dark Slate (#0f172a)
- **Text**: Light Slate (#f1f5f9)

All styles are defined in `app/globals.css` using CSS custom properties for easy customization.

## Customization

### Adding New Products
Edit `lib/store.ts` and add items to the `MOCK_PRODUCTS` array:

\`\`\`typescript
{
  id: '13',
  name: 'New Product',
  price: 99.99,
  category: 'Electronics',
  image: '/placeholder.svg?key=unique-key',
  description: 'Product description',
  rating: 4.5,
  reviews: 100,
  inStock: true,
}
\`\`\`

### Changing Colors
Update the CSS custom properties in `app/globals.css`:

\`\`\`css
--color-primary: #your-color;
--color-accent: #your-color;
\`\`\`

### Adding Categories
Add new categories by updating the categories array in relevant components and the `MOCK_PRODUCTS` data.

## Performance & Optimization

- Server-side rendering for better SEO
- Client-side state management with React hooks
- Optimized images with Next.js Image component
- Responsive design for all devices
- Dark mode optimized rendering

## Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers

## Security Notes

**This is a demo application.** For production:
- Implement real backend with authentication tokens
- Use HTTPS only
- Implement proper payment gateway (Stripe, PayPal)
- Add input validation and sanitization
- Implement rate limiting
- Use secure sessions/cookies
- Add CSRF protection

## Future Enhancements

- Real database integration (MongoDB, PostgreSQL)
- Real payment processing (Stripe API)
- User registration and email verification
- Product reviews and ratings system
- Inventory management
- Email notifications
- Analytics dashboard
- Multi-language support
- Progressive Web App (PWA)

## Deployment

### Deploy to Vercel

1. Push code to GitHub
2. Connect your repo to Vercel
3. Set environment variables
4. Deploy

\`\`\`bash
# Or deploy directly:
npm install -g vercel
vercel
\`\`\`

### Deploy to Other Platforms

The app can be deployed to any Node.js hosting:
- Netlify
- AWS Amplify
- Heroku
- DigitalOcean
- Railway

## Troubleshooting

### Cart not saving?
- Check if localStorage is enabled
- Clear browser cache and try again

### Admin panel not accessible?
- Use an email with "admin" in it to test
- Check browser console for errors

### Images not showing?
- The app uses placeholder images by default
- Replace with real image URLs in `lib/store.ts`

## License

MIT License - feel free to use for personal and commercial projects.

## Support

For issues or questions:
- Check the FAQ on the Contact page
- Review the code comments for implementation details
- Open an issue on GitHub if available

---

Built with ❤️ using Next.js and React
