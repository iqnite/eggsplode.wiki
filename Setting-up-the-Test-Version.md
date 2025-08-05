Follow these instructions to install the development version of Eggsplode.

# 1. Bot Setup

First, we need to create a Bot on Discord's side.

1. On the [Discord Dev Portal](https://discord.com/developers/applications), click on _New Application_. Customize the title, icon, description, etc.
2. In the _Installation_ page, select `application.commands` in both _User Install_ and _Guild Install_. Also select `bot` in _Guild Install_. Under _Permissions_, select the following:
    - Send Messages
    - Send Messages in Threads
    - Attach Files
    - Embed Links
3. Under _Install Link_, make sure _Discord Provided Link_ is selected. Copy the install link and open it to install your bot. For now, you should only install it to a test server.
4. In the _Bot_ page, click on _Reset Token_. Copy the new token to a safe place (we'll need it later).
5. In Discord, enable _Developer Mode_ under _User Settings_ > _Advanced_.
6. Right-click on your test server and select _Copy Server ID_.

# 2. Project Setup

Clone the Git repo and go to the folder you cloned the repo into.

```bash
git clone https://github.com/iqnite/eggsplode
cd eggsplode
```

> [!NOTE]
> I strongly recommend to look into Git and version control before contributing to Eggsplode, as it's important knowledge. There are easy-to-understand tutorials about Git on YouTube, which is why I will not explain it here.

1. Copy the `.env.example` file and rename it to `.env`.
2. Open the new `.env` file in a text editor.
3. Replace `YOUR_BOT_TOKEN` with... your Bot Token.
4. Save the file and close the text editor.
5. In the `resources` folder, copy the `config.json.example` file and rename it to `config.json`.
6. Open the new `config.json` file in a text editor.
7. Set the `test_guild_id` to your test server ID.
8. Save the file and close the text editor.

> [!TIP]
> If you don't have your bot token or test server ID anymore, simply repeat steps 4 or 6 in the [Bot Setup](#1-bot-setup) section, respectively.

# 3. Installation

Time to install the dependencies!

> [!IMPORTANT]
> Eggsplode requires Python 3.10 or higher.

Python's package manager (pip) will automatically detect the required libraries if you run the following commands.

```bash
python3 -m pip install --upgrade pip
pip install -r requirements.txt
```

> [!TIP]
> If one of these commands fails, try replacing `python3` with just `python` or `pip` with `pip3`.
>
> Although it is best practice to create a virtual environment, it is not strictly necessary. If your operating system enforces it, please google "python virtual environment" and go by a tutorial.

# 4. Start the bot

You're all set! Now you can start the bot and it should appear online on your test server!
