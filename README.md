# O-zingizning-obyektlar-bazangizni-qo-lda-quring
Quyida `git add` va `git commit` buyruqlarisiz, Git obyektlar bazasini (**blob**, **tree**, **commit**) pastki darajadagi (*plumbing*) buyruqlar yordamida qo‘lda yaratish bo‘yicha to‘liq yo‘riqnoma va namuna hisobot keltirilgan.

> **Eslatma:** Git obyektlarining SHA-1 (yoki SHA-256) xeshlari fayl mazmuni, vaqt tamg‘asi (*timestamp*) va muallif ma’lumotlariga bog‘liq. Quyidagi misolda xeshlar o‘rnida `<blob1_hash>`, `<tree1_hash>`, `<commit1_hash>` kabi belgilar ishlatilgan — terminalda har bir buyruq qaytargan **haqiqiy 40 belgili xeshni** nusxalab keyingi qadamga qo‘ying.

---

### 1-qadam: Bo‘sh papka va yangi Git repozitoriy yaratish

```bash
mkdir git-manual-repo
cd git-manual-repo
git init -b main

```

---

### 2-qadam: Birinchi commit (2 ta fayl: `README.md` va `app.py`)

#### 2.1. Ikki fayl mazmunidan `blob` obyektlarini yaratish

```bash
printf "# Loyiha\nBirinchi versiya\n" | git hash-object -w --stdin
# Natija: <blob1_hash>

printf "print('salom')\n" | git hash-object -w --stdin
# Natija: <blob2_hash>

```

Har bir `blob` obyektini `git cat-file -p` orqali tekshirish:

```bash
git cat-file -p <blob1_hash>

```

```text
# Loyiha
Birinchi versiya

```

```bash
git cat-file -p <blob2_hash>

```

```text
print('salom')

```

#### 2.2. Index (`staging area`) ga `--cacheinfo` bilan yozish

Fayllar ishchi katalogda bo‘lishi shart emas; `--cacheinfo` ularni to‘g‘ridan-to‘g‘ri index'ga bog‘laydi:

```bash
git update-index --add --cacheinfo 100644,<blob1_hash>,README.md
git update-index --add --cacheinfo 100644,<blob2_hash>,app.py

```

#### 2.3. Birinchi `tree` obyektini yozish va tekshirish

```bash
git write-tree
# Natija: <tree1_hash>

git cat-file -p <tree1_hash>

```

```text
100644 blob <blob2_hash>	app.py
100644 blob <blob1_hash>	README.md

```

#### 2.4. Birinchi `commit` obyektini yaratish va tekshirish

Agar tizimda `user.name` va `user.email` sozlanmagan bo‘lsa, `GIT_AUTHOR_NAME`, `GIT_AUTHOR_EMAIL`, `GIT_COMMITTER_NAME`, `GIT_COMMITTER_EMAIL` muhit o‘zgaruvchilarini berish mumkin:

```bash
GIT_AUTHOR_NAME="Developer" \
GIT_AUTHOR_EMAIL="dev@example.com" \
GIT_COMMITTER_NAME="Developer" \
GIT_COMMITTER_EMAIL="dev@example.com" \
git commit-tree <tree1_hash> -m "Initial manual commit"
# Natija: <commit1_hash>

git cat-file -p <commit1_hash>

```

```text
tree <tree1_hash>
author Developer <dev@example.com> 1766847000 +0500
committer Developer <dev@example.com> 1766847000 +0500

Initial manual commit

```

---

### 3-qadam: Ikkinchi commit (`README.md` yangilanadi, `parent` ko‘rsatiladi)

#### 3.1. `README.md` uchun yangi `blob` yaratish va index'ni yangilash

```bash
printf "# Loyiha\nIkkinchi versiya\n" | git hash-object -w --stdin
# Natija: <blob3_hash>

git cat-file -p <blob3_hash>

```

```text
# Loyiha
Ikkinchi versiya

```

Index'dagi `README.md` yozuvini yangi `blob` bilan almashtirish (`--add` o‘rniga yoki u bilan):

```bash
git update-index --cacheinfo 100644,<blob3_hash>,README.md

```

#### 3.2. Ikkinchi `tree` obyektini yozish va tekshirish

```bash
git write-tree
# Natija: <tree2_hash>

git cat-file -p <tree2_hash>

```

```text
100644 blob <blob2_hash>	app.py
100644 blob <blob3_hash>	README.md

```

#### 3.3. `-p <commit1_hash>` bilan ikkinchi `commit` yaratish va tekshirish

```bash
GIT_AUTHOR_NAME="Developer" \
GIT_AUTHOR_EMAIL="dev@example.com" \
GIT_COMMITTER_NAME="Developer" \
GIT_COMMITTER_EMAIL="dev@example.com" \
git commit-tree <tree2_hash> -p <commit1_hash> -m "Second manual commit"
# Natija: <commit2_hash>

git cat-file -p <commit2_hash>

```

```text
tree <tree2_hash>
parent <commit1_hash>
author Developer <dev@example.com> 1766847060 +0500
committer Developer <dev@example.com> 1766847060 +0500

Second manual commit

```

*(Chiqishda `parent <commit1_hash>` qatori mavjudligi ko‘rinadi.)*

---

### 4-qadam: Talablarni tekshirish

#### 1) `.git/objects/` ichidagi obyektlar soni (kamida 2 blob, 2 tree, 2 commit)

```bash
find .git/objects -type f

```

Jami kamida **7 ta** fayl bo‘lishi kerak:

* **3 ta blob** (`<blob1_hash>`, `<blob2_hash>`, `<blob3_hash>` — talab: kamida 2 ta)
* **2 ta tree** (`<tree1_hash>`, `<tree2_hash>` — talab: kamida 2 ta)
* **2 ta commit** (`<commit1_hash>`, `<commit2_hash>` — talab: kamida 2 ta)

Har bir faylning turini `git cat-file -t <hash>` orqali ham tekshirishingiz mumkin (`blob`, `tree`, `commit`).

#### 2) Ikkinchi commit'da `parent` mavjudligi

Yuqoridagi `git cat-file -p <commit2_hash>` natijasida `parent <commit1_hash>` qatori ko‘rsatilgan.

#### 3) `.git/refs/heads/main` ni qo‘lda yozish va `git log --oneline`

`HEAD` odatda `ref: refs/heads/main` ga ishora qiladi. `.git/refs/heads/main` fayliga oxirgi commit (`<commit2_hash>`) xeshini yozing:

```bash
printf "%s\n" "<commit2_hash>" > .git/refs/heads/main
git log --oneline

```

Kutilgan natija:

```text
<qisqa_commit2> Second manual commit
<qisqa_commit1> Initial manual commit

```
