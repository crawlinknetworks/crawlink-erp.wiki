module: core
MODEL
```ts
const categorySchema = new mongoose.Schema({
    school: { type: mongoose.Schema.Types.ObjectId, ref: 'schools' },
    registrationFee: { type: Boolean, default: true },  // Always true
    smsBalance: { type: Number, default: 10 },           // Remaining sms Balance
    allowedUsers: { type: Number, default: 10 },           // allocated users count
    allowedFeatures: [Number],
    plan:String,
    planExpiryAt: {type: Date, defaut: new Date()},      // Subscription expiry date

    // requestBalance: { type: Number, default: 0 },
    // storageBalance: { type: Number, default: 0 },
    // emailBalance: { type: Number, default: 0 },
    // voiceSmsBalance: { type: Number, default: 0 },
    // sitePageBalance: { type: Number, default: 0 },
    // siteTicketBalance: { type: Number, default: 0 },

    // docSize: Number,
}, { timestamps: true });
```

API
```ts
router.get("/api/school-billings", AuthCtrl.checkUserIdToken, BillingCtrl.getSchoolBillings);
router.get("/api/billings", AuthCtrl.checkUserIdToken, AuthCtrl.ensureSuperAdmin, BillingCtrl.getAllBillings);
router.get("/api/billings/:billingId", AuthCtrl.checkUserIdToken, AuthCtrl.ensureSuperAdmin, BillingCtrl.getBilling);
router.post("/api/billings", AuthCtrl.checkUserIdToken, AuthCtrl.ensureSuperAdmin, BillingCtrl.createBilling);
router.put("/api/billings/:billingId", AuthCtrl.checkUserIdToken, AuthCtrl.ensureSuperOrSalesUser, BillingCtrl.updateBilling);
```