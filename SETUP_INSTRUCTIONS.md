# Complete Setup Instructions for Easy to Buy

## Prerequisites

Before you start, make sure you have:
- Node.js 18.0 or higher installed
- npm or yarn package manager
- A code editor (VS Code recommended)
- Git (for version control)

## Step-by-Step Setup

### 1. Download/Clone the Project

**Option A: Download ZIP**
- Download the project ZIP file
- Extract it to your desired location
- Open terminal in the project folder

**Option B: Git Clone**
\`\`\`bash
git clone <repository-url>
cd easy-to-buy
\`\`\`

### 2. Install Dependencies

\`\`\`bash
npm install
\`\`\`

This will install all required packages including:
- next
- react
- tailwindcss
- Other dependencies

**Expected time**: 2-5 minutes depending on internet speed

### 3. Run Development Server

\`\`\`bash
npm run dev
\`\`\`

Output should show:
\`\`\`
- ready started server on 0.0.0.0:3000, url: http://localhost:3000
\`\`\`

Open your browser and navigate to `http://localhost:3000`

### 4. Project is Ready!

You should now see the Easy to Buy homepage with:
- Navigation bar
- Featured products section
- Categories
- Footer

## First Time Usage

### Create a Test Account

1. Click the "Login" button in the navbar
2. Enter any email (e.g., `user@example.com`)
3. Enter any password
4. Click "Sign Up" or "Sign In"

### Test Admin Access

1. Click "Login" again
2. Enter email with "admin" in it (e.g., `admin@example.com`)
3. Any password
4. After login, you'll see "Admin Panel" option in the navbar

### Try Shopping

1. On the home page, click "Start Shopping"
2. Browse products
3. Click "Add to Cart" on any product
4. Check the cart (icon in navbar)
5. Click "Proceed to Checkout"
6. Follow the checkout steps

## File Structure Reference

Key files you might want to edit:

\`\`\`
easy-to-buy/
├── app/
│   ├── globals.css          # Colors, theme, utilities
│   ├── layout.tsx           # Main layout, navbar, footer
│   └── page.tsx             # Home page
├── components/
│   ├── navbar.tsx           # Navigation (logo, links, cart)
│   ├── footer.tsx           # Footer
│   └── product-card.tsx     # Product display card
├── lib/
│   └── store.ts             # Products data (edit to add/change products)
└── public/
    └── (images)             # Product images
\`\`\`

## Common Customizations

### Change Logo/Brand Name

**File**: `components/navbar.tsx`

Find:
\`\`\`tsx
<span className="text-xl font-bold text-white hidden sm:inline">Easy to Buy</span>
\`\`\`

Replace with your brand name.

### Change Primary Color

**File**: `app/globals.css`

Find:
\`\`\`css
--color-primary: #3b82f6;
\`\`\`

Change `#3b82f6` to any hex color code.

### Add New Products

**File**: `lib/store.ts`

Find the `MOCK_PRODUCTS` array and add:
\`\`\`typescript
{
  id: '13',
  name: 'Your Product',
  price: 99.99,
  category: 'Category Name',
  image: '/placeholder.svg',
  description: 'Description',
  rating: 4.5,
  reviews: 100,
  inStock: true,
}
\`\`\`

### Change Home Page Content

**File**: `app/page.tsx`

Edit the hero section, categories, or featured products section.

## Building for Production

### Create Optimized Build

\`\`\`bash
npm run build
\`\`\`

Expected output:
\`\`\`
✓ Compiled successfully
✓ Ready for production
\`\`\`

### Run Production Build Locally

\`\`\`bash
npm start
\`\`\`

This will run the production-optimized version on `http://localhost:3000`

### Deploy to Vercel (Recommended)

1. Push your code to GitHub
2. Go to https://vercel.com
3. Click "New Project"
4. Select your GitHub repository
5. Click "Deploy"

The app will be live in minutes!

## Environment Variables

Currently, the app works without environment variables. If you want to add them later:

1. Create `.env.local` file in the project root
2. Add your variables:
   \`\`\`
   NEXT_PUBLIC_API_URL=http://localhost:3000
   \`\`\`
3. Restart the development server

## Database Integration (Future)

To connect a real database later:

1. Choose a database (MongoDB, PostgreSQL, etc.)
2. Update the API routes in `app/api/`
3. Replace localStorage calls with database queries
4. Add environment variables for database connection

## Troubleshooting

### Port 3000 already in use

Run on different port:
\`\`\`bash
npm run dev -- -p 3001
\`\`\`

### Modules not found error

\`\`\`bash
rm -rf node_modules package-lock.json
npm install
\`\`\`

### Styles not showing correctly

\`\`\`bash
# Clear Next.js cache
rm -rf .next
npm run dev
\`\`\`

### Images not loading

Check the image path in `lib/store.ts`. Make sure paths start with `/`.

## Next Steps

1. **Customize Colors**: Update colors in `app/globals.css`
2. **Add Your Products**: Edit `lib/store.ts` with your products
3. **Update Content**: Edit pages in `app/` directory
4. **Test All Features**: Create account, shop, checkout
5. **Deploy**: Push to GitHub and deploy to Vercel

## Need Help?

- Check `README.md` for detailed documentation
- Review code comments in each file
- Check Next.js docs: https://nextjs.org/docs
- Check Tailwind docs: https://tailwindcss.com/docs

## Performance Tips

1. **Optimize Images**: Replace placeholder images with your own
2. **Enable Caching**: Uncomment cache directives in next.config
3. **Monitor Bundle Size**: Run `npm run build`
4. **Use Analytics**: Add Google Analytics for tracking

## Security Reminders

This is a demo app. For production:
- Don't store sensitive data in localStorage
- Use HTTPS only
- Implement real authentication
- Add input validation
- Use environment variables for secrets
- Implement rate limiting
- Add CSRF protection

## Ready to Go!

You now have a fully functional e-commerce platform. Start customizing it for your needs!

Happy coding!
