# How to Install and Run BallsDex on Windows
## No Docker or WSL!
- This will be more resource-efficient
- You won't encounter strange problems related to Docker Desktop
- Your Dex won't randomly blow up
- There are more steps but it isn't too difficult

1. Install **Python 3.13** from [https://python.org/](https://python.org/)
    - Make sure to pick the custom installation.
    - Choose **Add to PATH** and install for **all users**.
    - Install **poetry**: run `pip install poetry` in **Command Prompt** as **Administrator**.
2. Install **PostgreSQL** for Windows from [https://www.postgresql.org/download/windows/](https://www.postgresql.org/download/windows/)
    - In the installer, you only need **PostgreSQL Server** and **Command Line Tools**, other components are not necessary.
    - Set a password, extremely recommended to be alphanumeric (letters and numbers only). This doesn't have to be strong.
    - Use the default port of `5432` and the default locale.
3. Set up the PostgreSQL Database
    - Open **SQL Shell** (newly installed program), found in the start menu.
    - **Server**, **Database**, **Port**, and **Username** are all default.
    - **Password** is the one you set in the installation.
    - In the psql prompt: create database with `create database ballsdex;` (this name can be changed if you want)
    - Exit with `\q`
4. Install Git from [https://git-scm.com/downloads](https://git-scm.com/downloads)
    - Choose the option that says "Git from the command line and also for 3rd-party software".
5. Clone Repository
    - Open Command Prompt
    - `cd` into where you want to place your bot folder.
        - This is the path of your folder. For example, if you want to place on the Desktop, it is `cd Desktop`
    - Clone the repository with git: `git clone https://github.com/laggron42/BallsDex-DiscordBot.git` (or your fork if you have one)
6. Install Dependencies
    - Open Command Prompt as Administrator and `cd` into your bot folder.
        - Note that you must include the bot folder too.
        - However, this time the current directory is `system32` and not your user profile.
        - You will need the **full path**, for example `C:\users\yourname\Desktop\BallsDex-DiscordBot`
    - If the path in the prompt is correct, install dependencies: `poetry install`
7. Set PostgreSQL URL
    - In normal Command Prompt (not as administrator), `cd` into your bot folder.
    - Your PostgreSQL DB URL is `postgres://postgres:<password>@localhost:5432/ballsdex`
        - If you have a different database name (not `ballsdex`), change it accordingly.
    - Set the environment variable: `set "BALLSDEXBOT_DB_URL=<your db url>"`
        - Note: You will have to do this every time for each Command Prompt window.
        - If your password is not alphanumeric, you will need to escape it.      

### To run the bot:
`poetry run python -m ballsdex`

Now your Dex is installed, and you will need to configure it. (read official instructions for Linux Dockerless)