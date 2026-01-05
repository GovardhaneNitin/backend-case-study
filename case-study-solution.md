# StockFlow Case Study - Solution

**Name:** Nitin Govardhane  
**Position:** Backend Engineering Intern  
**Date:** 6th January 2026

---

## Part 1: Code Review & Debugging

### Original Code Review

Looking at this code, I found a few issues that could cause problems in production:

### Issues I Found:

**1. No Input Validation**

The code directly accesses `data['name']`, `data['sku']`, etc. without checking if they exist. If someone sends incomplete JSON, it will crash with a KeyError.

*What could go wrong:* API will return 500 Internal Server Error if any field is missing. Users won't know what went wrong.

**2. No Duplicate SKU Check**

The requirements say SKUs must be unique, but we're not checking if the SKU already exists before inserting.

*What could go wrong:* Either the database will throw an error (if there's a unique constraint) and the API crashes, or worse - we get duplicate SKUs which messes up the entire inventory system.

**3. Two Separate Commits - No Transaction**

There are two `db.session.commit()` calls. If the first one succeeds but the second one fails, we end up with a product that has no inventory record. That's a mess.

*What could go wrong:* Orphan products without inventory data. Then when someone tries to view stock levels, they might get errors or see wrong data.

**4. No Error Handling**

There's no try-except anywhere. Any database error will crash the endpoint.

**5. No HTTP Status Codes**

The function just returns a dict but doesn't specify 201 for created resource. It'll default to 200 which is technically not correct for POST creating a resource.

**6. Price Validation Missing**

Price should probably be positive and the requirements mention it can be decimal. We're not validating this at all.

**7. What if initial_quantity is negative?**

Nobody's checking if quantity makes sense.

### Fixed Version:

```python
from flask import jsonify
from sqlalchemy.exc import IntegrityError

@app.route('/api/products', methods=['POST'])
def create_product():
    data = request.json
    
    # Check if request body exists
    if not data:
        return jsonify({"error": "Request body is required"}), 400
    
    # Validate required fields
    required_fields = ['name', 'sku', 'price', 'warehouse_id']
    missing = [field for field in required_fields if field not in data]
    if missing:
        return jsonify({"error": f"Missing required fields: {missing}"}), 400
    
    # Validate price is positive
    if data['price'] <= 0:
        return jsonify({"error": "Price must be greater than 0"}), 400
    
    # Validate initial_quantity if provided
    initial_quantity = data.get('initial_quantity', 0)  # default to 0 if not provided
    if initial_quantity < 0:
        return jsonify({"error": "Initial quantity cannot be negative"}), 400
    
    # Check if SKU already exists
    existing = Product.query.filter_by(sku=data['sku']).first()
    if existing:
        return jsonify({"error": "SKU already exists"}), 409  # 409 Conflict
    
    # Check if warehouse exists
    warehouse = Warehouse.query.get(data['warehouse_id'])
    if not warehouse:
        return jsonify({"error": "Warehouse not found"}), 404
    
    try:
        # Create product and inventory in a single transaction
        product = Product(
            name=data['name'],
            sku=data['sku'],
            price=data['price'],
            warehouse_id=data['warehouse_id']
        )
        db.session.add(product)
        db.session.flush()  # Gets us the product.id without committing
        
        inventory = Inventory(
            product_id=product.id,
            warehouse_id=data['warehouse_id'],
            quantity=initial_quantity
        )
        db.session.add(inventory)
        
        # Single commit for both operations
        db.session.commit()
        
        return jsonify({
            "message": "Product created successfully",
            "product_id": product.id
        }), 201
        
    except IntegrityError:
        db.session.rollback()
        return jsonify({"error": "Database error - possibly duplicate entry"}), 409
    except Exception as e:
        db.session.rollback()
        return jsonify({"error": "Something went wrong"}), 500
```

### Quick note on something I'm not 100% sure about:

The original code has `warehouse_id` in the Product table itself. But the requirements say "products can exist in multiple warehouses". So shouldn't warehouse_id NOT be in the Product table? That should only be in the Inventory table. But I fixed what was given and kept that structure. Would ask the team about this.

---

## Part 2: Database Design

### My Schema Design:

```sql
-- Companies table
CREATE TABLE companies (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Warehouses belong to companies
CREATE TABLE warehouses (
    id SERIAL PRIMARY KEY,
    company_id INT NOT NULL REFERENCES companies(id),
    name VARCHAR(255) NOT NULL,
    address TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Product types for different threshold settings
CREATE TABLE product_types (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    low_stock_threshold INT DEFAULT 10
);

-- Products table
CREATE TABLE products (
    id SERIAL PRIMARY KEY,
    company_id INT NOT NULL REFERENCES companies(id),
    product_type_id INT REFERENCES product_types(id),
    name VARCHAR(255) NOT NULL,
    sku VARCHAR(100) NOT NULL UNIQUE,
    description TEXT,
    price DECIMAL(10, 2) NOT NULL,
    is_bundle BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- For bundle products - which products are inside a bundle
CREATE TABLE bundle_items (
    id SERIAL PRIMARY KEY,
    bundle_product_id INT NOT NULL REFERENCES products(id),
    component_product_id INT NOT NULL REFERENCES products(id),
    quantity INT NOT NULL DEFAULT 1,
    CONSTRAINT different_products CHECK (bundle_product_id != component_product_id)
);

-- Inventory - tracks quantity per product per warehouse
CREATE TABLE inventory (
    id SERIAL PRIMARY KEY,
    product_id INT NOT NULL REFERENCES products(id),
    warehouse_id INT NOT NULL REFERENCES warehouses(id),
    quantity INT NOT NULL DEFAULT 0,
    last_updated TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(product_id, warehouse_id)
);

-- Suppliers
CREATE TABLE suppliers (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    contact_email VARCHAR(255),
    phone VARCHAR(50),
    address TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Which supplier provides which product (many-to-many)
CREATE TABLE product_suppliers (
    id SERIAL PRIMARY KEY,
    product_id INT NOT NULL REFERENCES products(id),
    supplier_id INT NOT NULL REFERENCES suppliers(id),
    is_primary BOOLEAN DEFAULT FALSE,
    unit_cost DECIMAL(10, 2),
    lead_time_days INT,
    UNIQUE(product_id, supplier_id)
);

-- Track inventory changes over time
CREATE TABLE inventory_history (
    id SERIAL PRIMARY KEY,
    inventory_id INT NOT NULL REFERENCES inventory(id),
    product_id INT NOT NULL,
    warehouse_id INT NOT NULL,
    quantity_change INT NOT NULL,
    quantity_after INT NOT NULL,
    change_type VARCHAR(50),  -- 'sale', 'restock', 'adjustment', 'transfer'
    reference_id INT,  -- could link to order or transfer
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Sales tracking (needed for "recent sales activity")
CREATE TABLE sales (
    id SERIAL PRIMARY KEY,
    company_id INT NOT NULL REFERENCES companies(id),
    product_id INT NOT NULL REFERENCES products(id),
    warehouse_id INT NOT NULL REFERENCES warehouses(id),
    quantity INT NOT NULL,
    sale_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Indexes for performance
CREATE INDEX idx_inventory_product ON inventory(product_id);
CREATE INDEX idx_inventory_warehouse ON inventory(warehouse_id);
CREATE INDEX idx_products_company ON products(company_id);
CREATE INDEX idx_products_sku ON products(sku);
CREATE INDEX idx_warehouses_company ON warehouses(company_id);
CREATE INDEX idx_sales_product ON sales(product_id);
CREATE INDEX idx_sales_date ON sales(sale_date);
CREATE INDEX idx_inventory_history_date ON inventory_history(created_at);
```

### Questions I'd Ask the Product Team:

1. **About bundles:** When we sell a bundle, do we automatically reduce inventory of component products? Or are bundles tracked separately?

2. **Suppliers and companies:** Can one supplier work with multiple companies, or is each supplier tied to one company?

3. **Low stock threshold:** Is threshold set per product, per product type, or per product-warehouse combo? I assumed product type but not sure.

4. **Recent sales activity:** What counts as "recent"? Last 7 days? 30 days? Should this be configurable?

5. **Multi-currency:** Is price always in one currency or do we need to support multiple currencies?

6. **Soft delete:** When products are discontinued, do we hard delete or soft delete them? Probably need an `is_active` flag?

7. **Warehouse transfers:** Do we need to track when inventory moves between warehouses?

8. **User/auth:** Who can access what? Do we need user management and permissions?

### Why I Made These Decisions:

- **Separate inventory table:** Because products can be in multiple warehouses, I need a junction table between products and warehouses with the quantity.

- **product_suppliers table:** Many-to-many because one product might have multiple suppliers (like a backup supplier) and one supplier definitely provides many products.

- **inventory_history table:** Requirements say track when inventory changes, so I need a log of all changes.

- **is_bundle flag + bundle_items:** To handle bundles, I mark products as bundles and use a separate table to track what's inside them.

- **Indexes:** Added indexes on columns we'll query frequently - foreign keys and dates we'll filter on.

---

## Part 3: API Implementation

**Note:**  
I've implemented this logic using plain Python and raw SQL (psycopg2) to keep the solution framework-agnostic and focus on business logic, query design, and edge cases. This function can be easily wrapped in any web framework if needed.

### Assumptions I'm Making:

1. "Recent sales activity" means sales in the last 30 days
2. Low stock threshold comes from the product_type table
3. Days until stockout = current_stock / average daily sales (from last 30 days)
4. We return the primary supplier for each product
5. Using Python/Flask since that's what Part 1 used

### Implementation:

```python
import psycopg2
from datetime import datetime, timedelta

def get_db_connection():
    """Create database connection - in real app, use connection pooling"""
    return psycopg2.connect(
        host="localhost",
        database="stockflow",
        user="db_user",
        password="db_password"
    )

def get_low_stock_alerts(company_id):
    """
    Returns low-stock alerts for a company.
    Only includes products that:
    - Have stock below their threshold
    - Have had sales activity in the last 30 days
    
    Returns: dict with alerts list and total count, or error dict
    """
    
    conn = None
    cursor = None
    
    try:
        conn = get_db_connection()
        cursor = conn.cursor()
        
        # First check if company exists
        cursor.execute("SELECT id FROM companies WHERE id = %s", (company_id,))
        if cursor.fetchone() is None:
            return {"error": "Company not found"}, 404
        
        # Define what "recent" means - last 30 days
        thirty_days_ago = datetime.utcnow() - timedelta(days=30)
        
        # Main query - gets low stock products with recent sales
        query = """
            WITH recent_sales AS (
                -- Get products that had sales in last 30 days with avg daily sales
                SELECT 
                    product_id,
                    warehouse_id,
                    SUM(quantity) as total_sold,
                    SUM(quantity) / 30.0 as avg_daily_sales
                FROM sales
                WHERE company_id = %s
                  AND sale_date >= %s
                GROUP BY product_id, warehouse_id
            )
            SELECT 
                p.id as product_id,
                p.name as product_name,
                p.sku,
                w.id as warehouse_id,
                w.name as warehouse_name,
                i.quantity as current_stock,
                pt.low_stock_threshold as threshold,
                rs.avg_daily_sales,
                s.id as supplier_id,
                s.name as supplier_name,
                s.contact_email as supplier_email
            FROM products p
            INNER JOIN inventory i ON p.id = i.product_id
            INNER JOIN warehouses w ON i.warehouse_id = w.id
            INNER JOIN product_types pt ON p.product_type_id = pt.id
            INNER JOIN recent_sales rs ON p.id = rs.product_id 
                                      AND w.id = rs.warehouse_id
            LEFT JOIN product_suppliers ps ON p.id = ps.product_id 
                                          AND ps.is_primary = TRUE
            LEFT JOIN suppliers s ON ps.supplier_id = s.id
            WHERE p.company_id = %s
              AND i.quantity < pt.low_stock_threshold
            ORDER BY 
                CASE 
                    WHEN rs.avg_daily_sales > 0 
                    THEN i.quantity / rs.avg_daily_sales 
                    ELSE 999999 
                END ASC
        """
        
        cursor.execute(query, (company_id, thirty_days_ago, company_id))
        rows = cursor.fetchall()
        
        # Build response
        alerts = []
        for row in rows:
            (product_id, product_name, sku, warehouse_id, warehouse_name,
             current_stock, threshold, avg_daily_sales,
             supplier_id, supplier_name, supplier_email) = row
            
            # Calculate days until stockout
            if avg_daily_sales and avg_daily_sales > 0:
                days_until_stockout = int(current_stock / avg_daily_sales)
            else:
                days_until_stockout = None
            
            alert = {
                "product_id": product_id,
                "product_name": product_name,
                "sku": sku,
                "warehouse_id": warehouse_id,
                "warehouse_name": warehouse_name,
                "current_stock": current_stock,
                "threshold": threshold,
                "days_until_stockout": days_until_stockout
            }
            
            # Add supplier info if available
            if supplier_id:
                alert["supplier"] = {
                    "id": supplier_id,
                    "name": supplier_name,
                    "contact_email": supplier_email
                }
            else:
                alert["supplier"] = None
            
            alerts.append(alert)
        
        return {
            "alerts": alerts,
            "total_alerts": len(alerts)
        }, 200
        
    except Exception as e:
        print(f"Error fetching low stock alerts: {str(e)}")
        return {"error": "Failed to fetch alerts"}, 500
        
    finally:
        # Always close cursor and connection
        if cursor:
            cursor.close()
        if conn:
            conn.close()


# Example usage:
if __name__ == "__main__":
    company_id = 1
    result, status_code = get_low_stock_alerts(company_id)
    
    if status_code == 200:
        print(f"Found {result['total_alerts']} low stock alerts")
        for alert in result['alerts']:
            print(f"  - {alert['product_name']}: {alert['current_stock']} left")
    else:
        print(f"Error: {result['error']}")
```

### Edge Cases I Considered:

1. **Company doesn't exist:** Return 404
2. **No low stock products:** Return empty alerts array with total_alerts = 0
3. **Product has no sales:** Won't show up because we inner join with recent sales (per requirements)
4. **No primary supplier:** Use outer join, return null for supplier
5. **Division by zero:** Check if avg_daily_sales > 0 before calculating days_until_stockout
6. **Database error:** Wrapped in try-except, return 500

### Things I'm Not Sure About:

- The SQL query is pretty complex. In a real scenario, I might break this into multiple queries if performance is an issue, or use raw SQL.
- I assumed we want to sort by most urgent first, but maybe the team wants different sorting?
- Should there be pagination if a company has hundreds of low-stock items?

---

## Summary of Assumptions Made:

1. Products belong to a company (added company_id to products)
2. "Recent sales" = last 30 days
3. Threshold is defined at product_type level
4. Each product can have one primary supplier
5. SKU is unique globally across all companies
6. We're using PostgreSQL (SERIAL, etc.)
7. Dates are stored in UTC
8. Bundle inventory is managed separately from component inventory

---

## Questions I'd Bring to the Live Session:

1. The original Product model has warehouse_id - is this intentional or should products not be tied to a specific warehouse?
2. How should bundles affect inventory when sold?
3. What's the expected scale? Number of products, warehouses, transactions per day?
4. Should the low-stock API support filtering by warehouse?
5. Do we need real-time alerts (websockets) or is polling this endpoint enough?
