# bot.py
import asyncio
import logging
import sqlite3
from aiogram import Bot, Dispatcher, types, F
from aiogram.filters import Command, CommandObject
from aiogram.types import InlineKeyboardMarkup, InlineKeyboardButton

# --- CONFIGURATION ---
BOT_TOKEN = "8549054157:AAH3wOV1imTgH-eLgI5AUv6JixZin13En18"
BOT_USERNAME = "Animethbot"
ADMIN_IDS = [1967066979] # Replace with your actual Telegram User ID

# --- LOGGING ---
logging.basicConfig(level=logging.INFO)

# --- DATABASE SETUP ---
def init_db():
    conn = sqlite3.connect('bot_database.db')
    cursor = conn.cursor()
    cursor.execute('''
        CREATE TABLE IF NOT EXISTS videos (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            keyword TEXT UNIQUE,
            file_ids TEXT
        )
    ''')
    conn.commit()
    conn.close()

def add_video_to_db(keyword, file_id):
    conn = sqlite3.connect('bot_database.db')
    cursor = conn.cursor()
    cursor.execute('SELECT file_ids FROM videos WHERE keyword = ?', (keyword.lower(),))
    result = cursor.fetchone()
    if result:
        existing_ids = result[0].split(',')
        if file_id not in existing_ids:
            new_ids = result[0] + ',' + file_id
            cursor.execute('UPDATE videos SET file_ids = ? WHERE keyword = ?', (new_ids, keyword.lower()))
    else:
        cursor.execute('INSERT INTO videos (keyword, file_ids) VALUES (?, ?)', (keyword.lower(), file_id))
    conn.commit()
    conn.close()

def get_videos_from_db(keyword):
    conn = sqlite3.connect('bot_database.db')
    cursor = conn.cursor()
    cursor.execute('SELECT file_ids FROM videos WHERE keyword = ?', (keyword.lower(),))
    result = cursor.fetchone()
    conn.close()
    return result[0].split(',') if result else []

# --- BOT INITIALIZATION ---
bot = Bot(token=BOT_TOKEN)
dp = Dispatcher()
init_db()

# --- HANDLERS ---

@dp.message(Command("start"))
async def cmd_start(message: types.Message, command: CommandObject):
    args = command.args
    if args:
        video_ids = get_videos_from_db(args)
        if video_ids:
            await message.answer(f"🎬 **{args}** အတွက် ဗီဒီယို {len(video_ids)} ခုကို ပို့ပေးနေပါပြီ...")
            for fid in video_ids:
                try:
                    sent = await bot.send_video(
                        chat_id=message.chat.id,
                        video=fid,
                        caption="⚠️ ဤဗီဒီယိုကို ၅ မိနစ်အကြာတွင် အလိုအလျောက် ဖျက်ပါမည်။"
                    )
                    asyncio.create_task(delete_later(message.chat.id, sent.message_id, 300))
                except Exception as e:
                    logging.error(f"Error sending video: {e}")
        else:
            await message.answer("❌ တောင်းပန်ပါသည်။ ဤဗီဒီယိုကို ရှာမတွေ့ပါ။")
    else:
        await message.answer("👋 မင်္ဂလာပါ။ ကျွန်တော်က Anime ဗီဒီယိုများ ပို့ပေးမယ့် Bot ပါ။\nChannel ထဲက 'ကြည့်မယ်' ခလုတ်ကို နှိပ်ပြီး ကြည့်ရှုနိုင်ပါတယ်။")

@dp.channel_post()
async def handle_channel_post(message: types.Message):
    text = message.text or message.caption or ""
    # Professional Auto-Button Detection
    # We look for keywords in the post to link to the database
    conn = sqlite3.connect('bot_database.db')
    cursor = conn.cursor()
    cursor.execute('SELECT keyword FROM videos')
    keywords = [row[0] for row in cursor.fetchall()]
    conn.close()

    matched = None
    for k in keywords:
        if k.lower() in text.lower():
            matched = k
            break
    
    if matched:
        keyboard = InlineKeyboardMarkup(inline_keyboard=[
            [InlineKeyboardButton(text="ကြည့်မယ် 🎬", url=f"https://t.me/{BOT_USERNAME}?start={matched}")]
        ])
        try:
            await bot.edit_message_reply_markup(
                chat_id=message.chat.id,
                message_id=message.message_id,
                reply_markup=keyboard
            )
        except Exception as e:
            logging.error(f"Edit markup error: {e}")

# --- ADMIN COMMANDS ---

@dp.message(Command("add"), F.from_user.id.in_(ADMIN_IDS))
async def admin_add_video(message: types.Message, command: CommandObject):
    args = command.args
    if not args:
        await message.answer("💡 အသုံးပြုပုံ: `/add keyword` (ပြီးရင် ဗီဒီယိုကို ပို့ပေးပါ)")
        return
    
    # We'll use a simple state-less approach for this demo
    await message.answer(f"📥 အိုကေ! အခု **{args}** အတွက် ဗီဒီယိုကို ပို့ပေးပါ။")
    # Store the keyword temporarily in a way (simplified for this script)
    # In a real bot, you'd use FSM (Finite State Machine)

@dp.message(F.video, F.from_user.id.in_(ADMIN_IDS))
async def handle_admin_video(message: types.Message):
    file_id = message.video.file_id
    await message.reply(f"✅ Video File ID ရရှိပါပြီ!\n\n`{file_id}`\n\nဒီ ID ကို သုံးပြီး Database ထဲ ထည့်နိုင်ပါတယ်။")

@dp.message(Command("save"), F.from_user.id.in_(ADMIN_IDS))
async def admin_save_to_db(message: types.Message, command: CommandObject):
    args = command.args # keyword file_id
    if not args or len(args.split()) < 2:
        await message.answer("💡 အသုံးပြုပုံ: `/save keyword file_id`")
        return
    
    keyword, file_id = args.split(maxsplit=1)
    add_video_to_db(keyword, file_id)
    await message.answer(f"✅ **{keyword}** အတွက် ဗီဒီယိုကို Database ထဲ သိမ်းဆည်းပြီးပါပြီ။")

async def delete_later(chat_id, msg_id, delay):
    await asyncio.sleep(delay)
    try:
        await bot.delete_message(chat_id, msg_id)
    except:
        pass

async def main():
    print("Professional Bot is starting...")
    await dp.start_polling(bot)

if __name__ == "__main__":
    asyncio.run(main())
