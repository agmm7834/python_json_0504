# Pythonda JSON bilan ishlash — DRF o'rganishdan oldin bilishingiz kerak bo'lgan hamma narsa

> **Maqsad:** Django REST Framework (DRF) o'rganishdan oldin JSON formatini va Python'dagi `json` moduli bilan ishlashni mustahkam o'zlashtirish.

---

## 1. JSON nima?

**JSON** (JavaScript Object Notation) — bu ma'lumotlarni saqlash va uzatish uchun ishlatiladigan yengil, odam o'qiy oladigan format. Hozirgi kunda barcha web API'lar ma'lumotlarni JSON formatida jo'natadi va qabul qiladi.

JSON quyidagi ma'lumot turlarini qo'llab-quvvatlaydi:

| JSON turi     | Python turi   | Misol                        |
|---------------|---------------|------------------------------|
| `string`      | `str`         | `"Salim"`                    |
| `number`      | `int / float` | `25`, `3.14`                 |
| `boolean`     | `bool`        | `true` → `True`              |
| `null`        | `NoneType`    | `null` → `None`              |
| `array`       | `list`        | `[1, 2, 3]`                  |
| `object`      | `dict`        | `{"ism": "Ali"}`             |

---

## 2. Python'da `json` moduli

Python'da JSON bilan ishlash uchun standart kutubxona — `json` moduli. Uni import qilish kifoya:

```python
import json
```

Bu modul to'rtta asosiy funksiyani taqdim etadi:

| Funksiya       | Vazifasi                                  |
|----------------|-------------------------------------------|
| `json.dumps()` | Python ob'ektini JSON **string**ga aylantiradi |
| `json.loads()` | JSON **string**ni Python ob'ektiga aylantiradi |
| `json.dump()`  | Python ob'ektini JSON ko'rinishda **faylga** yozadi |
| `json.load()`  | **Fayldan** JSON o'qib Python ob'ektiga aylantiradi |

---

## 3. `json.dumps()` — Python → JSON string

```python
import json

foydalanuvchi = {
    "ism": "Jasur",
    "yosh": 22,
    "faol": True,
    "manzil": None,
    "hobbilar": ["kitob", "dasturlash"]
}

json_matn = json.dumps(foydalanuvchi)
print(json_matn)
# {"ism": "Jasur", "yosh": 22, "faol": true, "manzil": null, "hobbilar": ["kitob", "dasturlash"]}

print(type(json_matn))  # <class 'str'>
```

### Chiroyli formatlash uchun `indent` parametri:

```python
json_matn = json.dumps(foydalanuvchi, indent=4, ensure_ascii=False)
print(json_matn)
```

```json
{
    "ism": "Jasur",
    "yosh": 22,
    "faol": true,
    "manzil": null,
    "hobbilar": [
        "kitob",
        "dasturlash"
    ]
}
```

> **`ensure_ascii=False`** — o'zbek harflari (ё, ш, ч va boshqalar) to'g'ri chiqishi uchun kerak.

### Kalitlarni saralash uchun `sort_keys`:

```python
json_matn = json.dumps(foydalanuvchi, indent=2, sort_keys=True, ensure_ascii=False)
```

---

## 4. `json.loads()` — JSON string → Python

```python
import json

json_matn = '{"ism": "Malika", "yosh": 19, "faol": true}'

python_obyekt = json.loads(json_matn)
print(python_obyekt)         # {'ism': 'Malika', 'yosh': 19, 'faol': True}
print(type(python_obyekt))   # <class 'dict'>

print(python_obyekt["ism"])  # Malika
print(python_obyekt["yosh"]) # 19
```

### Noto'g'ri JSON → xato:

```python
noto_gri = "{'ism': 'Ali'}"  # Bu JSON emas, Python dict ko'rinishidagi string
try:
    json.loads(noto_gri)
except json.JSONDecodeError as e:
    print(f"Xato: {e}")
# Xato: Expecting property name enclosed in double quotes...
```

> **Eslatma:** JSON'da kalitlar har doim **qo'sh tirnoq** (`"`) bilan yoziladi. Yagona tirnoq (`'`) ishlamaydi.

---

## 5. `json.dump()` — Faylga yozish

```python
import json

mahsulotlar = [
    {"id": 1, "nomi": "Noutbuk", "narx": 5500000},
    {"id": 2, "nomi": "Telefon", "narx": 2800000},
    {"id": 3, "nomi": "Planshet", "narx": 3200000},
]

with open("mahsulotlar.json", "w", encoding="utf-8") as fayl:
    json.dump(mahsulotlar, fayl, indent=4, ensure_ascii=False)

print("Fayl muvaffaqiyatli saqlandi!")
```

---

## 6. `json.load()` — Fayldan o'qish

```python
import json

with open("mahsulotlar.json", "r", encoding="utf-8") as fayl:
    mahsulotlar = json.load(fayl)

print(type(mahsulotlar))     # <class 'list'>
print(mahsulotlar[0])        # {'id': 1, 'nomi': 'Noutbuk', 'narx': 5500000}

for mahsulot in mahsulotlar:
    print(f"{mahsulot['nomi']}: {mahsulot['narx']:,} so'm")
```

---

## 7. Ichki o'rnatilgan (nested) JSON bilan ishlash

Haqiqiy API'lardan keladigan ma'lumotlar ko'pincha ko'p qavatli bo'ladi:

```python
import json

api_javob = '''
{
    "status": "ok",
    "foydalanuvchi": {
        "id": 101,
        "ism": "Zafar",
        "manzil": {
            "shahar": "Toshkent",
            "tuman": "Yunusobod"
        },
        "buyurtmalar": [
            {"id": 1, "mahsulot": "Kitob", "miqdor": 2},
            {"id": 2, "mahsulot": "Ruchka", "miqdor": 5}
        ]
    }
}
'''

ma = json.loads(api_javob)

# Ichki qiymatlarga kirish
print(ma["foydalanuvchi"]["ism"])                        # Zafar
print(ma["foydalanuvchi"]["manzil"]["shahar"])           # Toshkent
print(ma["foydalanuvchi"]["buyurtmalar"][0]["mahsulot"]) # Kitob
```

---

## 8. Maxsus Python ob'ektlarini JSON'ga aylantirish

Standart holatda `json.dumps()` faqat `dict`, `list`, `str`, `int`, `float`, `bool`, `None` turlarini qabul qiladi. Boshqa turlar uchun **maxsus encoder** yozish kerak:

### Sana (datetime) bilan misol:

```python
import json
from datetime import datetime, date

class DateTimeEncoder(json.JSONEncoder):
    def default(self, obj):
        if isinstance(obj, (datetime, date)):
            return obj.isoformat()
        return super().default(obj)

ma = {
    "buyurtma": "Noutbuk",
    "sana": datetime(2024, 6, 15, 10, 30),
}

print(json.dumps(ma, cls=DateTimeEncoder, indent=2, ensure_ascii=False))
```

```json
{
  "buyurtma": "Noutbuk",
  "sana": "2024-06-15T10:30:00"
}
```

### Class ob'ektlarini JSON'ga aylantirish:

```python
import json

class Talaba:
    def __init__(self, ism, yosh, baho):
        self.ism = ism
        self.yosh = yosh
        self.baho = baho

talaba = Talaba("Aziz", 20, 95)

# 1-usul: __dict__ orqali
print(json.dumps(talaba.__dict__, ensure_ascii=False))
# {"ism": "Aziz", "yosh": 20, "baho": 95}

# 2-usul: to_dict() metodi yozish
class Talaba2:
    def __init__(self, ism, yosh):
        self.ism = ism
        self.yosh = yosh

    def to_dict(self):
        return {"ism": self.ism, "yosh": self.yosh}

t = Talaba2("Barno", 21)
print(json.dumps(t.to_dict(), ensure_ascii=False))
```

---

## 9. `get()` metodi bilan xavfsiz kirish

API javoblarida ba'zi kalitlar mavjud bo'lmasligi mumkin. `get()` metodi xato chiqarmasdan ishlaydi:

```python
import json

javob = '{"ism": "Kamol", "yosh": 25}'
ma = json.loads(javob)

# Xavfli usul (KeyError xato berishi mumkin)
# print(ma["email"])  # KeyError!

# Xavfsiz usul
email = ma.get("email", "Kiritilmagan")
print(email)  # Kiritilmagan

telefon = ma.get("telefon")
print(telefon)  # None
```

---

## 10. JSON va API — Real misol

DRF'da haqiqiy API'lar bilan ishlashdan oldin, qanday ko'rinishda bo'lishini tushunish uchun:

```python
import json

# API'dan kelgan javob (string ko'rinishida)
api_string = '''
{
    "count": 3,
    "next": "https://api.misol.uz/mahsulotlar/?page=2",
    "previous": null,
    "results": [
        {"id": 1, "nomi": "Olma", "narx": 5000, "mavjud": true},
        {"id": 2, "nomi": "Banan", "narx": 8000, "mavjud": true},
        {"id": 3, "nomi": "Anor",  "narx": 15000, "mavjud": false}
    ]
}
'''

# Parse qilish
data = json.loads(api_string)

print(f"Jami mahsulotlar: {data['count']}")
print(f"Keyingi sahifa: {data['next']}")
print()

# Faqat mavjud mahsulotlarni filter qilish
mavjud = [m for m in data["results"] if m["mavjud"]]
for m in mavjud:
    print(f"✅ {m['nomi']} — {m['narx']:,} so'm")
```

---

## 11. Tez-tez uchraydigan xatolar va ularning yechimlari

| Xato | Sabab | Yechim |
|------|-------|--------|
| `JSONDecodeError` | JSON noto'g'ri formatda | JSON validatordan o'tkazing |
| `KeyError` | Kalit mavjud emas | `.get()` metodi ishlatish |
| `TypeError: Object of type X is not JSON serializable` | Maxsus ob'ekt | `__dict__` yoki encoder yozish |
| O'zbek harflari `\u0...` ko'rinishda | `ensure_ascii=True` (default) | `ensure_ascii=False` qo'shing |

---

## 12. DRF bilan bog'liqlik

DRF'da `Serializer` sinfi aynan mana shu ishni avtomatik bajaradi:

```
Python ob'ekt (model) → Serializer → JSON string → HTTP Response
HTTP Request → JSON string → Serializer → Python ob'ekt (model)
```

Ya'ni, DRF o'rganishdan oldin quyidagilarni yaxshi bilishingiz kerak:
- `json.dumps()` va `json.loads()` — **Serializer**ning asosi
- `dict` va `list` bilan ishlash — **QuerySet** ma'lumotlari
- Nested JSON — **Nested Serializer**
- Xatolarni boshqarish — **Validation**

---

---

# 📝 Amaliy Masalalar

## 🟢 Boshlang'ich daraja

**1-masala.** Quyidagi Python lug'atini JSON stringga aylantiring va ekranga chiroyli (indent=4) ko'rinishda chiqaring:
```python
kitob = {"sarlavha": "Algoritmlar", "muallif": "Knuth", "yil": 1968, "bor": True}
```

---

**2-masala.** Quyidagi JSON stringni Python ob'ektiga aylantiring va foydalanuvchining shahrini alohida chiqaring:
```json
{"ism": "Dilnoza", "yosh": 27, "manzil": {"shahar": "Samarqand", "ko'cha": "Registon"}}
```

---

**3-masala.** 5 ta talabaning ma'lumotlarini (ism, yosh, baho) o'z ichiga olgan ro'yxat yarating va uni `talabalar.json` fayliga saqlang.

---

**4-masala.** `talabalar.json` faylini o'qing va bahosi 80 dan yuqori bo'lgan talabalarni ekranga chiqaring.

---

**5-masala.** Quyidagi JSON'da qaysi kalit yo'qligini xatosiz aniqlang va yo'q kalitlar uchun `"Noma'lum"` qiymatini qaytaring:
```json
{"mahsulot": "Qalam", "narx": 2000}
```
(izoh: `"miqdor"` va `"kategoriya"` kalitlari yo'q)

---

## 🟡 O'rta daraja

**6-masala.** Quyidagi API javobidan faqat `"faol": true` bo'lgan foydalanuvchilarni ajratib oling va ularning ismlarini ro'yxat sifatida qaytaring:
```json
{
  "users": [
    {"id": 1, "ism": "Akbar", "faol": true},
    {"id": 2, "ism": "Barno", "faol": false},
    {"id": 3, "ism": "Camila", "faol": true},
    {"id": 4, "ism": "Davron", "faol": false},
    {"id": 5, "ism": "Ezgulik", "faol": true}
  ]
}
```

---

**7-masala.** Foydalanuvchidan konsoldan `ism`, `yosh`, `shahar` ma'lumotlarini kiriting, Python dict yarating, JSON'ga aylantiring va `foydalanuvchi.json` fayliga saqlang.

---

**8-masala.** `mahsulotlar.json` faylidan o'qing (o'zingiz yarating) va narxi eng yuqori 3 ta mahsulotni ekranga chiqaring. Mahsulot formatı: `{"id": N, "nomi": "...", "narx": N}`.

---

**9-masala.** Quyidagi ichma-ich JSON ma'lumotini parse qilib, har bir talabaning har bir fanidan o'rtacha bahosini hisoblang va chiqaring:
```json
{
  "talabalar": [
    {"ism": "Ali", "baholar": {"matematika": 85, "fizika": 90, "ingliz": 78}},
    {"ism": "Vali", "baholar": {"matematika": 72, "fizika": 68, "ingliz": 91}},
    {"ism": "Guli", "baholar": {"matematika": 95, "fizika": 88, "ingliz": 84}}
  ]
}
```

---

**10-masala.** `Mahsulot` nomli Python sinfi yarating (`nomi`, `narx`, `miqdor` atributlari bilan). 3 ta ob'ekt yarating, ularni lug'atlar ro'yxatiga aylantiring va JSON faylga saqlang. Keyin faylni o'qib ob'ektlarni qayta yarating.

---

## 🔴 Murakkab daraja

**11-masala.** Quyidagi vazifani bajaring:
- `buyurtmalar.json` faylini o'qing (o'zingiz yarating, kamida 5 ta buyurtma bo'lsin)
- Har bir buyurtmaning umumiy summasini hisoblang (`narx × miqdor`)
- Jami summa, eng qimmat va eng arzon buyurtmani ekranga chiqaring
- Natijalarni `hisobot.json` faylga saqlang

---

**12-masala.** Ikkita JSON faylni birlashtiring. `eski_foydalanuvchilar.json` va `yangi_foydalanuvchilar.json` fayllarini o'qing, ID bo'yicha dublikatlarni olib tashlang va `barcha_foydalanuvchilar.json` faylga saqlang.

---

**13-masala.** `datetime` ob'ektlarini JSON'ga aylantiradigan va JSON'dan `datetime` ob'ektiga qaytaradigan maxsus **encoder** va **decoder** yozing. Test qiling:
```python
ma = {"voqea": "Imtihon", "sana": datetime(2024, 9, 1, 9, 0)}
# JSON → parse → sana yana datetime bo'lishi kerak
```

---

**14-masala.** Sodda JSON-based ma'lumotlar bazasi yarating:
- `db.json` faylida foydalanuvchilar saqlanadi
- `qo'shish(foydalanuvchi)` — yangi foydalanuvchi qo'shadi
- `o'chirish(id)` — ID bo'yicha o'chiradi
- `yangilash(id, yangi_ma)` — ma'lumotlarni yangilaydi
- `qidirish(ism)` — ism bo'yicha qidiradi
- Har bir operatsiyadan keyin fayl yangilanadi

---

**15-masala.** (DRF tayyorgarlik) Quyidagi vazifani bajaring — bu DRF Serializer'ning ishlash mantiqini simulyatsiya qiladi:

```python
# Modelni ifodalovchi dict:
model_data = {
    "id": 1,
    "foydalanuvchi_id": 42,
    "mahsulot_id": 7,
    "miqdor": 3,
    "yaratilgan": "2024-06-15T10:30:00",
    "ichki_kod": "X7F9",  # Bu maydon API'ga chiqmasligi kerak
}
```

Quyidagi funksiyalarni yozing:
1. `serialize(data, fields)` — faqat `fields` ro'yxatidagi maydonlarni JSON'ga aylantiradi
2. `deserialize(json_str, required_fields)` — JSON'ni parse qilib, barcha `required_fields` mavjudligini tekshiradi, aks holda xato qaytaradi
3. Natijani tekshiring: `serialize(model_data, ["id", "miqdor", "yaratilgan"])` — faqat 3 ta maydon bo'lishi kerak

---

## 💡 Qo'shimcha maslahatlar

- Har bir masalani yechishdan oldin **qo'lda** (qog'ozda) mantiqini tuzib oling
- `print(type(...))` va `print(...)` bilan ma'lumot turini doim tekshiring
- Xatolarni `try / except json.JSONDecodeError` bilan ushlang
- O'zbek matnlari bilan ishlaganda `ensure_ascii=False` va `encoding="utf-8"` ni unutmang
- DRF o'rganishga o'tishdan oldin kamida **1–10** masalalarni mustaqil yeching

---

*Muvaffaqiyatlar! JSON'ni yaxshi tushungan dasturchi DRF'ni ancha osonroq o'zlashtiradi.* 🚀
