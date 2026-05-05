import asyncio
from telegram import Update
from telegram.ext import ApplicationBuilder, MessageHandler, filters, ContextTypes

BOT_TOKEN = "8303333073:AAF3UCz7dwLWxAedmhYcs7Di-B5vytOxyVI"
OWNER_ID = 2031623792  # your Telegram ID

async def handle_post(update: Update, context: ContextTypes.DEFAULT_TYPE):
    msg = update.channel_post

    if not msg:
        return

    chat_id = msg.chat.id
    message_id = msg.message_id

    # Try to detect sender
    user = msg.from_user

    # If owner → do nothing
    if user and user.id == OWNER_ID:
        return

    # Wait 5 minutes
    await asyncio.sleep(300)

    try:
        await context.bot.delete_message(chat_id, message_id)
        print("Deleted message:", message_id)
    except Exception as e:
        print("Error:", e)

if __name__ == "__main__":
    app = ApplicationBuilder().token(BOT_TOKEN).build()

    app.add_handler(MessageHandler(filters.ALL, handle_post))

    print("Bot running...")
    app.run_polling()
