# Single Level of Abstraction (SLAP)

Each function must operate at exactly ONE level of abstraction:
- **High-level** functions orchestrate steps by calling named helpers — no inline detail
- **Low-level** functions do one concrete thing — no orchestration logic
- If a function mixes high-level flow with low-level detail, extract the detail into a dedicated function
- Aim for functions of 5–15 lines; anything longer is a signal to split further

**WHY**: When you extract complex logic to well-named functions, the code becomes self-documenting and eliminates the need for explanatory comments.

## Bad Example: Mixed Abstraction Levels

```typescript
async function processOrder(orderId: string) {
    // Mixed high-level orchestration with low-level details
    const order = await db.query('SELECT * FROM orders WHERE id = ?', [orderId]);
    
    if (!order.items || order.items.length === 0) {
        throw new Error('No items in order');
    }
    
    let total = 0;
    for (const item of order.items) {
        const price = item.quantity * item.unitPrice;
        if (item.discount) {
            total += price * (1 - item.discount);
        } else {
            total += price;
        }
    }
    
    if (order.couponCode) {
        const coupon = await db.query('SELECT * FROM coupons WHERE code = ?', [order.couponCode]);
        if (coupon && coupon.isValid) {
            total -= coupon.amount;
        }
    }
    
    await db.query('UPDATE orders SET total = ?, status = ? WHERE id = ?', 
        [total, 'processed', orderId]);
}
```

## Good Example: Single Level of Abstraction

```typescript
async function processOrder(orderId: string) {
    const order = await fetchOrder(orderId);
    validateOrderHasItems(order);
    const subtotal = calculateOrderSubtotal(order.items);
    const total = await applyDiscounts(subtotal, order.couponCode);
    await saveProcessedOrder(orderId, total);
}

async function fetchOrder(orderId: string) {
    return db.query('SELECT * FROM orders WHERE id = ?', [orderId]);
}

function validateOrderHasItems(order: Order) {
    if (!order.items || order.items.length === 0) {
        throw new Error('No items in order');
    }
}

function calculateOrderSubtotal(items: OrderItem[]): number {
    return items.reduce((sum, item) => sum + calculateItemPrice(item), 0);
}

function calculateItemPrice(item: OrderItem): number {
    const price = item.quantity * item.unitPrice;
    return item.discount ? price * (1 - item.discount) : price;
}

async function applyDiscounts(subtotal: number, couponCode?: string): Promise<number> {
    if (!couponCode) return subtotal;
    
    const discount = await fetchCouponDiscount(couponCode);
    return subtotal - discount;
}

async function fetchCouponDiscount(couponCode: string): Promise<number> {
    const coupon = await db.query('SELECT * FROM coupons WHERE code = ?', [couponCode]);
    return (coupon && coupon.isValid) ? coupon.amount : 0;
}

async function saveProcessedOrder(orderId: string, total: number) {
    await db.query('UPDATE orders SET total = ?, status = ? WHERE id = ?', 
        [total, 'processed', orderId]);
}
```

Rationale: Readers should be able to understand what a function does without switching mental gears between "what" and "how". Each function name tells you exactly what it does, eliminating the need for comments.

## Code Quality Checklist Addition

- [ ] Each function operates at a single level of abstraction (SLAP)
- [ ] Functions are 5–15 lines (longer functions are split into helpers)
- [ ] Function names clearly describe what they do (no explanatory comments needed)
