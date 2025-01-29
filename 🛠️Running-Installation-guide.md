
## 🎷Installation/Running Steps

> [!WARNING]  
> I would probably prefer if you don't run an instance of my bot. You can invite the bot to your server via discord native interface. And I'm honestly not a very good programmer. Nevertheless:

Installations steps are as follows:

0. Python `3.12` or higher is required. 

1. Clone the repository with 
   
   ```ps1
   git clone https://github.com/Aluerie/AluBot
   cd ./AluBot
   ```
2. Set up venv with 

    ```ps1
    python3.12 -m venv venv # if many pythons installed (i.e. my own VPS)
    py -m venv venv # i.e. windows with only one python 
    ```

3. Activate the venv with

    ```ps1
    ./venv/Scripts/Activate.ps1 # powershell windows
    source ./venv/bin/activate # ubuntu
    # etc
    ```
    Please, note, as mentioned by #comments this step depends on your terminal and system.
4. Install dependencies with
    ```ps1 
    python3.12 -m pip install -U -r requirements.txt # or
    py -m pip install -U -r requirements.txt
    ```
5. Rename-copy `config.example.py` with `cp config.example.py config.py` to make `config.py` file and fill out all the needed config parameters, api-keys, credentials and passwords in it.
   * notable one is you will need to PostgreSQL 9.5 or higher to fill out `POSTGRES_URL`.
6. Replace discord ID and some other constant variables in files under `/utils/const` folder with your own.
7. Create SQL tables using definitions from `.sql`-files in `sql` folder with SQL console or run `py __main__.py db create`.
8. Run the bot with `py __main__.py`.
   
## 🌊Process Managers

Personally, I use `systemd` for process managing so I will leave a note for it. You can use anything you like though: dockers, simple manual `python __main__.py`, whatever... 

### 💉Systemd

1. Use `sudo nano /etc/systemd/system/alubot.service` and paste the following text into it

```ini
[Unit]
Description=mybot
After=network-online.target

[Service]
Type=simple
WorkingDirectory=/home/ubuntu/AluBot/
ExecStart=/home/ubuntu/AluBot/venv/bin/python3.12 __main__.py
User=ubuntu
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```
> [!NOTE]  
> I'm testing `RestartSec=30` at the moment, because Steam CM issues are annoying...

> [!TIP]
> A good template for `.service` files can be found in [gist by mikeshardmind](https://gist.github.com/mikeshardmind/4c88f17cc607e30be57a27a840fde617). The options are explained pretty well on [freedesktop.org](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html).

2. Daemon-reload the system 
```bash
sudo systemctl daemon-reload
```
3. Enable the service on the boot with 
```bash
sudo systemctl enable alubot
```
4. Now remember the cook-book for commands which are somewhat self-explanatory:
```ps1
sudo systemctl start alubot
sudo systemctl restart alubot
sudo systemctl stop alubot
sudo systemctl status alubot
sudo journalctl -u alubot -e
```