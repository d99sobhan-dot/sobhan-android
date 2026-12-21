# راهنمای انتقال پروژه SOBHAN به GitHub فقط با گوشی

## نکته
من به حساب GitHub شما دسترسی ندارم و نمی‌توانم بدون مجوز/اتصال حساب، مخزن را از طرف شما ایجاد یا push کنم. این فایل را می‌توانید از طریق مرورگر گوشی منتقل کنید.

## روش پیشنهادی با GitHub Codespaces
1. در مرورگر گوشی وارد https://github.com شوید.
2. یک مخزن جدید بسازید؛ مثلاً نام آن را `sobhan-android` بگذارید و فعلاً گزینه Add README را فعال نکنید.
3. از صفحه مخزن، دکمه `Code` را بزنید و `Create codespace on main` را انتخاب کنید. اگر Codespaces در حساب شما فعال نیست یا سهمیه رایگان تمام شده، از روش جایگزین پایین استفاده کنید.
4. در Codespaces، پنجره Terminal را باز کنید.
5. فایل ZIP پروژه را از گوشی به Codespaces آپلود کنید (پنل Explorer → Upload) و نام فایل را `SOBHAN-Android-Phone-Optimized.zip` بگذارید.
6. در Terminal این دستورها را اجرا کنید:

```bash
unzip -o SOBHAN-Android-Phone-Optimized.zip -d /tmp/sobhan
find /tmp/sobhan -mindepth 1 -maxdepth 1 -type d
```

7. خروجی دستور دوم نام پوشه پروژه را نشان می‌دهد. وارد همان پوشه شوید؛ برای نمونه:

```bash
cd /tmp/sobhan/AI-Viral-Studio-Android
cp -a . /workspaces/$(basename "$GITHUB_REPOSITORY")/
```

اگر مسیر Codespaces متفاوت بود، از پنل Explorer پوشه پروژه را به ریشه مخزن منتقل کنید.
8. در Terminal ریشه مخزن اجرا کنید:

```bash
git add .
git commit -m "Add SOBHAN Android project"
git push origin main
```

## ساخت APK
پس از push، در صفحه مخزن به زبانه `Actions` بروید. Workflow ساخت اندروید را انتخاب کنید و اگر دکمه `Run workflow` دارد، آن را اجرا کنید. پس از پایان موفق، بخش Artifacts را باز کنید و APK را دانلود کنید.

## جایگزین بدون Codespaces
می‌توانید در مرورگر گوشی از یک محیط توسعه ابری سازگار با Git استفاده کنید، یا از رایانه فرد مورد اعتماد کمک بگیرید. رابط وب GitHub امکان آپلود فایل‌های متعدد را دارد، اما معمولاً فایل ZIP را به‌صورت خودکار به ساختار پروژه استخراج نمی‌کند.

## امنیت
- فایل‌های `.env`، کلیدهای API، توکن YouTube و رمزهای سرور را هرگز commit نکنید.
- مقادیر محرمانه را فقط در `Settings → Secrets and variables → Actions` یا پنل امن میزبان قرار دهید.
- اجرای موفق GitHub Actions فقط APK را می‌سازد؛ به معنی فعال‌شدن سرویس تولید ویدیوی ابری نیست.
