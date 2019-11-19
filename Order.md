module: order

MODEL:

```
const schema = new mongoose.Schema({
    school: { type: mongoose.Schema.Types.ObjectId, ref: 'schools' },
    salesOrg: { type: mongoose.Schema.Types.ObjectId, ref: 'schools' },
    salesUser: { type: mongoose.Schema.Types.ObjectId, ref: 'users' },
    invoice: { type: mongoose.Schema.Types.ObjectId, ref: 'billinginvoices' },

    isCanceled: { type: Boolean, default: false },
    isDelivered: { type: Boolean, default: false },

    orderNo: Number,
    products: [{
        product: { type: mongoose.Schema.Types.ObjectId, ref: 'billingproducts' },
        quantity: Number,
        price: Number,
        netAmount: Number,
        taxAmount: Number,
        taxPercent: Number,
        totalAmount: Number,
        isDelivered: Boolean,
    }],
}, { timestamps: true });

```

API:

```
router.get("/api/orders", AuthCtrl.checkUserIdToken, OrderCtrl.getAllOrders);
router.get("/api/orders/:orderId", AuthCtrl.checkUserIdToken, OrderCtrl.getOrder);
router.post("/api/orders", AuthCtrl.checkUserIdToken, OrderCtrl.createOrder2);
```