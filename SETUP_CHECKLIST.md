# Setup Checklist

Complete this checklist to ensure your Electronic Shop Billing System is properly configured.

## Pre-Installation

- [ ] Node.js 16+ installed
- [ ] npm installed (comes with Node.js)
- [ ] Git installed (optional)
- [ ] Supabase account created
- [ ] Code editor installed (VS Code recommended)

## Initial Setup

### 1. Project Setup
- [ ] Project files downloaded/cloned
- [ ] Terminal opened in project directory
- [ ] `npm install` completed successfully
- [ ] No error messages during installation

### 2. Supabase Configuration
- [ ] Supabase project created
- [ ] Project URL copied
- [ ] Anon key copied
- [ ] Database initialized (automatic via migration)

### 3. Environment Configuration
- [ ] `.env` file created
- [ ] `VITE_SUPABASE_URL` set
- [ ] `VITE_SUPABASE_ANON_KEY` set
- [ ] No quotes around values
- [ ] File saved

### 4. Database Verification
- [ ] Supabase project is active
- [ ] Can access Supabase dashboard
- [ ] Tables visible in Table Editor
- [ ] Profiles table exists
- [ ] Products table exists
- [ ] Invoices table exists

### 5. First Run
- [ ] `npm run dev` runs without errors
- [ ] Browser opens to http://localhost:5173
- [ ] Login page displays correctly
- [ ] No console errors (F12)

## User Setup

### 6. Admin User Creation
- [ ] User created in Supabase Auth
- [ ] User ID copied
- [ ] Profile record created
- [ ] Role set to 'admin'
- [ ] Email confirmed (or toggle off email confirm)

### 7. First Login
- [ ] Can access login page
- [ ] Can submit login form
- [ ] Successfully logged in
- [ ] Dashboard displays
- [ ] Sidebar navigation works

## Data Setup

### 8. Categories (Optional)
- [ ] Can access Categories page
- [ ] Add category button works
- [ ] Can create new category
- [ ] Category appears in list
- [ ] Can edit category
- [ ] Can view all categories

### 9. Products
- [ ] Can access Products page
- [ ] Add product button works (Admin only)
- [ ] Can create new product
- [ ] Product appears in list
- [ ] Can edit product (Admin only)
- [ ] Search works
- [ ] Category dropdown populated

### 10. Customers
- [ ] Can access Customers page
- [ ] Add customer button works
- [ ] Can create new customer
- [ ] Customer appears in list
- [ ] Can edit customer
- [ ] Search works

## Feature Testing

### 11. Billing System
- [ ] Can access New Bill page
- [ ] Customer selection works
- [ ] Product search works
- [ ] Can add products to bill
- [ ] Quantities adjustable
- [ ] Totals calculate correctly
- [ ] Tax calculation works
- [ ] Discount calculation works
- [ ] Can select payment method
- [ ] Generate invoice button works

### 12. Invoice Generation
- [ ] Invoice number generates
- [ ] Invoice saved to database
- [ ] PDF opens automatically
- [ ] PDF displays correctly
- [ ] Can print PDF
- [ ] Stock deducted correctly
- [ ] Loyalty points added (if customer selected)

### 13. Invoice Management
- [ ] Can access Invoices page
- [ ] All invoices display
- [ ] Search works
- [ ] Can view invoice details
- [ ] Can reprint invoice
- [ ] Delete works (Admin only)

### 14. Dashboard
- [ ] Can access Dashboard
- [ ] Today's stats display
- [ ] Weekly stats display
- [ ] Monthly stats display
- [ ] Low stock alerts show
- [ ] All widgets load

### 15. Analytics
- [ ] Revenue calculations correct
- [ ] Invoice counts accurate
- [ ] Growth percentage displays
- [ ] Low stock products listed

## Permission Testing

### 16. Admin Permissions
- [ ] Can create products
- [ ] Can edit products
- [ ] Can delete products
- [ ] Can delete categories
- [ ] Can delete customers
- [ ] Can delete invoices

### 17. Staff Permissions (if applicable)
- [ ] Cannot delete products
- [ ] Cannot edit inventory
- [ ] Can create invoices
- [ ] Can view products (read-only)
- [ ] Cannot delete invoices

## UI/UX Testing

### 18. Navigation
- [ ] Sidebar menu works
- [ ] All pages accessible
- [ ] Active page highlighted
- [ ] Back navigation works
- [ ] Logout works

### 19. Responsive Design
- [ ] Desktop view works (1920x1080)
- [ ] Laptop view works (1366x768)
- [ ] Tablet view works (768x1024)
- [ ] Mobile view works (375x667)
- [ ] Sidebar collapses on mobile

### 20. Forms
- [ ] All inputs work
- [ ] Validation messages show
- [ ] Required fields enforced
- [ ] Submit buttons work
- [ ] Cancel buttons work
- [ ] Form resets after submit

### 21. Search & Filter
- [ ] Product search works
- [ ] Customer search works
- [ ] Invoice search works
- [ ] Search is case-insensitive
- [ ] Real-time search works

## Performance Testing

### 22. Load Times
- [ ] Initial page load < 3 seconds
- [ ] Page navigation < 500ms
- [ ] Search response < 200ms
- [ ] Invoice generation < 1 second
- [ ] PDF generation < 1 second

### 23. Database Operations
- [ ] Products load quickly
- [ ] Customers load quickly
- [ ] Invoices load quickly
- [ ] No timeout errors
- [ ] No rate limit errors

## Error Handling

### 24. Error Messages
- [ ] Invalid login shows error
- [ ] Required fields show validation
- [ ] Duplicate SKU prevented
- [ ] Insufficient stock prevented
- [ ] Network errors handled
- [ ] Database errors handled

### 25. Edge Cases
- [ ] Can't add out of stock products
- [ ] Can't create duplicate categories
- [ ] Can't delete in-use categories
- [ ] Discount limited to 0-100%
- [ ] Quantities must be positive
- [ ] Prices must be positive

## Security Testing

### 26. Authentication
- [ ] Can't access app without login
- [ ] Session persists on refresh
- [ ] Can logout successfully
- [ ] Can't access other users' data
- [ ] Invalid tokens rejected

### 27. Authorization
- [ ] Staff can't delete products
- [ ] Staff can't delete invoices
- [ ] Users can only edit own data
- [ ] Admin can access everything
- [ ] RLS policies work

### 28. Data Security
- [ ] Passwords not visible
- [ ] API keys not exposed
- [ ] Database credentials secure
- [ ] HTTPS used (in production)
- [ ] No sensitive data in URLs

## Production Readiness

### 29. Build Testing
- [ ] `npm run build` succeeds
- [ ] No TypeScript errors
- [ ] No ESLint errors
- [ ] Build files in dist/
- [ ] `npm run preview` works

### 30. Documentation
- [ ] README.md complete
- [ ] QUICKSTART.md clear
- [ ] Environment variables documented
- [ ] API endpoints documented
- [ ] Deployment guide available

### 31. Sample Data (Optional)
- [ ] Sample categories loaded
- [ ] Sample products loaded
- [ ] Sample customers loaded
- [ ] Data displays correctly
- [ ] Can create invoices with sample data

## Optional Enhancements

### 32. Customization
- [ ] Company name updated (PDF)
- [ ] Company address updated (PDF)
- [ ] App title updated (index.html)
- [ ] Tax rate adjusted for region
- [ ] Default values configured

### 33. Backup & Recovery
- [ ] Know how to backup database
- [ ] Tested restore process
- [ ] Have backup schedule
- [ ] Environment variables backed up
- [ ] Code repository updated

### 34. Monitoring
- [ ] Know how to check logs
- [ ] Can access Supabase dashboard
- [ ] Can view API usage
- [ ] Can check database size
- [ ] Know usage limits

## Deployment Checklist

### 35. Pre-Deployment
- [ ] All tests passed
- [ ] Build successful
- [ ] Environment variables ready
- [ ] Production database ready
- [ ] Deployment platform chosen

### 36. Deployment
- [ ] Code pushed to repository
- [ ] Deployment configured
- [ ] Environment variables set
- [ ] Domain configured (if applicable)
- [ ] SSL/HTTPS enabled

### 37. Post-Deployment
- [ ] Production site accessible
- [ ] Can login successfully
- [ ] All features work
- [ ] No console errors
- [ ] Performance acceptable

## Support Checklist

### 38. Documentation Access
- [ ] Have access to all docs
- [ ] Understand README
- [ ] Know where to find help
- [ ] Can access Supabase docs
- [ ] Can access React docs

### 39. Emergency Procedures
- [ ] Know how to rollback
- [ ] Can access backups
- [ ] Know support contacts
- [ ] Have error logs access
- [ ] Can restart services

### 40. Training
- [ ] Admin trained
- [ ] Staff trained
- [ ] Know basic operations
- [ ] Know troubleshooting steps
- [ ] Have user manual

## Final Verification

- [ ] All critical features work
- [ ] No blocking issues
- [ ] Performance acceptable
- [ ] Security verified
- [ ] Documentation complete
- [ ] Users trained
- [ ] Backup system ready
- [ ] Support plan in place

---

## Sign Off

**Setup Completed By**: ___________________

**Date**: ___________________

**Version**: 1.0.0

**Notes**:
_____________________________________
_____________________________________
_____________________________________

---

## Quick Reference

### If Something Doesn't Work

1. **Check browser console** (F12) for errors
2. **Verify .env file** has correct values
3. **Restart dev server**: Ctrl+C then `npm run dev`
4. **Check Supabase dashboard** for database issues
5. **Review QUICKSTART.md** for setup steps
6. **Clear browser cache** and try again

### Common Issues

| Issue | Solution |
|-------|----------|
| Can't login | Check user exists in Auth and profiles table |
| Build fails | Delete node_modules, run `npm install` |
| PDF doesn't open | Check browser popup blocker |
| Slow performance | Check internet connection and database |
| Permission denied | Verify user role and RLS policies |

### Need More Help?

- 📖 Read [README.md](./README.md)
- 🚀 Check [QUICKSTART.md](./QUICKSTART.md)
- 🔧 Review [API_DOCUMENTATION.md](./API_DOCUMENTATION.md)
- 🌐 See [DEPLOYMENT.md](./DEPLOYMENT.md)

---

**Ready to go live?** ✅

Make sure all boxes are checked before deploying to production!
