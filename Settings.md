module: core

MODEL
```ts
const schema = new mongoose.Schema({
    school: { type: mongoose.Schema.Types.ObjectId, ref: 'schools' },
    enabledFeatures: [Number],
    smsSenderId: String,
   
    billingAddress: String,
    billingTaxNo: String,
    contactName: String,
    contactEmail: String,
    contactPhone: String,

    enabledDept: { type: Boolean, default: true },
    enabledCourse: { type: Boolean, default: true },
    enabledYear: { type: Boolean, default: true },
    enabledSemester: { type: Boolean, default: true },
    enabledBranch: { type: Boolean, default: true },
    enabledClazz: { type: Boolean, default: true },
    enabledSection: { type: Boolean, default: true },

    reportHead1: String,
    reportHead2: String,
    reportHead3: String,

    reportFooter1: String,
    reportFooter2: String,
    reportFooter3: String,

    logo: String,

    reportHeaders: {
        line1: { text: String, fontSize: Number, fontStyle: String, align: String },
        line2: { text: String, fontSize: Number, fontStyle: String, align: String },
        line3: { text: String, fontSize: Number, fontStyle: String, align: String },
    },

    reportFooters: {
        line1: { text: String, fontSize: Number, fontStyle: String, align: String },
        line2: { text: String, fontSize: Number, fontStyle: String, align: String },
        line3: { text: String, fontSize: Number, fontStyle: String, align: String },
    },

    docSize: Number,
}, { timestamps: true });
```

API
```ts
router.get("/api/school-settings", AuthCtrl.checkUserIdToken, SettingCtrl.getSchoolSettings);
router.put("/api/settings/:settingId", AuthCtrl.checkUserIdToken, SettingCtrl.updateSetting);
router.get("/api/settings", AuthCtrl.checkUserIdToken, AuthCtrl.ensureSuperAdmin, SettingCtrl.getAllSettings);
router.put("/api/settings/:settingId/logo", AuthCtrl.checkUserIdToken, logoUpload.single('logo'), UploadFileCtrl.ensurePublicFile, UploadFileCtrl.createUploadFile, SettingCtrl.updateLogo);

```