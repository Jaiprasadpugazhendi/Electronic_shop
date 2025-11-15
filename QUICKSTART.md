# Quick Start Guide

Get your Electronic Shop Billing System up and running in 10 minutes!

## Prerequisites Checklist

- [ ] Node.js 16+ installed ([Download](https://nodejs.org))
- [ ] npm installed (comes with Node.js)
- [ ] Supabase account ([Sign up free](https://supabase.com))
- [ ] Git installed (optional, for cloning)

---

## Step-by-Step Setup

### 1. Get the Code (2 minutes)

**Option A: Clone Repository**
```bash
git clone <repository-url>
cd electronic-shop-billing
```

**Option B: Download ZIP**
- Download and extract the project
- Open terminal in project folder

### 2. Install Dependencies (1-2 minutes)

```bash
npm install
```

Wait for all packages to install...

### 3. Set Up Supabase (3 minutes)

#### Create New Project
1. Go to [supabase.com/dashboard](https://supabase.com/dashboard)
2. Click "New Project"
3. Enter project details:
   - Name: "ElectroShop" (or your choice)
   - Database Password: Create a strong password
   - Region: Choose closest to you
4. Click "Create new project"
5. Wait 1-2 minutes for setup

#### Get API Credentials
1. In Supabase dashboard, go to **Settings** > **API**
2. Copy two values:
   - **Project URL** (looks like: https://xxxxx.supabase.co)
   - **anon public** key (long string starting with "eyJ...")

### 4. Configure Environment (1 minute)

1. Create `.env` file in project root:
```bash
# Copy example file
cp .env.example .env
```

2. Edit `.env` file:
```env
VITE_SUPABASE_URL=paste_your_project_url_here
VITE_SUPABASE_ANON_KEY=paste_your_anon_key_here
```

3. Save the file

### 5. Create Database Schema (1 minute)

The database schema was already applied via migrations! ✅

If you need to verify or reapply:
1. Go to Supabase Dashboard
2. Click **SQL Editor**
3. The migration has already been applied automatically

### 6. Start Development Server (1 minute)

```bash
npm run dev
```

You should see:
```
VITE v5.4.8  ready in 500 ms

➜  Local:   http://localhost:5173/
➜  Network: use --host to expose
```

Open http://localhost:5173 in your browser!

### 7. Create First Admin User (2 minutes)

**Method 1: Via Supabase Dashboard (Recommended)**

1. Go to Supabase Dashboard
2. Click **Authentication** > **Users**
3. Click "Add user" > "Create new user"
4. Enter:
   - Email: admin@electroshop.com
   - Password: admin123 (change this!)
   - Email Confirm: Toggle OFF
5. Click "Create user"
6. Copy the user ID (UUID)

7. Now go to **Table Editor** > **profiles**
8. Click "Insert" > "Insert row"
9. Fill in:
   - id: Paste the user ID from step 6
   - email: admin@electroshop.com
   - full_name: Admin User
   - role: admin
   - is_active: true
10. Click "Save"

**Method 2: Via SQL Editor**

1. First, create the user via Authentication UI (steps 1-6 above)
2. Then go to **SQL Editor**
3. Run this (replace the UUID):

```sql
INSERT INTO profiles (id, email, full_name, role, is_active)
VALUES (
  'paste-user-uuid-here',
  'admin@electroshop.com',
  'Admin User',
  'admin',
  true
);
```

### 8. Log In! 🎉

1. Go back to http://localhost:5173
2. Log in with:
   - Email: admin@electroshop.com
   - Password: admin123

You should now see the dashboard!

---

## Quick Feature Tour

### Add Your First Category
1. Click **Categories** in sidebar
2. Click "+ Add Category"
3. Enter:
   - Name: Smartphones
   - Description: Mobile phones and accessories
4. Click "Create Category"

### Add Your First Product
1. Click **Products** in sidebar
2. Click "+ Add Product"
3. Enter:
   - SKU: IPHONE14-128
   - Product Name: iPhone 14 128GB
   - Category: Select "Smartphones"
   - Price: 79999
   - Stock Quantity: 10
   - Low Stock Threshold: 5
4. Click "Create Product"

### Add a Customer
1. Click **Customers** in sidebar
2. Click "+ Add Customer"
3. Enter:
   - Name: John Doe
   - Phone: 9876543210
   - Email: john@email.com (optional)
   - Address: 123 Main St (optional)
4. Click "Create Customer"

### Create Your First Bill
1. Click **New Bill** in sidebar
2. Select or enter customer information
3. Search for "iPhone" in products
4. Click the product to add to bill
5. Adjust quantity if needed
6. Verify calculations (tax, discount, total)
7. Select payment method: Cash
8. Click "Generate Invoice"
9. PDF opens automatically - print it!

---

## Load Sample Data (Optional)

Want to populate your database with sample data?

1. Open **sample-data.sql** in project folder
2. Go to Supabase Dashboard > **SQL Editor**
3. Copy entire contents of sample-data.sql
4. Paste in SQL Editor
5. Click "Run"

This adds:
- 6 product categories
- 15 sample products
- 8 sample customers

---

## Common Issues & Solutions

### Issue: "Missing Supabase environment variables"
**Solution**:
- Check `.env` file exists
- Verify values are correct (no quotes needed)
- Restart dev server: `Ctrl+C` then `npm run dev`

### Issue: "Failed to fetch" errors
**Solution**:
- Check internet connection
- Verify Supabase project is active
- Check API credentials in `.env`

### Issue: Can't log in
**Solution**:
- Verify user exists in Supabase Auth
- Check profile record exists in profiles table
- Ensure role is set to 'admin' or 'staff'
- Clear browser cache

### Issue: PDF doesn't open
**Solution**:
- Check browser popup blocker
- Try different browser
- Check browser console for errors

### Issue: Build fails
**Solution**:
```bash
# Delete and reinstall
rm -rf node_modules package-lock.json
npm install
npm run build
```

---

## Next Steps

### Customize Your Shop
1. Edit company information in PDF generator (`src/utils/pdfGenerator.ts`)
2. Update app title in `index.html`
3. Add your logo (optional)
4. Customize tax rates for your region
5. Set up product categories for your inventory

### Add More Users
1. Create staff accounts via Supabase Auth
2. Set their role to 'staff' in profiles table
3. They'll have limited permissions

### Production Deployment
Ready to go live? Check out:
- [DEPLOYMENT.md](./DEPLOYMENT.md) - Complete deployment guide
- Recommended: Deploy to Vercel (free tier available)

### Learn More
- [README.md](./README.md) - Full documentation
- [FEATURES.md](./FEATURES.md) - Complete feature list
- [API_DOCUMENTATION.md](./API_DOCUMENTATION.md) - API reference

---

## Quick Commands Reference

```bash
# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview

# Type checking
npm run typecheck

# Linting
npm run lint

# Install dependencies
npm install

# Update dependencies
npm update
```

---

## Support & Help

### Documentation
- README.md - Main documentation
- FEATURES.md - Feature list
- API_DOCUMENTATION.md - API reference
- DEPLOYMENT.md - Deployment guide

### Getting Help
- Check documentation files
- Review Supabase documentation
- Check browser console for errors
- Verify database setup in Supabase

---

## Security Reminder

⚠️ **Important**: Change default passwords!

Before going to production:
1. Change admin password
2. Use strong, unique passwords
3. Don't commit `.env` file to git
4. Review RLS policies in Supabase
5. Enable HTTPS in production

---

## Testing Checklist

Before using in production, test:

- [ ] User login/logout
- [ ] Create product
- [ ] Edit product
- [ ] Create customer
- [ ] Create invoice
- [ ] Print invoice PDF
- [ ] View dashboard stats
- [ ] Search functionality
- [ ] Role permissions (admin vs staff)
- [ ] Stock deduction on sale
- [ ] Loyalty points calculation

---

## Success! 🎉

You now have a fully functional billing system!

**What you can do:**
- ✅ Manage products and inventory
- ✅ Create and print invoices
- ✅ Track customers and sales
- ✅ View analytics and reports
- ✅ Manage multiple users with roles

**Ready for:**
- Daily billing operations
- Inventory tracking
- Customer management
- Sales reporting

---

## Quick Tips

1. **Keyboard Shortcuts**: Use Tab to navigate forms quickly
2. **Search**: Start typing in search boxes for instant results
3. **Stock Alerts**: Check dashboard regularly for low stock items
4. **Backup**: Export database regularly from Supabase
5. **Updates**: Pull latest code occasionally for new features

---

## Need Help?

If you're stuck:
1. Read the error message carefully
2. Check the relevant documentation file
3. Verify Supabase setup
4. Check browser console (F12)
5. Review this quickstart again

---

Happy Billing! 🚀
