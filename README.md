# Electronic Shop Billing System

A complete, production-ready billing and inventory management system built specifically for electronic shops. Features real-time inventory tracking, automated invoice generation, customer management, and comprehensive sales analytics.

## Features

### Authentication & Authorization
- Secure JWT-based authentication via Supabase
- Role-based access control (Admin & Staff)
- Protected routes and operations
- Session management

### Product Management
- Complete CRUD operations for products
- SKU-based product tracking
- Category organization
- Stock level monitoring with low stock alerts
- Real-time inventory updates
- Active/inactive product status

### Customer Management
- Customer database with contact information
- Loyalty points system
- Customer purchase history
- Quick customer lookup during billing

### Billing & Invoicing
- Real-time bill creation interface
- Auto-calculation of totals, taxes, and discounts
- Support for multiple payment methods (Cash, Card, UPI)
- Automatic invoice number generation (INV-YYYYMMDD-XXXX format)
- Product search and quick add to cart
- Stock validation during billing
- Customer selection or walk-in customer support

### Invoice Management
- View all invoices with advanced search
- Detailed invoice view with line items
- Invoice status tracking (Paid, Pending, Cancelled)
- PDF generation and printing
- Invoice deletion (Admin only)

### Analytics Dashboard
- Daily, weekly, and monthly sales statistics
- Revenue tracking with growth metrics
- Average order value calculation
- Low stock product alerts
- Top-selling products
- Payment method distribution

### PDF Export
- Professional invoice PDF generation
- Automatic print dialog
- Company branding
- Detailed line items and calculations
- Customer and payment information

## Tech Stack

### Frontend
- React 18+ with TypeScript
- Vite for build tooling
- Tailwind CSS for styling
- Lucide React for icons

### Backend & Database
- Supabase (PostgreSQL)
- Row Level Security (RLS) for data protection
- Real-time subscriptions
- Automatic timestamps

### Authentication
- Supabase Auth
- JWT tokens
- Secure session management

## Project Structure

```
project/
├── src/
│   ├── components/          # Reusable UI components
│   │   ├── Layout.tsx       # Main layout with sidebar navigation
│   │   └── Login.tsx        # Authentication component
│   ├── contexts/            # React contexts
│   │   └── AuthContext.tsx  # Authentication state management
│   ├── pages/               # Main application pages
│   │   ├── Dashboard.tsx    # Analytics and overview
│   │   ├── Billing.tsx      # Create new bills/invoices
│   │   ├── Invoices.tsx     # View and manage invoices
│   │   ├── Products.tsx     # Product management
│   │   ├── Categories.tsx   # Category management
│   │   └── Customers.tsx    # Customer management
│   ├── services/            # API services
│   │   ├── productService.ts
│   │   ├── categoryService.ts
│   │   ├── customerService.ts
│   │   ├── invoiceService.ts
│   │   └── analyticsService.ts
│   ├── lib/
│   │   └── supabase.ts      # Supabase client configuration
│   ├── utils/
│   │   └── pdfGenerator.ts  # PDF generation utility
│   ├── App.tsx              # Main app component
│   ├── main.tsx             # App entry point
│   └── index.css            # Global styles
├── .env.example             # Environment variables template
├── sample-data.sql          # Sample data for testing
├── package.json
├── vite.config.ts
├── tailwind.config.js
└── tsconfig.json
```

## Installation & Setup

### Prerequisites
- Node.js 16+ and npm
- A Supabase account and project

### Step 1: Clone the Repository
```bash
git clone <repository-url>
cd electronic-shop-billing
```

### Step 2: Install Dependencies
```bash
npm install
```

### Step 3: Configure Environment Variables

Create a `.env` file in the root directory:

```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

Get these values from your Supabase project:
1. Go to [Supabase Dashboard](https://supabase.com/dashboard)
2. Select your project
3. Go to Settings > API
4. Copy the Project URL and anon/public key

### Step 4: Set Up the Database

The database schema is already applied via Supabase migrations. The following tables are created:
- profiles (user information)
- categories (product categories)
- products (inventory)
- customers (customer database)
- invoices (bill records)
- invoice_items (line items)

### Step 5: Create Your First Admin User

1. Start the development server:
```bash
npm run dev
```

2. Open http://localhost:5173 in your browser

3. You'll need to create the first user directly in Supabase:
   - Go to Supabase Dashboard > Authentication > Users
   - Add a new user with email and password
   - Then go to Table Editor > profiles
   - Insert a profile record with the user's ID and set role to 'admin'

Or use the SQL Editor in Supabase:
```sql
-- After creating user via Supabase Auth UI
INSERT INTO profiles (id, email, full_name, role, is_active)
VALUES (
  'user_id_from_auth_users_table',
  'admin@electroshop.com',
  'Admin User',
  'admin',
  true
);
```

### Step 6: Load Sample Data (Optional)

To populate your database with sample products and customers:

1. Go to Supabase Dashboard > SQL Editor
2. Copy the contents of `sample-data.sql`
3. Execute the SQL script
4. Adjust product prices and inventory as needed

## Running the Application

### Development Mode
```bash
npm run dev
```
Access the application at http://localhost:5173

### Production Build
```bash
npm run build
```

### Preview Production Build
```bash
npm run preview
```

### Type Checking
```bash
npm run typecheck
```

### Linting
```bash
npm run lint
```

## User Roles & Permissions

### Admin
- Full access to all features
- Can manage products, categories, and users
- Can delete invoices and customers
- Access to all analytics

### Staff
- Can create bills and invoices
- Can view products and customers
- Can manage customer information
- Cannot delete critical records
- Cannot manage product inventory (view only)

## Usage Guide

### Creating a Bill

1. Navigate to **New Bill** from the sidebar
2. Enter or select customer information
3. Search for products and click to add them to the bill
4. Adjust quantities as needed
5. Apply discount if applicable (percentage-based)
6. Tax is calculated automatically (default 18%, customizable)
7. Select payment method
8. Click **Generate Invoice**
9. Invoice PDF opens automatically for printing

### Managing Products

1. Navigate to **Products**
2. **Add Product**: Click the "+" button (Admin only)
3. **Edit Product**: Click the edit icon on any product row (Admin only)
4. **Delete Product**: Click the trash icon (Admin only)
5. Products with low stock are highlighted in red

### Managing Customers

1. Navigate to **Customers**
2. Add new customers with contact details
3. Track loyalty points automatically
4. View purchase history
5. Edit customer information as needed

### Viewing Analytics

1. Navigate to **Dashboard**
2. View today's sales, weekly, and monthly performance
3. Monitor low stock products
4. Track average order value and growth

### Managing Invoices

1. Navigate to **Invoices**
2. Search invoices by number, customer name, or phone
3. Click eye icon to view invoice details
4. Click printer icon to reprint invoice
5. Admin can delete invoices if needed

## API Services

All data operations use Supabase client with the following services:

### Product Service
- `getAll()` - Fetch all products with categories
- `getById(id)` - Get single product
- `getBySku(sku)` - Find product by SKU
- `getLowStock()` - Get products below threshold
- `create(product)` - Add new product
- `update(id, product)` - Update product
- `delete(id)` - Delete product
- `decrementStock(id, quantity)` - Reduce stock

### Customer Service
- `getAll()` - Fetch all customers
- `getById(id)` - Get single customer
- `getByPhone(phone)` - Find by phone number
- `create(customer)` - Add new customer
- `update(id, customer)` - Update customer
- `delete(id)` - Delete customer
- `addLoyaltyPoints(id, points)` - Update points

### Invoice Service
- `getAll()` - Fetch all invoices with items
- `getById(id)` - Get single invoice
- `generateInvoiceNumber()` - Auto-generate invoice number
- `create(invoiceData)` - Create invoice with items
- `delete(id)` - Delete invoice
- `getDailySales(date)` - Get day's sales
- `getWeeklySales()` - Get week's sales
- `getMonthlySales()` - Get month's sales

### Analytics Service
- `getDashboardStats()` - Today's key metrics
- `getWeeklyStats()` - Weekly performance
- `getMonthlyStats()` - Monthly performance
- `getChartData(days)` - Sales chart data
- `getPaymentMethodDistribution()` - Payment breakdown

## Database Schema

### profiles
- User information and roles
- Links to auth.users

### categories
- Product categorization
- Active/inactive status

### products
- Complete product information
- Stock tracking
- Price management
- Category relationships

### customers
- Customer database
- Contact information
- Loyalty points

### invoices
- Invoice headers
- Customer snapshot at time of sale
- Totals, taxes, discounts
- Payment information

### invoice_items
- Line items for invoices
- Product snapshot at time of sale
- Quantity and pricing

## Security

- All tables protected with Row Level Security (RLS)
- Admin-only operations enforced at database level
- Authenticated users can only access their allowed data
- Passwords hashed via Supabase Auth
- JWT tokens for session management
- HTTPS required for production

## Future Enhancements

- [ ] Email invoice delivery
- [ ] SMS notifications
- [ ] Barcode scanning support
- [ ] Multi-store support
- [ ] Advanced reporting with charts
- [ ] Export data to Excel/CSV
- [ ] Backup and restore functionality
- [ ] Return/refund management
- [ ] Credit/debit note generation
- [ ] Payment gateway integration (Razorpay/Stripe)
- [ ] Inventory alerts via notifications
- [ ] Employee performance tracking
- [ ] Supplier management
- [ ] Purchase order system
- [ ] Mobile app (React Native)

## Troubleshooting

### Build Errors
- Ensure all dependencies are installed: `npm install`
- Clear cache: `rm -rf node_modules && npm install`
- Check Node version: `node -v` (should be 16+)

### Database Connection Issues
- Verify .env file has correct Supabase credentials
- Check Supabase project is active
- Ensure RLS policies are properly configured

### Authentication Issues
- Clear browser cache and cookies
- Check Supabase Auth settings
- Verify user has profile record in profiles table

### PDF Generation Issues
- Check browser popup blocker settings
- Ensure print permissions are enabled
- Try different browser if issues persist

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/new-feature`
3. Commit changes: `git commit -am 'Add new feature'`
4. Push to branch: `git push origin feature/new-feature`
5. Submit a pull request

## License

This project is licensed under the MIT License.

## Support

For issues and questions:
- Create an issue on GitHub
- Check existing documentation
- Review Supabase documentation

## Acknowledgments

- Built with React and TypeScript
- Powered by Supabase
- Styled with Tailwind CSS
- Icons by Lucide React
