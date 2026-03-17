# Telegaram-bot
import time
import json
import sqlite3
import requests
import re
from difflib import get_close_matches
from datetime import datetime, date

# ================== CONFIG ==================
BOT_TOKEN = "8578276115:AAGxOXXUGnLFQiwarjYwAtcX5eXL1LIE2wA"
API = f"https://api.telegram.org/bot{BOT_TOKEN}"

ADMINS = {8009331575}          # admin ID(lar)
ORDER_GROUP_ID = 1003753496453        # masalan: -1001234567890  (guruhga zayavka tushsin)
DB_PATH = "data.db"

# ================== DB ==================
def db():
    return sqlite3.connect(DB_PATH)

def ensure_column(table, col, col_type):
    with db() as c:
        cols = [r[1] for r in c.execute(f"PRAGMA table_info({table})").fetchall()]
        if col not in cols:
            c.execute(f"ALTER TABLE {table} ADD COLUMN {col} {col_type}")

def init_db():
    with db() as c:
        c.execute("""
        CREATE TABLE IF NOT EXISTS products(
            name TEXT PRIMARY KEY,
            price REAL NOT NULL,
            unit TEXT NOT NULL
        )
        """)
        c.execute("""
        CREATE TABLE IF NOT EXISTS orders(
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            user_id INTEGER,
            user_name TEXT,
            phone TEXT,
            raw_text TEXT,
            calc_text TEXT,
            total REAL,
            location TEXT,
            status TEXT,
            created TEXT
        )
        """)

    # migration: eski DB bo'lsa ham ustunlarni qo'shib ketadi
    ensure_column("orders", "user_id", "INTEGER")
    ensure_column("orders", "user_name", "TEXT")
    ensure_column("orders", "phone", "TEXT")
    ensure_column("orders", "raw_text", "TEXT")
    ensure_column("orders", "calc_text", "TEXT")
    ensure_column("orders", "total", "REAL")
    ensure_column("orders", "location", "TEXT")
    ensure_column("orders", "status", "TEXT")
    ensure_column("orders", "created", "TEXT")

# ================== Telegram helpers ==================
def send(chat_id, text, kb=None):
    data = {"chat_id": chat_id, "text": text}
    if kb is not None:
        data["reply_markup"] = json.dumps(kb, ensure_ascii=False)
    try:
        r = requests.post(f"{API}/sendMessage", data=data, timeout=20).json()
        if not r.get("ok"):
            print("sendMessage ERROR:", r)
        return r
    except Exception as e:
        print("sendMessage EXCEPTION:", e)
        return None

def edit_reply_markup(chat_id, message_id, kb=None):
    data = {"chat_id": chat_id, "message_id": message_id}
    data["reply_markup"] = json.dumps(kb or {"inline_keyboard": []}, ensure_ascii=False)
    try:
        requests.post(f"{API}/editMessageReplyMarkup", data=data, timeout=20)
    except Exception as e:
        print("editMessageReplyMarkup EXCEPTION:", e)

def answer_cb(cb_id, text="✅"):
    try:
        requests.post(f"{API}/answerCallbackQuery",
                      data={"callback_query_id": cb_id, "text": text},
                      timeout=10)
    except Exception as e:
        print("answerCallbackQuery EXCEPTION:", e)

def is_admin(uid: int) -> bool:
    return uid in ADMINS

def is_private(msg) -> bool:
    return msg.get("chat", {}).get("type") == "private"

# ================== Keyboards ==================
BTN_ORDER = "📝 Zayavka yuborish"

BTN_ADD = "➕ Mahsulot qo‘shish"
BTN_EDIT = "✏️ Mahsulot tahrirlash"
BTN_DEL = "❌ Mahsulot o‘chirish"
BTN_LIST = "📦 Mahsulotlar"
BTN_TODAY = "📅 Bugungi zayavkalar"
BTN_LAST = "📥 Oxirgi zayavka"
BTN_REPORT = "📊 Hisobot"

def user_kb():
    return {"keyboard": [[{"text": BTN_ORDER}]], "resize_keyboard": True}

def admin_kb():
    return {
        "keyboard": [
            [{"text": BTN_ADD}],
            [{"text": BTN_EDIT}],
            [{"text": BTN_DEL}],
            [{"text": BTN_LIST}],
            [{"text": BTN_TODAY}],
            [{"text": BTN_LAST}],
            [{"text": BTN_REPORT}],
            [{"text": BTN_ORDER}],  # admin test qilsa ham bo‘ladi
        ],
        "resize_keyboard": True
    }

def phone_kb():
    return {
        "keyboard": [[{"text": "📞 Telefon raqamni yuborish", "request_contact": True}]],
        "resize_keyboard": True,
        "one_time_keyboard": True
    }

def location_kb():
    return {
        "keyboard": [[{"text": "📍 Lokatsiya yuborish", "request_location": True}]],
        "resize_keyboard": True,
        "one_time_keyboard": True
    }

def order_actions_kb(order_id: int):
    return {
        "inline_keyboard": [[
            {"text": "✅ Chiqib ketdi", "callback_data": f"done:{order_id}"},
            {"text": "❌ Bekor qilindi", "callback_data": f"cancel:{order_id}"}
        ]]
    }

# ================== Products ops ==================
def add_or_update_product(name: str, price: float, unit: str):
    name = name.strip().lower()
    unit = unit.strip()
    with db() as c:
        c.execute("INSERT OR REPLACE INTO products(name, price, unit) VALUES(?,?,?)",
                  (name, float(price), unit))

def delete_product(name: str):
    with db() as c:
        c.execute("DELETE FROM products WHERE name=?", (name.strip().lower(),))

def product_exists(name: str) -> bool:
    with db() as c:
        return c.execute("SELECT 1 FROM products WHERE name=?", (name.strip().lower(),)).fetchone() is not None

def get_products():
    with db() as c:
        return c.execute("SELECT name, price, unit FROM products ORDER BY name").fetchall()

# ================== Orders ops ==================
def save_order(user_id, user_name, phone, raw_text, calc_text, total, location):
    with db() as c:
        c.execute("""
        INSERT INTO orders(user_id,user_name,phone,raw_text,calc_text,total,location,status,created)
        VALUES(?,?,?,?,?,?,?,?,?)
        """, (user_id, user_name, phone, raw_text, calc_text, float(total), location, "new", datetime.now().isoformat()))
        return c.execute("SELECT last_insert_rowid()").fetchone()[0]

def get_order(order_id: int):
    with db() as c:
        return c.execute("""
        SELECT id, user_id, user_name, phone, raw_text, calc_text, total, location, status, created
        FROM orders WHERE id=?
        """, (int(order_id),)).fetchone()

def set_order_status_if_new(order_id: int, new_status: str) -> bool:
    with db() as c:
        row = c.execute("SELECT status FROM orders WHERE id=?", (int(order_id),)).fetchone()
        if not row:
            return False
        status = row[0] or "new"
        if status != "new":
            return False
        c.execute("UPDATE orders SET status=? WHERE id=?", (new_status, int(order_id)))
        return True

def last_order():
    with db() as c:
        return c.execute("""
        SELECT id, user_id, user_name, phone, raw_text, calc_text, total, location, status, created
        FROM orders ORDER BY id DESC LIMIT 1
        """).fetchone()

def today_orders(limit=15):
    today = date.today().isoformat()
    with db() as c:
        return c.execute("""
        SELECT id, user_name, total, status, created
        FROM orders
        WHERE substr(created, 1, 10) = ?
        ORDER BY id DESC
        LIMIT ?
        """, (today, int(limit))).fetchall()

def report_all():
    with db() as c:
        total_cnt = c.execute("SELECT COUNT(*) FROM orders").fetchone()[0]
        done_cnt = c.execute("SELECT COUNT(*) FROM orders WHERE status='done'").fetchone()[0]
        canc_cnt = c.execute("SELECT COUNT(*) FROM orders WHERE status='cancelled'").fetchone()[0]
        sum_all = c.execute("SELECT COALESCE(SUM(total),0) FROM orders").fetchone()[0]
        sum_done = c.execute("SELECT COALESCE(SUM(total),0) FROM orders WHERE status='done'").fetchone()[0]
        return total_cnt, done_cnt, canc_cnt, sum_all, sum_done

# ================== Calc / Parsing ==================
def norm(s: str) -> str:
    s = s.lower()
    # lotin + kiril + rus + uzbek kiril harflari
    s = re.sub(r"[^0-9a-zA-Zа-яА-ЯёЁўЎқҚғҒҳҲ\s']", " ", s)
    s = re.sub(r"\s+", " ", s).strip()
    return s

def compute_calc(raw_text: str):
    rows = get_products()
    if not rows:
        return "", 0.0

    names = [r[0] for r in rows]
    price_unit = {r[0]: (float(r[1]), r[2]) for r in rows}

    details = []
    total = 0.0

    for line in raw_text.splitlines():
        line = norm(line)
        if not line:
            continue

        # miqdor: satr ichidagi birinchi son
        m = re.search(r"\b(\d+(?:\.\d+)?)\b", line)
        if not m:
            continue

        qty = float(m.group(1))
        name_part = (line[:m.start()] + " " + line[m.end():]).strip()
        name_part = re.sub(r"\b(qop|qop\.|kv|kv\.|kg|dona|ta|metr|m)\b", " ", name_part).strip()
        name_part = re.sub(r"\s+", " ", name_part)

        best = get_close_matches(name_part, names, n=1, cutoff=0.45)
        if not best:
            continue

        pname = best[0]
        price, unit = price_unit[pname]
        s = price * qty
        total += s
        details.append(f"• {pname}: {qty:g} {unit} × {int(price):,} = {int(s):,} so‘m")

    return ("\n".join(details) if details else ""), total

# ================== Session / State ==================
SESS = {}  # uid -> dict

def set_flow(uid, flow):
    SESS.setdefault(uid, {})["flow"] = flow

def get_flow(uid):
    return SESS.get(uid, {}).get("flow")

def clear_flow(uid):
    SESS.pop(uid, None)

# ================== Admin product state formats ==================
# ADD_PROD:  nom narx birlik        (nom ko'p so'z bo'lishi mumkin)
# EDIT_PROD: eski | yangi | narx | birlik
# DEL_PROD:  nom

# ================== Handlers ==================
def handle_message(msg):
    uid = msg["from"]["id"]
    chat_id = msg["chat"]["id"]
    text = msg.get("text", "")
    name = msg["from"].get("first_name", "") or ""

    # /myid - chat id ko'rsatadi (guruh id olish uchun ham)
    if text == "/myid":
        send(chat_id, f"chat_id: {chat_id}\nuser_id: {uid}")
        return

    # /start
    if text == "/start":
        clear_flow(uid)
        if is_admin(uid):
            send(chat_id, "👑 Admin panel", admin_kb())
        else:
            send(chat_id, "👋 Xush kelibsiz!", user_kb())
        return

    # ========== ADMIN PANEL ==========
    if is_admin(uid):
        flow = get_flow(uid)

        if text == BTN_ADD:
            set_flow(uid, "ADD_PROD")
            send(chat_id, "➕ Mahsulot qo‘shish:\nnom narx birlik\nMasalan:\nsement 5000 qop", admin_kb())
            return

        if text == BTN_EDIT:
            set_flow(uid, "EDIT_PROD")
            send(chat_id, "✏️ Tahrirlash:\neski | yangi | narx | birlik\nMasalan:\nkafel kley | kafel kley premium | 25000 | qop", admin_kb())
            return

        if text == BTN_DEL:
            set_flow(uid, "DEL_PROD")
            send(chat_id, "❌ O‘chirish:\nMahsulot nomini yozing.\nMasalan: sement", admin_kb())
            return

        if text == BTN_LIST:
            rows = get_products()
            if not rows:
                send(chat_id, "Mahsulotlar yo‘q.", admin_kb())
                return
            out = "📦 Mahsulotlar:\n\n"
            for n, p, u in rows:
                out += f"• {n} — {int(p):,} so‘m / {u}\n"
            send(chat_id, out, admin_kb())
            return

        if text == BTN_TODAY:
            rows = today_orders(limit=15)
            if not rows:
                send(chat_id, "Bugun zayavka yo‘q.", admin_kb())
                return
            out = "📅 Bugungi zayavkalar:\n\n"
            for oid, uname, total, status, created in rows:
                st = status or "new"
                out += f"#{oid} • {uname} • {int(total or 0):,} • {st} • {created[11:19]}\n"
            send(chat_id, out, admin_kb())
            return

        if text == BTN_LAST:
            o = last_order()
            if not o:
                send(chat_id, "Hozircha zayavka yo‘q.", admin_kb())
                return
            oid, user_id, uname, phone, raw, calc, total, loc, status, created = o
            msg_out = (
                f"📥 Oxirgi zayavka #{oid}\n\n"
                f"👤 {uname} (ID: {user_id})\n"
                f"📞 {phone}\n\n"
                f"📝 Matn:\n{raw}\n\n"
            )
            msg_out += f"🧾 Hisob-kitob:\n{calc if calc else '(mos mahsulot topilmadi)'}\n\n"
            msg_out += f"💰 JAMI: {int(total or 0):,} so‘m\n"
            msg_out += f"📍 {loc}\n"
            msg_out += f"Status: {status}\n🕒 {created[:19].replace('T',' ')}"
            send(chat_id, msg_out, admin_kb())
            return

        if text == BTN_REPORT:
            total_cnt, done_cnt, canc_cnt, sum_all, sum_done = report_all()
            out = (
                "📊 Hisobot\n\n"
                f"🧾 Jami: {total_cnt}\n"
                f"✅ Chiqib ketgan: {done_cnt}\n"
                f"❌ Bekor qilingan: {canc_cnt}\n\n"
                f"💰 Jami summa: {int(sum_all):,} so‘m\n"
                f"💰 Done summasi: {int(sum_done):,} so‘m"
            )
            send(chat_id, out, admin_kb())
            return

        # Admin product flows
        if flow == "ADD_PROD":
            parts = text.strip().split()
            if len(parts) < 3:
                send(chat_id, "Format: nom narx birlik\nMasalan: kafel kley 23000 qop", admin_kb())
                return
            unit = parts[-1]
            price_s = parts[-2].replace(",", "")
            if not price_s.isdigit():
                send(chat_id, "Narx son bo‘lsin.\nMasalan: sement 5000 qop", admin_kb())
                return
            pname = " ".join(parts[:-2]).strip().lower()
            if any(ch.isdigit() for ch in pname):
                send(chat_id, "Mahsulot nomida raqam bo‘lmasin.\nMasalan: kafel kley 23000 qop", admin_kb())
                return
            add_or_update_product(pname, float(price_s), unit)
            clear_flow(uid)
            send(chat_id, f"✅ Saqlandi: {pname} — {int(float(price_s)):,}/{unit}", admin_kb())
            return

        if flow == "EDIT_PROD":
            parts = [p.strip() for p in text.split("|")]
            if len(parts) != 4:
                send(chat_id, "Format: eski | yangi | narx | birlik", admin_kb())
                return
            oldn, newn, price_s, unit = parts
            oldn = oldn.lower()
            newn = newn.lower()
            price_s = price_s.replace(",", "")
            if not product_exists(oldn):
                send(chat_id, "Eski mahsulot topilmadi.", admin_kb())
                return
            if not price_s.isdigit():
                send(chat_id, "Narx son bo‘lsin.", admin_kb())
                return
            add_or_update_product(newn, float(price_s), unit)
            if oldn != newn:
                delete_product(oldn)
            clear_flow(uid)
            send(chat_id, f"✅ Tahrirlandi: {oldn} ➜ {newn} — {int(float(price_s)):,}/{unit}", admin_kb())
            return

        if flow == "DEL_PROD":
            n = text.strip().lower()
            if not product_exists(n):
                send(chat_id, "Mahsulot topilmadi.", admin_kb())
                return
            delete_product(n)
            clear_flow(uid)
            send(chat_id, f"✅ O‘chirildi: {n}", admin_kb())
            return

    # ========== USER FLOW (faqat private chatda) ==========
    if not is_private(msg):
        # guruhda user bilan dialog qilmaymiz
        if text == BTN_ORDER:
            send(chat_id, "Zayavka yuborish uchun botga shaxsiy (private) yozing: /start")
        return

    flow = get_flow(uid)

    if text == BTN_ORDER:
        clear_flow(uid)
        set_flow(uid, "ORDER_TEXT")
        send(chat_id,
             "✍️ Zayavkani yozing.\nMasalan:\nsement 10 qop\nkafel 120 kv\nsrochna",
             user_kb())
        return

    if flow == "ORDER_TEXT" and text:
        SESS.setdefault(uid, {})["order_text"] = text
        set_flow(uid, "ORDER_PHONE")
        send(chat_id, "📞 Telefon raqamingizni tugma orqali yuboring", phone_kb())
        return

    if flow == "ORDER_PHONE" and "contact" in msg:
        phone = msg["contact"].get("phone_number", "")
        if not phone:
            send(chat_id, "Telefon raqam kelmadi. Qayta yuboring.", phone_kb())
            return
        SESS.setdefault(uid, {})["phone"] = phone
        set_flow(uid, "ORDER_LOCATION")
        send(chat_id, "📍 Lokatsiyani tugma orqali yuboring", location_kb())
        return

    if flow == "ORDER_LOCATION" and "location" in msg:
        lat = msg["location"]["latitude"]
        lon = msg["location"]["longitude"]
        # ✅ eng ishonchli Google Maps link
        loc = f"https://www.google.com/maps/search/?api=1&query={lat},{lon}"

        raw = SESS.get(uid, {}).get("order_text", "")
        phone = SESS.get(uid, {}).get("phone", "")

        calc, total = compute_calc(raw)
        oid = save_order(uid, msg["from"].get("first_name", "") or "", phone, raw, calc, total, loc)

        admin_text = (
            f"📥 Yangi zayavka #{oid}\n\n"
            f"👤 {name} (ID: {uid})\n"
            f"📞 {phone}\n\n"
            f"📝 Matn:\n{raw}\n\n"
            f"🧾 Hisob-kitob:\n{calc if calc else '(mos mahsulot topilmadi)'}\n\n"
            f"💰 JAMI: {int(total):,} so‘m\n"
            f"📍 {loc}"
        )

        # adminlarga yuborish
        for a in ADMINS:
            send(a, admin_text, order_actions_kb(oid))

        # guruhga yuborish (ixtiyoriy)
        if ORDER_GROUP_ID is not None:
            send(ORDER_GROUP_ID, admin_text, order_actions_kb(oid))

        send(chat_id, "✅ Zayavkangiz yuborildi. Admin javobini kuting.", user_kb())
        clear_flow(uid)
        return

    # noto‘g‘ri bosqichlarda userni yo‘naltiramiz (xato deb urishmaydi)
    if flow == "ORDER_PHONE":
        send(chat_id, "📞 Telefonni tugma orqali yuboring.", phone_kb())
        return
    if flow == "ORDER_LOCATION":
        send(chat_id, "📍 Lokatsiyani tugma orqali yuboring.", location_kb())
        return

def handle_callback(cb):
    cb_id = cb["id"]
    uid = cb["from"]["id"]
    data = cb.get("data", "")

    if not is_admin(uid):
        answer_cb(cb_id, "Ruxsat yo‘q")
        return

    if ":" not in data:
        answer_cb(cb_id, "Noto‘g‘ri")
        return

    action, oid_s = data.split(":", 1)
    if not oid_s.isdigit():
        answer_cb(cb_id, "Noto‘g‘ri")
        return

    oid = int(oid_s)
    order = get_order(oid)
    if not order:
        answer_cb(cb_id, "Topilmadi")
        return

    _, user_id, user_name, phone, raw, calc, total, loc, status, created = order
    status = status or "new"

    if action == "done":
        ok = set_order_status_if_new(oid, "done")
        if not ok:
            answer_cb(cb_id, "Allaqachon ishlangan")
            return
        send(user_id, "🚚 Zayavkangiz YO‘LGA CHIQDI ✅")
        answer_cb(cb_id, "Chiqib ketdi")
    elif action == "cancel":
        ok = set_order_status_if_new(oid, "cancelled")
        if not ok:
            answer_cb(cb_id, "Allaqachon ishlangan")
            return
        send(user_id, "❌ Zayavkangiz BEKOR QILINDI")
        answer_cb(cb_id, "Bekor qilindi")
    else:
        answer_cb(cb_id, "Noma’lum")
        return

    # Tugmalarni o‘chirib qo‘yamiz (double bosilmasin)
    msg = cb.get("message", {})
    chat_id = msg.get("chat", {}).get("id")
    message_id = msg.get("message_id")
    if chat_id is not None and message_id is not None:
        edit_reply_markup(chat_id, message_id, {"inline_keyboard": []})

    # Guruhga status yozdirish (ixtiyoriy)
    if ORDER_GROUP_ID is not None:
        if action == "done":
            send(ORDER_GROUP_ID, f"✅ Zayavka #{oid} chiqib ketdi")
        else:
            send(ORDER_GROUP_ID, f"❌ Zayavka #{oid} bekor qilindi")

# ================== LOOP ==================
def main():
    init_db()
    offset = None
    print("Bot ishga tushdi...")

    while True:
        try:
            r = requests.get(f"{API}/getUpdates",
                             params={"offset": offset, "timeout": 30},
                             timeout=40).json()

            for upd in r.get("result", []):
                offset = upd["update_id"] + 1

                if "message" in upd:
                    handle_message(upd["message"])
                elif "callback_query" in upd:
                    handle_callback(upd["callback_query"])

        except Exception as e:
            print("LOOP ERROR:", e)
            time.sleep(2)

if __name__ == "__main__":
    main()
