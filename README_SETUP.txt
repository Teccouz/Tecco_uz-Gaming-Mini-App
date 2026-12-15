TECCO_UZ TELEGRAM MINI APP — STARTER

WHAT THIS IS
- index.html is a visual arcade with 35 game entries and a canvas play screen.
- It is a first playable prototype: each title opens a visual game mode; several modes share simple arcade mechanics and need deeper polishing to become fully distinct games.
- This is separate from the Python bot. Telegram opens this web app inside its chat.

IMPORTANT
1. You need to host index.html at a public HTTPS address. GitHub Pages or Cloudflare Pages can host the static page.
2. In @BotFather, use /setdomain and set the domain of your hosted page.
3. In the Python bot, add a Web App button that points to your exact HTTPS URL.
4. Keep your bot token private. Never send it in chat.

BOT INTEGRATION (python-telegram-bot 21.x)
Add this import:
    from telegram import WebAppInfo

Create a button (replace with your real hosted URL):
    InlineKeyboardButton(
        "🎮 OPEN VISUAL ARCADE",
        web_app=WebAppInfo(url="https://YOUR-DOMAIN/index.html")
    )

For example, you can add it as the first row of the main menu:
    return InlineKeyboardMarkup([
        [InlineKeyboardButton(
            "🎮 OPEN VISUAL ARCADE",
            web_app=WebAppInfo(url="https://YOUR-DOMAIN/index.html")
        )],
        [InlineKeyboardButton("👤 Profile", callback_data="profile"),
         InlineKeyboardButton("🏆 Leaderboard", callback_data="leaderboard")],
        [InlineKeyboardButton("🎁 Daily reward", callback_data="daily"),
         InlineKeyboardButton("❔ Help", callback_data="help")],
    ])

Do not delete your existing Python game code yet. This web app is an additional visual arcade front end.
The current prototype does not yet send verified scores back to the Python/SQLite leaderboard.
