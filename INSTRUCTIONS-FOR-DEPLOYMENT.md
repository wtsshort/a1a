# 🚀 WTSSHORT - مشروع جاهز للنشر على Vercel

## 📋 **خطوات النشر السريعة:**

### 1️⃣ **قبل الرفع - تعديل ملف واحد:**
```bash
# في المجلد المستخرج:
rm package.json
mv package-ready.json package.json
```

### 2️⃣ **رفع على Vercel:**
1. اذهب إلى vercel.com
2. سجل دخول/إنشاء حساب مجاني  
3. اسحب المجلد كاملاً وأفلته
4. Vercel سيكتشف المشروع تلقائياً

### 3️⃣ **إعداد قاعدة البيانات (Neon):**
1. اذهب إلى neon.tech
2. إنشاء حساب مجاني
3. إنشاء مشروع جديد
4. انسخ `DATABASE_URL`

### 4️⃣ **إعداد المتغيرات في Vercel:**
```
DATABASE_URL=postgresql://username:password@host.neon.tech/dbname?sslmode=require
GOOGLE_AI_API_KEY=your_google_ai_key
OPENAI_API_KEY=your_openai_key  
ADMIN_PASSWORD=your_secure_password
```

### 5️⃣ **إنشاء الجداول في قاعدة البيانات:**
```sql
-- في Neon SQL Editor:
CREATE TABLE whatsapp_links (
  id VARCHAR PRIMARY KEY DEFAULT gen_random_uuid(),
  title VARCHAR(100),
  phone_number VARCHAR(20) NOT NULL,
  message TEXT,
  generated_link TEXT NOT NULL,
  custom_slug VARCHAR(50) UNIQUE,
  short_url VARCHAR(100),
  click_count INTEGER DEFAULT 0,
  expires_at TIMESTAMP,
  is_protected BOOLEAN DEFAULT FALSE,
  password VARCHAR(255),
  tags TEXT,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE blog_posts (
  id VARCHAR PRIMARY KEY DEFAULT gen_random_uuid(),
  title VARCHAR(255) NOT NULL,
  slug VARCHAR(255) NOT NULL UNIQUE,
  content TEXT NOT NULL,
  excerpt TEXT,
  author VARCHAR(100),
  category VARCHAR(50),
  status VARCHAR(20) DEFAULT 'draft',
  views INTEGER DEFAULT 0,
  featured_image TEXT,
  meta_title VARCHAR(70),
  meta_description VARCHAR(160),
  keywords TEXT,
  og_title VARCHAR(70),
  og_description VARCHAR(160),
  focus_keyword VARCHAR(100),
  language VARCHAR(5) DEFAULT 'ar',
  reading_time INTEGER DEFAULT 0,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);
```

## ✅ **المميزات المتاحة:**
- 🔗 مولد روابط واتساب مع رسائل مخصصة
- 📊 إحصائيات وتحليلات متقدمة  
- 📰 مدونة كاملة مع نظام إدارة المحتوى
- 🤖 ذكاء اصطناعي لتوليد المقالات والصور
- 👨‍💼 لوحة إدارة محمية (yoursite.com/admin)
- 🌐 دعم كامل للعربية والإنجليزية
- 📱 تصميم متجاوب على جميع الأجهزة

## 🔑 **بيانات الدخول الافتراضية:**
- **صفحة الإدارة:** yoursite.com/admin
- **كلمة المرور:** admin123 (غيّرها من إعدادات Vercel)

## 🌐 **بعد النشر:**
سيعمل المشروع على: `your-project.vercel.app`

**💡 ملاحظة:** تأكد من إعداد جميع المتغيرات في Vercel لضمان عمل جميع المميزات!