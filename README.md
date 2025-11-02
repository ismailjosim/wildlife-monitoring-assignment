
# 🧾 5 Questions & Answers (PostgreSQL)

## **1️⃣ What is PostgreSQL?**

**Answer:**
PostgreSQL হলো একটি **open-source relational database management system (RDBMS)** যা **SQL (Structured Query Language)** ব্যবহার করে ডেটা সংরক্ষণ ও manage করে।
এটি big & complex ডেটাসেট manage করার জন্য খুবই helpful features প্রদান করে।

**Main Features:**

* ✅ **ACID compliance:** ডেটার নিরাপত্তা ও consistency বজায় রাখে
* 🔑 **Table relationship support:** Primary Key ও Foreign Key ব্যবহার
* 🧩 **Extension ও JSON data support**
* ⚡ **High performance** ও concurrency control

---

### **2️⃣ What is the purpose of a database schema in PostgreSQL?**

**Answer:**
**Database Schema** হলো ডাটাবেজের ভিতরের একটি **structure বা নকশা**, যেখানে টেবিল, ভিউ, ফাংশন, ইনডেক্স ইত্যাদি সংগঠিতভাবে রাখা হয়।
এটি ডেটাকে আলাদা আলাদা অংশে ভাগ করে এবং বড় প্রজেক্টে একাধিক ইউজারের কাজ পরিচালনা সহজ করে।

**Example:**

* `public` → ডিফল্ট স্কিমা
* `admin` → নির্দিষ্ট ইউজারদের জন্য বিশেষ স্কিমা

---

### **3️⃣ Explain the Primary Key and Foreign Key concepts in PostgreSQL.**

**Primary Key:**

* একটি টেবিলের প্রতিটি সারিকে (row) আলাদাভাবে চিহ্নিত করে।
* এটি অবশ্যই **unique** এবং **NOT NULL** হতে হবে।

**Foreign Key:**

* একটি টেবিলের কোনো কলাম অন্য টেবিলের **Primary Key** কে রেফার করে।
* এর মাধ্যমে দুই টেবিলের মধ্যে **relationship** তৈরি হয়।

---

### **4️⃣ Explain the purpose of the WHERE clause in a SELECT statement.**

**Answer:**
`WHERE` clause ব্যবহার করা হয় নির্দিষ্ট শর্তের ভিত্তিতে ডেটা **filter** করতে।
এটি শুধুমাত্র সেই সারিগুলো দেখায় যেগুলো **condition পূরণ করে**।

**Example:**

```sql
SELECT *
FROM rangers
WHERE region = 'River Delta';
```

---

### **5️⃣ Explain the GROUP BY clause and its role in aggregation operations.**

**Answer:**
`GROUP BY` clause ব্যবহার করা হয় একই ধরনের মান থাকা **rows গুলোকে একত্রিত করে গ্রুপে ভাগ** করতে।
এটি সাধারণত **aggregate functions** (যেমন `COUNT()`, `SUM()`, `AVG()`, `MAX()`, `MIN()`) এর সাথে ব্যবহার করা হয়।

**Example:**

```sql
SELECT region, COUNT(*) AS total_rangers
FROM rangers
GROUP BY region;
```

**Explanation:**
এখানে `rangers` টেবিলের ডেটা `region` অনুযায়ী ভাগ করা হয়েছে এবং `COUNT()` দিয়ে দেখা হচ্ছে প্রতিটি region-এ কতজন রেঞ্জার আছে।
