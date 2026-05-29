# Telegram-to-Google-Drive-File-Transfer

Transfer any Telegram file directly to your Google Drive easily and quickly.

---

## 🚀 Let's Get Started!

### Step 1: Create a Telegram Bot
1. Open the Telegram app (Web, Desktop, or Mobile).
2. Search for the bot **@BotFather** and click Start.
3. Send the command `/newbot`.
4. Give a name to your bot (e.g., *My TG File Sender*).
5. Give a unique username for your bot (e.g., *MyTGFileSender_bot*).
6. BotFather will provide you with a **Bot Token API**. Save it for later.

### Step 2: Get Telegram API Credentials
1. Go to [my.telegram.org](https://my.telegram.org/).
2. Log in using your Telegram phone number.
3. Open **API development tools**.
4. Create a new app by providing an App Name and Short Name.
5. Find your **`api_id`** and **`api_hash`**. Save these details.

### Step 3: Setup Google Colab
1. Open [Google Colab](https://colab.research.google.com/) and create a new notebook.
2. Add a new code cell, paste the code below, and run it. This will install the required libraries and mount your Google Drive (you will need to allow permission to access your Drive).

```python
    from google.colab import drive
    drive.mount('/content/drive')

    !pip install pyrogram tgcrypto nest_asyncio requests
```

3. Add a second code cell and paste the main bot script below. 
4. **Important:** Replace `YOUR_APP_ID`, `"your_api_hash"`, and `"bot_token"` with the credentials you saved in Steps 1 and 2.

```python
    from google.colab import drive
    drive.mount('/content/drive')

    import requests
    import time
    from pyrogram import Client, filters, idle
    import os
    import nest_asyncio

    nest_asyncio.apply()

    # --- REPLACE THESE WITH YOUR CREDENTIALS ---
    API_ID = YOUR_APP_ID
    API_HASH = "your_api_hash"
    BOT_TOKEN = "bot_token"
    # -------------------------------------------

    print("Webhook clearing...")
    requests.get(f"[https://api.telegram.org/bot](https://api.telegram.org/bot){BOT_TOKEN}/deleteWebhook")
    print("Webhook Cleared!\n")

    session_file = "my_colab_bot.session"
    if os.path.exists(session_file):
        try:
            os.remove(session_file)
            print("Old Session Database removed!\n")
        except Exception as e:
            print(f"Failed Database Clearing: {e}")

    download_path = "/content/drive/MyDrive/Telegram_Downloads/"
    if not os.path.exists(download_path):
        os.makedirs(download_path)

    app = Client(
        "my_colab_bot",
        api_id=API_ID,
        api_hash=API_HASH,
        bot_token=BOT_TOKEN
    )

    async def progress(current, total, msg, start_time):
        now = time.time()
        diff = now - start_time

        if not hasattr(msg, "last_updated"):
            msg.last_updated = now

        if (now - msg.last_updated > 5) or (current == total):
            msg.last_updated = now

            percentage = current * 100 / total
            speed = current / diff if diff > 0 else 0

            current_mb = current / (1024 * 1024)
            total_mb = total / (1024 * 1024)
            speed_mb = speed / (1024 * 1024)

            filled = int(percentage / 10)
            bar = "█" * filled + "░" * (10 - filled)

            text = (f"⏳ **Downloading...**\n\n"
                    f"[{bar}] {percentage:.1f}%\n"
                    f"💾 **Size:** {current_mb:.1f} MB / {total_mb:.1f} MB\n"
                    f"🚀 **Speed:** {speed_mb:.1f} MB/s")

            try:
                await msg.edit_text(text)
            except Exception:
                pass

    @app.on_message(filters.text)
    async def test_bot(client, message):
        await message.reply_text("✅ Bot Working! Upload/Forward your File!.")

    @app.on_message(filters.document | filters.video | filters.audio | filters.photo)
    async def download_to_drive(client, message):
        print("Download Started...")
        msg = await message.reply_text("⏳ File is downloading to Google Drive...")

        start_time = time.time()

        try:
            file_path = await message.download(
                file_name=download_path,
                progress=progress,
                progress_args=(msg, start_time)
            )
            print(f"Done!: {file_path}")
            await msg.edit_text(f"✅ File Saved!\n\n📂 Location: `Telegram_Downloads`.")
        except Exception as e:
            print(f"Error: {e}")
            await msg.edit_text(f"❌ Error: {e}")

    try:
        await app.start()
        print("Bot is Live. Use Telegram to upload files...")
        await idle()
    except ConnectionError:
        print("Bot is Running!. Send 'Hi' to check the status...")
        await idle()
```

5. Run the code cell.

### Step 4: Transfer Files
1. Open your bot on Telegram.
2. Forward or upload your file to the bot.
3. Track the progress in the Telegram chat. The file will be saved directly to the `Telegram_Downloads` folder in your Google Drive!

---

### ⚠️ NOTE:
You **must keep the Google Colab window open and actively running** while you are using the bot. If the Colab runtime disconnects, the bot will go offline.
