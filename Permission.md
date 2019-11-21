model: core

MODEL:

```
const schema = new mongoose.Schema({
    org: { type: mongoose.Schema.Types.ObjectId, ref: 'organizations' },
    user: { type: mongoose.Schema.Types.ObjectId, ref: 'users' },
    roles: [{
        _id: false,
        fid: Number,    // feature id
        perm: Number,   // permission 1,2,3,4,5,
    }],
}, { timestamps: true });

```

API:
```
router.get("/api/user-permissions", AuthCtrl.checkUserIdToken, PermissionCtrl.getUserPermission);
router.get("/api/permissions", AuthCtrl.checkUserIdToken, PermissionCtrl.getAllPermissions);
router.get("/api/permissions/:permissionId", AuthCtrl.checkUserIdToken, PermissionCtrl.getPermission);
router.post("/api/permissions", AuthCtrl.checkUserIdToken, PermissionCtrl.createPermission);
router.put("/api/permissions/:permissionId", AuthCtrl.checkUserIdToken, PermissionCtrl.updatePermission);
router.delete("/api/permissions/:permissionId", AuthCtrl.checkUserIdToken, PermissionCtrl.deletePermission);

```