# 🔄 Inverting radcheck Behavior in FreeRADIUS

This guide shows you how to **reverse the default behavior** of FreeRADIUS with SQL authentication:  
✅ **Allow users NOT found in `radcheck`**  
⛔ **Reject users listed in `radcheck`**

> Use case: When you want to block only specific users listed in your database, while allowing everyone else to authenticate.

---

## 📦 Requirements

- FreeRADIUS 3.x
- SQL module enabled (e.g., MySQL or MariaDB)
- Working database schema (with `radcheck`)

---

## ⚙️ How It Works

By default, FreeRADIUS accepts users **only if they exist** in the `radcheck` table.  
We want to **flip this logic**:

| User in `radcheck` | Access   |
|--------------------|----------|
| ❌ Not found        | ✅ Accept |
| ✅ Found            | ❌ Reject |
