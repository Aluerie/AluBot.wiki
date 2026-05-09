<!-- markdownlint-disable MD041 -->

> [!WARNING]
> I would probably prefer if you don't run an instance of my bot. You can just invite the bot to your server. And I'm honestly not a very good programmer. Nevertheless:

Requirements:

* Python `3.12` or higher
* SQL database, preferably `PostgreSQL`

Installations steps are as follows:

1. Clone the repository with

    ```ps1
    git clone https://github.com/Aluerie/AluBot
    cd ./AluBot
    ```

2. Set up venv with your preferred Python package manager. This repository is already set up with `uv` so steps 2-4 will be automatically done by `uv` during `uv run src/main.py`, but feel free to use any other (`py`, `pdm`, ...) package/project manager.

    ```ps1
    python3.12 -m venv venv # or
    py -m venv venv # or etc
    ```

3. Activate the venv with

    ```ps1
    ./venv/Scripts/Activate.ps1 # powershell windows
    source ./venv/bin/activate # ubuntu
    # or etc
    ```

4. Install dependencies with

    ```ps1
    python3.12 -m pip install -U -r requirements.txt # or
    py -m pip install -U -r requirements.txt # or etc
    ```

5. Rename-copy `config.example.toml` to `config.toml` and fill out all the needed config parameters, api-keys, credentials and passwords in it.
6. Replace discord ID and some other constant variables in files under `/utils/const` folder with your own.
7. Create SQL tables using definitions from `.sql`-files in `sql` folder with SQL console or run `uv run src/main.py db create`.
8. Run the bot with `uv run src/main.py` (or your preferred way to launch `.py` files). Note that I chose to have working directory as project root folder and run the bot with `uv run src/main.py` over switching directory to `src` first.

## 🌊Process Managers

Personally, I use `systemd` for process managing. You can use anything you like though: dockers, simple manual `python __main__.py`, etc. An example of my `.service` file is in the repository root folder.

> [!TIP]
> A good template for `.service` files can be found in [gist by @mikeshardmind](https://gist.github.com/mikeshardmind/4c88f17cc607e30be57a27a840fde617). The options are explained pretty well at [freedesktop.org](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html).
