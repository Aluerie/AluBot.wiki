## Disclaimer

I would probably prefer if you don't run an instance of my bot. You can invite the bot to your server with link in README.md or discord native interface.

And I'm honestly not a very good programmer. Nevertheless, 

# Installation/Running Steps

0. Python `3.11` or higher is required. But the code can work with (?)a lot of minor tweaks up to Python 3.8. So be mindful. 

1. Clone the repository with 
   
   ```ps1
   git clone https://github.com/Aluerie/AluBot
   cd ./AluBot
   ```
2. Set up venv with 

    ```ps1
    py -m venv venv
    ```
3. Activate the venv with

    ```ps1
    ./venv/Scripts/Activate.ps1 # powershell windows
    source ./venv/bin/activate # ubuntu
    # etc
    ```
    Note: as noted by #comments this step depends on your terminal and system.
4. Install dependencies with
    ```ps1 
    py -m pip install -U -r requirements.txt
    ```
5. Rename-copy `config.example.py` with `cp config.example.py config.py` to make `config.py` file and fill out all the config parameters, credentials and passwords in it.
   * notable one is you will need to PostgreSQL 9.5 or higher to fill out `POSTGRES_URL`.
6. Replace discord ID variables in files under `/utils/const` folder with your own snowflake IDs.
7. Create SQL tables using definitions from `.sql`-files in `sql` folder with SQL console or run `py __main__.py db create`.
8. Run the bot with `py __main__.py` or read next section for testing.
   
## Testing 
* if you want to run test version of the bot then you need to create `_test.py` file with 
   following template below and run the bot with an extra flag `py main.py --test` (or just `-t`).
* `_test.py` file content. Put it into the root of the project directory.
```python
"""
List of extensions from `./cogs` to test. The bot will load only extensions from that list. 

-- List them without `.py`-ending as in 'confessions' and not 'confessions.py'

Actual AluBot does not use this file at all
"""
TEST_EXTENSIONS = (  # for test bot
    'jishaku',  # for well known jishaku cog
    # 'management', # bot owner tools
    # 'management.sync', # if you just want ~sync command to sync slash commands 
    'error',  # global error handlers from there are handy
    'meta',  # it has /$help, /$setup, so you can look how your new commands looks here
    #######################################
    'embedmaker',  # just some cogs to test 
    'fun', 
    'fpc.dota'  # only for dota part in fpc module
)

# Change this to `True` if you want to run
# all extensions on test bot anyway
IGNORE_TEST = False
```

## Systemd

Myself, I use `systemd` for process managing. So I will leave the note for it. You can use anything you like though, dockers, whatever... But still, here is how to use `systemd` to run the bot. Or just use `python __main__.py` to run the bot locally. 

1. Use `sudo nano /etc/systemd/system/alubot.service` and paste the following text into it

```ini
[Unit]
Description=alubot
After=network-online.target

[Service]
Type=simple
WorkingDirectory=/home/ubuntu/AluBot/
ExecStart=/home/ubuntu/AluBot/venv/bin/python __main__.py
User=ubuntu
Restart=always

[Install]
WantedBy=multi-user.target
```
2. Daemon-reload the system 
```bash
sudo systemctl daemon-reload
```
3. Enable the service on the boot with 
```bash
sudo systemctl enable alubot
```
4. Now cook-book for commands which are somewhat self-explanatory
```ps1
sudo systemctl start alubot
sudo systemctl restart alubot
sudo systemctl stop alubot
sudo systemctl status alubot
sudo journalctl -u alubot -e
```