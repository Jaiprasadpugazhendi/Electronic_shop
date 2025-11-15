# API Documentation

Complete API documentation for the Electronic Shop Billing System backend services.

## Table of Contents
1. [Authentication](#authentication)
2. [Products API](#products-api)
3. [Categories API](#categories-api)
4. [Customers API](#customers-api)
5. [Invoices API](#invoices-api)
6. [Analytics API](#analytics-api)

---

## Authentication

All API calls use Supabase authentication with JWT tokens. The authentication context provides:

### Sign In
```typescript
await signIn(email: string, password: string): Promise<void>
```

### Sign Up
```typescript
await signUp(
  email: string,
  password: string,
  fullName: string,
  role: 'admin' | 'staff'
): Promise<void>
```

### Sign Out
```typescript
await signOut(): Promise<void>
```

### Get Current User
The `useAuth()` hook provides:
- `user`: Current authenticated user
- `profile`: User profile with role information
- `loading`: Authentication loading state
- `isAdmin`: Boolean indicating admin status

---

## Products API

### Get All Products
```typescript
productService.getAll(): Promise<Product[]>
```

Returns all products with category information.

**Response:**
```typescript
[
  {
    id: string,
    sku: string,
    name: string,
    description: string | null,
    category_id: string | null,
    price: number,
    stock_quantity: number,
    low_stock_threshold: number,
    is_active: boolean,
    created_at: string,
    updated_at: string,
    categories: {
      id: string,
      name: string
    }
  }
]
```

### Get Product by ID
```typescript
productService.getById(id: string): Promise<Product | null>
```

### Get Product by SKU
```typescript
productService.getBySku(sku: string): Promise<Product | null>
```

### Get Low Stock Products
```typescript
productService.getLowStock(): Promise<Product[]>
```

Returns products where `stock_quantity < low_stock_threshold`.

### Create Product
```typescript
productService.create(product: ProductInsert): Promise<Product>
```

**Parameters:**
```typescript
{
  sku: string,
  name: string,
  description?: string,
  category_id?: string,
  price: number,
  stock_quantity: number,
  low_stock_threshold: number,
  is_active: boolean
}
```

**Permissions:** Admin only

### Update Product
```typescript
productService.update(id: string, product: ProductUpdate): Promise<Product>
```

**Permissions:** Admin only

### Delete Product
```typescript
productService.delete(id: string): Promise<void>
```

**Permissions:** Admin only

### Update Stock Quantity
```typescript
productService.updateStock(id: string, quantity: number): Promise<Product>
```

### Decrement Stock
```typescript
productService.decrementStock(id: string, quantity: number): Promise<Product>
```

Reduces stock by specified quantity. Throws error if insufficient stock.

---

## Categories API

### Get All Categories
```typescript
categoryService.getAll(): Promise<Category[]>
```

**Response:**
```typescript
[
  {
    id: string,
    name: string,
    description: string | null,
    is_active: boolean,
    created_at: string,
    updated_at: string
  }
]
```

### Get Category by ID
```typescript
categoryService.getById(id: string): Promise<Category | null>
```

### Create Category
```typescript
categoryService.create(category: CategoryInsert): Promise<Category>
```

**Parameters:**
```typescript
{
  name: string,
  description?: string,
  is_active: boolean
}
```

**Permissions:** Admin only

### Update Category
```typescript
categoryService.update(id: string, category: CategoryUpdate): Promise<Category>
```

**Permissions:** Admin only

### Delete Category
```typescript
categoryService.delete(id: string): Promise<void>
```

**Permissions:** Admin only

---

## Customers API

### Get All Customers
```typescript
customerService.getAll(): Promise<Customer[]>
```

**Response:**
```typescript
[
  {
    id: string,
    name: string,
    email: string | null,
    phone: string,
    address: string | null,
    loyalty_points: number,
    is_active: boolean,
    created_at: string,
    updated_at: string
  }
]
```

### Get Customer by ID
```typescript
customerService.getById(id: string): Promise<Customer | null>
```

### Get Customer by Phone
```typescript
customerService.getByPhone(phone: string): Promise<Customer | null>
```

### Create Customer
```typescript
customerService.create(customer: CustomerInsert): Promise<Customer>
```

**Parameters:**
```typescript
{
  name: string,
  email?: string,
  phone: string,
  address?: string,
  is_active: boolean
}
```

### Update Customer
```typescript
customerService.update(id: string, customer: CustomerUpdate): Promise<Customer>
```

### Delete Customer
```typescript
customerService.delete(id: string): Promise<void>
```

**Permissions:** Admin only

### Update Loyalty Points
```typescript
customerService.updateLoyaltyPoints(id: string, points: number): Promise<Customer>
```

### Add Loyalty Points
```typescript
customerService.addLoyaltyPoints(id: string, pointsToAdd: number): Promise<Customer>
```

---

## Invoices API

### Get All Invoices
```typescript
invoiceService.getAll(): Promise<InvoiceWithItems[]>
```

Returns all invoices with their line items.

**Response:**
```typescript
[
  {
    id: string,
    invoice_number: string,
    customer_id: string | null,
    customer_name: string,
    customer_phone: string | null,
    customer_address: string | null,
    user_id: string | null,
    subtotal: number,
    tax_rate: number,
    tax_amount: number,
    discount_percentage: number,
    discount_amount: number,
    total_amount: number,
    payment_method: 'cash' | 'card' | 'upi' | 'other' | null,
    payment_status: 'paid' | 'pending' | 'cancelled',
    notes: string | null,
    created_at: string,
    updated_at: string,
    invoice_items: [
      {
        id: string,
        invoice_id: string,
        product_id: string | null,
        product_name: string,
        product_sku: string,
        quantity: number,
        unit_price: number,
        line_total: number,
        created_at: string
      }
    ]
  }
]
```

### Get Invoice by ID
```typescript
invoiceService.getById(id: string): Promise<InvoiceWithItems | null>
```

### Get Invoice by Number
```typescript
invoiceService.getByInvoiceNumber(invoiceNumber: string): Promise<InvoiceWithItems | null>
```

### Generate Invoice Number
```typescript
invoiceService.generateInvoiceNumber(): Promise<string>
```

Generates unique invoice number in format: `INV-YYYYMMDD-XXXX`

### Create Invoice
```typescript
invoiceService.create(invoiceData: CreateInvoiceData): Promise<InvoiceWithItems>
```

**Parameters:**
```typescript
{
  invoice: {
    customer_id?: string,
    customer_name: string,
    customer_phone?: string,
    customer_address?: string,
    user_id?: string,
    subtotal: number,
    tax_rate: number,
    tax_amount: number,
    discount_percentage: number,
    discount_amount: number,
    total_amount: number,
    payment_method: 'cash' | 'card' | 'upi' | 'other',
    payment_status: 'paid' | 'pending' | 'cancelled',
    notes?: string
  },
  items: [
    {
      product_id?: string,
      product_name: string,
      product_sku: string,
      quantity: number,
      unit_price: number,
      line_total: number
    }
  ]
}
```

**Note:** Invoice number is auto-generated. Stock is not automatically decremented - handle separately.

### Update Invoice
```typescript
invoiceService.update(id: string, invoice: Partial<InvoiceInsert>): Promise<Invoice>
```

**Permissions:** Can only update own invoices (or admin can update any)

### Delete Invoice
```typescript
invoiceService.delete(id: string): Promise<void>
```

**Permissions:** Admin only

### Get Sales by Date Range
```typescript
invoiceService.getStatsByDateRange(startDate: string, endDate: string): Promise<Invoice[]>
```

Returns all paid invoices within the date range.

### Get Daily Sales
```typescript
invoiceService.getDailySales(date: string): Promise<Invoice[]>
```

### Get Weekly Sales
```typescript
invoiceService.getWeeklySales(): Promise<Invoice[]>
```

Returns last 7 days of sales.

### Get Monthly Sales
```typescript
invoiceService.getMonthlySales(): Promise<Invoice[]>
```

Returns last 30 days of sales.

### Get Top Products
```typescript
invoiceService.getTopProducts(limit: number = 10): Promise<TopProduct[]>
```

**Response:**
```typescript
[
  {
    product_name: string,
    product_sku: string,
    quantity: number,
    line_total: number
  }
]
```

---

## Analytics API

### Get Dashboard Stats
```typescript
analyticsService.getDashboardStats(): Promise<SalesStats>
```

Returns today's statistics with daily growth.

**Response:**
```typescript
{
  totalRevenue: number,
  totalInvoices: number,
  averageOrderValue: number,
  dailyGrowth: number  // Percentage growth vs yesterday
}
```

### Get Weekly Stats
```typescript
analyticsService.getWeeklyStats(): Promise<SalesStats>
```

Returns last 7 days statistics.

### Get Monthly Stats
```typescript
analyticsService.getMonthlyStats(): Promise<SalesStats>
```

Returns last 30 days statistics.

### Get Chart Data
```typescript
analyticsService.getChartData(days: number = 7): Promise<ChartData[]>
```

Returns daily revenue and invoice count for the specified number of days.

**Response:**
```typescript
[
  {
    date: string,  // e.g., "Jan 15"
    revenue: number,
    invoices: number
  }
]
```

### Get Payment Method Distribution
```typescript
analyticsService.getPaymentMethodDistribution(): Promise<PaymentDistribution[]>
```

Returns breakdown of payment methods used in the last 30 days.

**Response:**
```typescript
[
  {
    method: string,  // 'cash' | 'card' | 'upi' | 'other'
    amount: number,
    percentage: number
  }
]
```

---

## Error Handling

All services throw errors that should be caught and handled:

```typescript
try {
  const products = await productService.getAll();
} catch (error) {
  console.error('Error fetching products:', error);
  // Handle error appropriately
}
```

Common error scenarios:
- Authentication failures
- Permission denied (RLS policies)
- Database constraints violated
- Network issues
- Invalid data format

---

## Row Level Security (RLS)

All tables have RLS enabled with the following general policies:

### Profiles
- All authenticated users can view profiles
- Users can update their own profile
- Admins can insert/delete profiles

### Categories
- All authenticated users can view
- Admins can create/update/delete

### Products
- All authenticated users can view
- Admins can create/update/delete

### Customers
- All authenticated users can view
- All authenticated users can create/update
- Admins can delete

### Invoices
- All authenticated users can view
- All authenticated users can create
- Users can update their own invoices
- Admins can delete

### Invoice Items
- All authenticated users can view
- All authenticated users can create
- Admins can delete

---

## Database Functions

### generate_invoice_number()
Automatically generates sequential invoice numbers for each day.

Format: `INV-YYYYMMDD-XXXX`

Example: `INV-20250115-0001`

---

## Type Definitions

All TypeScript types are available in:
```typescript
import type { Database } from './lib/supabase';

type Product = Database['public']['Tables']['products']['Row'];
type ProductInsert = Database['public']['Tables']['products']['Insert'];
type ProductUpdate = Database['public']['Tables']['products']['Update'];

// Similar for other tables
```

---

## Best Practices

1. **Always handle errors**: Wrap service calls in try-catch blocks
2. **Validate stock**: Check product availability before creating invoices
3. **Use transactions**: For operations affecting multiple tables
4. **Cache when possible**: Store frequently accessed data
5. **Implement loading states**: Show feedback during async operations
6. **Validate user input**: Check data before sending to services
7. **Use TypeScript types**: Leverage type safety throughout

---

## Rate Limiting

Supabase has the following limits on free tier:
- 500MB database size
- 2GB bandwidth
- 50,000 monthly active users
- 500,000 API requests per month

Consider upgrading for production use.

---

## Testing

Example test structure for services:

```typescript
import { productService } from './services/productService';

describe('Product Service', () => {
  test('should fetch all products', async () => {
    const products = await productService.getAll();
    expect(Array.isArray(products)).toBe(true);
  });

  test('should create product', async () => {
    const newProduct = {
      sku: 'TEST-001',
      name: 'Test Product',
      price: 100,
      stock_quantity: 10,
      low_stock_threshold: 5,
      is_active: true
    };

    const product = await productService.create(newProduct);
    expect(product.sku).toBe('TEST-001');
  });
});
```
