# 🔄 How to Update Your Frappe (Safe & Production Ready Guide)

A complete guide to safely update your Frappe/ERPNext system with proper precautions, best practices, and production-safe workflow.

---

## 📌 Table of Contents

* [Introduction](#introduction)
* [Important Warning](#important-warning)
* [Update Commands](#update-commands)
* [Best Practice Strategy](#best-practice-strategy)
* [Recommended Workflow](#recommended-workflow)
* [Troubleshooting](#troubleshooting)
* [Author](#author)
* [Support](#support)
* [License](#license)

---

## 📖 Introduction

Updating Frappe is essential for:

* 🔐 Security patches
* 🐞 Bug fixes
* 🚀 Performance improvements
* ✨ New features

But doing it incorrectly can break your production system — so follow this guide carefully.

---

## ⚠️ Important Warning

> **ALWAYS take backup before updating**
> Skipping backup = risk of data loss ❌

---

## 🔄 Update Commands

### 🔹 Step 1: Take Backup (VERY IMPORTANT)

```bash
bench --site yoursite backup
```

---

### 🔹 Step 2: Update Apps

```bash
bench update --patch
```

---

### 🔹 Step 3: Run Migration

```bash
bench migrate
```

---

## ⚙️ Best Practice Strategy

### 🔹 If You Are on Production Server:

* ✅ Take full backup (Database + Files)
* ✅ Test update on staging server (if possible)
* ✅ Run update during low traffic time

---

### 🔹 Priority Order (Recommended)

1. 🔥 **Frappe** (Security fixes)
2. 📦 **ERPNext**
3. 👨‍💼 **Frappe HR**

---

## 🚀 Recommended Workflow

If you are:

* Working with Frappe migration
* Debugging issues
* Managing live server

👉 Follow this exact flow:

1. Take backup
2. Run update during low traffic time
3. Monitor logs carefully

```bash
bench update --patch
bench migrate
```

---

## 🛠️ Troubleshooting

* ❌ **Update failed midway**
  → Restore backup immediately

* ❌ **Site not loading after update**
  → Run:

  ```bash
  bench restart
  ```

* ❌ **Errors during migration**
  → Check logs:

  ```bash
  bench logs
  ```

---

## 👨‍💻 Author

Created by **DeveloperKK**
🌐 Website: https://developerkk.in

---

## 💖 Support

**Buy Me a Coffee ☕**
👉 https://developerkk.in/buy_me_a_coffee

Your support helps create more:

* Frappe Tutorials
* ERPNext Guides
* DevOps & Automation Content 🚀

---

## 💸 Let’s Earn Together!

Refer clients and earn:
👉 **20% commission on every successful project referral**

---

## 📞 Need Help?

* 📧 Email: [info@developerkk.in](mailto:info@developerkk.in)
* 🌐 Website: https://developerkk.in

---

## 📄 License

This project is open-source and free to use for educational and professional purposes.
