[cashzone_bot.py](https://github.com/user-attachments/files/23522020/cashzone_bot.py)
import telebot
from telebot import types
import sqlite3
import random

# === Bot Token ===
TOKEN = "8552331364:AAE0O71bU8pE__NEEBndvGSCoFEuv7kqbPY"
bot = telebot.TeleBot(TOKEN)

# === Database setup ===
conn = sqlite3.connect("cashzone.db", check_same_thread=False)
cursor = conn.cursor()
cursor.execute("""
CREATE TABLE IF NOT EXISTS users (
    chat_id INTEGER PRIMARY KEY,
    balance REAL DEFAULT 25,
    ads_watched INTEGER DEFAULT 0
)
""")
cursor.execute("""
CREATE TABLE IF NOT EXISTS referrals (
    referrer_id INTEGER,
    referee_id INTEGER,
    PRIMARY KEY(referrer_id, referee_id)
)
""")
conn.commit()

# === Helper functions ===
def add_user(chat_id):
    cursor.execute("INSERT OR IGNORE INTO users (chat_id, balance, ads_watched) VALUES (?, ?, ?)", (chat_id, 25.0, 0))
    conn.commit()

def update_balance(chat_id, amount):
    cursor.execute("UPDATE users SET balance = balance + ? WHERE chat_id = ?", (amount, chat_id))
    conn.commit()

def increment_ads(chat_id):
    cursor.execute("UPDATE users SET ads_watched = ads_watched + 1 WHERE chat_id = ?", (chat_id,))
    conn.commit()

def get_user(chat_id):
    cursor.execute("SELECT balance, ads_watched FROM users WHERE chat_id = ?", (chat_id,))
    return cursor.fetchone()

def add_referral(referrer_id, referee_id):
    cursor.execute("INSERT OR IGNORE INTO referrals (referrer_id, referee_id) VALUES (?, ?)", (referrer_id, referee_id))
    conn.commit()

def is_referred(referrer_id, referee_id):
    cursor.execute("SELECT * FROM referrals WHERE referrer_id=? AND referee_id=?", (referrer_id, referee_id))
    return cursor.fetchone() is not None

# === Adsterra Smartlinks list (20 links) ===
ad_links = [
    "https://www.effectivegatecpm.com/xbm3jcwm?key=fff67959c5ad411fcf907610ed87461e",
    "https://www.effectivegatecpm.com/ui8rg7mc?key=a3e318aee10dd8021ef2641d5c5dace2",
    "https://www.effectivegatecpm.com/cnzatudeb?key=a0e5b2c52e35ef66036ef7c3628313af",
    "https://www.effectivegatecpm.com/n8121k3bdt?key=315f53788b23b05a89c9414dd67b250f",
    "https://www.effectivegatecpm.com/ez2ktu7ss8?key=229e0a69a44421e4ce46d6e8887520fe",
    "https://www.effectivegatecpm.com/q6g5mwg0?key=2dac7cb77610cc11917a8f192147c851",
    "https://www.effectivegatecpm.com/zvyb9n33m8?key=61daeea52b65d9a2c69ed3edcf1d674a",
    "https://www.effectivegatecpm.com/wrc8uttp1j?key=1a7dccf55cd9c3f2769e0a98420331ec",
    "https://www.effectivegatecpm.com/gpk9y87msw?key=98e781a8872debf5225b5ce712a7f1b0",
    "https://www.effectivegatecpm.com/k7jm5bn12?key=f1868f646d51cbf4b62b296f574266c3",
    "https://www.effectivegatecpm.com/ip94xe5kh?key=5ad8bbd95d1d968bfe9802c02cebf46b",
    "https://www.effectivegatecpm.com/daqayremmm?key=9daeb01acc04544a36e7c37685a5e53f",
    "https://www.effectivegatecpm.com/f3t63r836?key=aefc9f2de6682680a776aa1988c179c1",
    "https://www.effectivegatecpm.com/c38g63pjkb?key=9163330374550e803a6f709facfe1040",
    "https://www.effectivegatecpm.com/ueefzdrt?key=de28e35dcfed2dc86724ee78006ef528",
    "https://www.effectivegatecpm.com/zvyb9n33m8?key=61daeea52b65d9a2c69ed3edcf1d674a",
    "https://www.effectivegatecpm.com/zvyb9n33m8?key=61daeea52b65d9a2c69ed3edcf1d674a",
    "https://www.effectivegatecpm.com/q6g5mwg0?key=2dac7cb77610cc11917a8f192147c851",
    "https://www.effectivegatecpm.com/ui8rg7mc?key=a3e318aee10dd8021ef2641d5c5dace2",
    "https://www.effectivegatecpm.com/xbm3jcwm?key=fff67959c5ad411fcf907610ed87461e",
]


# === /start command with optional referral ===
@bot.message_handler(commands=['start'])
def send_welcome(message):
    chat_id = message.chat.id
    ref_code = None
    try:
        ref_code = message.text.split()[1]
    except IndexError:
        ref_code = None

    add_user(chat_id)

    # Referral bonus
    if ref_code:
        try:
            referrer_id = int(ref_code)
            if referrer_id != chat_id and not is_referred(referrer_id, chat_id):
                add_referral(referrer_id, chat_id)
                update_balance(referrer_id, 50)
                update_balance(chat_id, 50)
                bot.send_message(chat_id, f"🎉 আপনি রেফারেল বোনাস পেয়েছেন ৫০ টাকা!")
                bot.send_message(referrer_id, f"🎉 আপনার রেফারেল {chat_id} যোগ হয়েছে, ৫০ টাকা বোনাস হয়েছে!")
        except ValueError:
            pass

    markup = types.ReplyKeyboardMarkup(resize_keyboard=True)
    markup.row("🎥 Watch Ads", "💰 Check Balance")
    markup.row("🏧 Withdraw", "ℹ️ Help")
    markup.row("🔗 Invite Friend")  # Referral Button

    text = (
        "👋 স্বাগতম *CashZone Bot*-এ!\n\n"
        "💎 প্রতিদিন বিজ্ঞাপন দেখে আয় করুন!\n"
        "🔹 প্রতি বিজ্ঞাপন: ২০ টাকা\n"
        "🔹 রেফারেল বোনাস: ৫০ টাকা\n"
        "🔹 ন্যূনতম উত্তোলন: 1000 টাকা\n\n"
        "👇 নিচের মেনু থেকে বেছে নিন"
    )
    bot.send_message(chat_id, text, parse_mode="Markdown", reply_markup=markup)

# === Button handler ===
@bot.message_handler(func=lambda message: True)
def handle_message(message):
    chat_id = message.chat.id
    text = message.text
    add_user(chat_id)

    # 🎥 Watch Ads
    if text == "🎥 Watch Ads":
        ad_link = random.choice(ad_links)
        markup = types.InlineKeyboardMarkup()
        button = types.InlineKeyboardButton(text="Watch Ad", url=ad_link)
        markup.add(button)
        bot.send_message(chat_id, "🎯 নিচের বাটন চাপুন বিজ্ঞাপন দেখার জন্য:", reply_markup=markup)

        increment_ads(chat_id)
        update_balance(chat_id, 20)
        bal, ads = get_user(chat_id)
        bot.send_message(chat_id, f"✅ বিজ্ঞাপন দেখা সম্পন্ন!\nআপনার বর্তমান ব্যালেন্স: {bal} টাকা")

    # 💰 Check Balance
    elif text == "💰 Check Balance":
        bal, ads = get_user(chat_id)
        bot.send_message(chat_id, f"💼 মোট আয়: {bal} টাকা\n📺 বিজ্ঞাপন দেখা হয়েছে: {ads} বার")

    # 🏧 Withdraw
    elif text == "🏧 Withdraw":
        bal, ads = get_user(chat_id)
        if bal < 1000:
            bot.send_message(chat_id, f"⚠️ আপনার ব্যালেন্স {bal} টাকা। ন্যূনতম উত্তোলন: 1000 টাকা।")
        else:
            msg = bot.send_message(chat_id, "🔸 বিকাশ বা নগদ নাম্বার দিন:")
            bot.register_next_step_handler(msg, process_withdraw)

    # ℹ️ Help
    elif text == "ℹ️ Help":
        help_text = (
            "💰 *CashZone Help*\n\n"
            "1️⃣ প্রতিদিন বিজ্ঞাপন দেখে ইনকাম করুন\n"
            "2️⃣ বন্ধুকে রেফার করলে বোনাস ৫০ টাকা\n"
            "3️⃣ 1000 টাকা হলে Withdraw করতে পারবেন\n\n"
            "🔹 গ্রুপে যোগ দিতে এখানে ক্লিক করুন: [আমার গ্রুপ](https://t.me/+8l1wg1GvjWpmZmM1)\n"
            "🔸 /start দিয়ে যেকোনো সময় আবার শুরু করুন"
        )
        bot.send_message(chat_id, help_text, parse_mode="Markdown")

    # 🔗 Invite Friend (Referral Button)
    elif text == "🔗 Invite Friend":
        bot.send_message(chat_id, f"🔗 আপনার রেফারেল লিঙ্ক: `/start {chat_id}`", parse_mode="Markdown")

    else:
        bot.send_message(chat_id, "😅 আমি বুঝতে পারিনি, নিচের বাটন থেকে বেছে নিন।")

# === Withdraw Step ===
def process_withdraw(message):
    chat_id = message.chat.id
    number = message.text
    bal, ads = get_user(chat_id)
    if bal >= 1000:
        update_balance(chat_id, -1000)
        bot.send_message(chat_id, f"✅ উত্তোলন সম্পন্ন!\nআপনার ব্যালেন্স: {bal - 1000} টাকা\n\n📌 নাম্বার: {number}")
    else:
        bot.send_message(chat_id, f"⚠️ ব্যালেন্স {bal} টাকা। উত্তোলন সম্ভব নয়।")

# === Run Bot ===
print("🚀 CashZone Bot চলছে...")
bot.infinity_polling()

