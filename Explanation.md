# (Permissions & Access Control) — TechNova Solutions

## فكرة التاسك
الهدف من التاسك دي إننا نظبّط الصلاحيات على مجلدات الأقسام (`IT`، `HR`، `Finance`، `Marketing`) جوه نظام Ubuntu Linux في مشروع TechNova Solutions، بحيث كل قسم يكون ليه المالك والمجموعة الخاصة بيه، ومحدش يقدر يدخل أو يعدّل على ملفات قسم مش بتاعه.

---

## الخطوة الأولى: فحص المجلدات والصلاحيات
**الأوامر:**
```bash
ls -laR technova
```
**الشرح:**
- الأمر `ls -laR` بيعرض كل المجلدات والملفات الفرعية والمخفية جوه `technova` بكل تفاصيل الصلاحيات والمالك والمجموعة.

![الخطوة الأولى - الفحص](./Screenshots/01_Inspect_Permissions.jpg)

---

## الخطوة التانية: تحديد ملكية المجموعة (`chgrp`)
**الأوامر:**
```bash
sudo chgrp -R it technova/IT
sudo chgrp -R hr technova/HR
sudo chgrp -R finance technova/Finance
sudo chgrp -R marketing technova/Marketing
ls -l technova
```
**الشرح:**
- `chgrp -R` عشان نغيّر مجموعة كل مجلد قسم وكل اللي جواه للمجموعة الخاصة بيه (`it`، `hr`، `finance`، `marketing`).
- والأمر `ls -l technova` خلانا نتأكد بعنينا إن عمود المجموعة اتغير صح لكل قسم.

![الخطوة التانية - ملكية المجموعة](./Screenshots/02_Change_Group_Ownership.jpg)

---

## الخطوة التالتة: تحديد ملكية المستخدم (`chown`)
**الأوامر:**
```bash
cd technova
sudo chown -R ahmed IT
sudo chown -R sara HR
sudo chown -R mona Finance
sudo chown -R nada Marketing
ls -l
```
**الشرح:**
- دخلنا جوه `technova` واستخدمنا `chown -R` عشان نعيّن كل مسؤول قسم (`ahmed`، `sara`، `mona`، `nada`) كمالك أساسي لقسمه وملفاته.
- و`ls -l` أكدت إن المالك والمجموعة بقوا مضبوطين مع بعض.

![الخطوة التالتة - ملكية المستخدم](./Screenshots/03_Change_User_Ownership.jpg)

---

## الخطوة الرابعة: ضبط الصلاحيات (`chmod 770`)
**الأوامر:**
```bash
sudo chmod -R 770 HR
sudo chmod -R 770 IT
sudo chmod -R 770 Finance
sudo chmod -R 770 Marketing
ls -l
```
**الشرح:**
- الصلاحية `770` (`rwx` للمالك، `rwx` للمجموعة، و`---` لباقي المستخدمين) بتخلي الشغل متاح جوه القسم لأصحابه ومجموعته فقط، وممنوع تماماً على أي حد بره القسم.
- و`ls -l` بتوضح الصلاحيات الجديدة لكل مجلد.

![الخطوة الرابعة - ضبط الصلاحيات](./Screenshots/04_Set_Permissions_chmod.jpg)

---

## الخطوة الخامسة: الاختبار العملي
**الأوامر:**
```bash
sudo passwd sara
su - sara
cd technova/HR
ls
echo "sama saeed" > employees.txt
cat employees.txt
cd ..
cd IT
exit
```
**الشرح:**
1. **دخول مسموح (`HR`):** بعد ما عملنا باسورد لـ `sara` ودخلنا بحسابها (`su - sara`)، قدرت تدخل مجلد `HR` وتشوف الملفات (`attendance.txt` و`employees.txt`) وتكتب جوه `employees.txt` وتقرأ اللي كتبته عادي.
2. **دخول مرفوض (`IT`):** لما حاولت تدخل قسم `IT` (`cd IT`)، النظام رفض (`can't cd to IT`) لأنها مش تبع القسم ده ومش معاها صلاحية عليه.
3. **الرجوع (`exit`):** قفلنا جلسة `sara` ورجعنا للحساب الأساسي.

![الخطوة الخامسة - الاختبار العملي](./Screenshots/05_Practical_Testing.jpg)
