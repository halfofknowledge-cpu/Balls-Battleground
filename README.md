# Balls Battleground
A game about balls battling to death. 50+ Balls in total, online ranked multiplayer, and a custom ball editor.

<img width="980" height="533" alt="Team selection screen" src="https://github.com/user-attachments/assets/b2fbd779-bb22-4963-9f80-91f11dc5253d" />

*Picking balls for each side on the team-selection screen.*

## Requirements

- A Windows, Mac, or Linux PC (not mobile)
- [Python 3](https://www.python.org/downloads/) installed (3.11–3.13 recommended — be sure to check **"Add python.exe to PATH"** during setup)
- Ability to run `pip` commands in a terminal (comes with Python by default)
- [WinRAR](https://www.win-rar.com/) (or 7-Zip) to extract the `.rar` download

<img width="932" height="933" alt="Python download page" src="https://github.com/user-attachments/assets/9c6cf73a-ce7a-483e-9a95-d9bb3e401508" />

<img width="1044" height="690" alt="WinRAR download page" src="https://github.com/user-attachments/assets/5d89d6c1-47bb-434c-853d-f52401e0495e" />

## How to download and play

1. Download the latest version of **balls.battleground.rar** from the repo.
2. Extract it with WinRAR to your desired path. This will give you a folder called **Balls Battleground**,
   with everything needed inside it.
3. Open the **Balls Battleground** folder.

### Quick Start (Windows)
4. Double-click **`INSTALL_LIBRARIES.bat`** (only needs to be done once).
5. Double-click **`START_GAME.bat`** anytime you want to play!

### Manual / Mac & Linux Start
4. Open a terminal inside the **Balls Battleground** folder:
   - **Windows:** click the address bar at the top of the folder window, type `cmd`, and press Enter.
   - **Mac/Linux:** right-click inside the folder and choose "Open in Terminal" (or `cd` into the folder manually).
5. Install the required packages (only needs to be done once):
pip install pygame numpy websockets
6. Run the game:
python game5.py
(if you have multiple Python versions installed, you can target a specific one instead, e.g. `py -3.13 game5.py`)

<img width="979" height="432" alt="Running the game from Command Prompt" src="https://github.com/user-attachments/assets/aa403623-630f-4812-aca5-6722bbd70827" />

## Online Multiplayer

- Click **MULTIPLAYER** on the main menu to log in or create an account (entering a new username and password registers you automatically).
- Win ranked 1v1 matches to climb the global Top 10 Elo leaderboard and earn **Roll Tokens** to unlock new balls.
- **Do not edit `game5.py`** — modified game files are automatically blocked from logging into multiplayer.

## Note & Terms of Use

All rights reserved. This game and its source code are shared exclusively through this official repository for personal play only.

- **No Redistribution:** Do not re-upload, mirror, or host these files on any other website, launcher, or repository.
- **No Copies, Remixes, or Forks:** Do not copy, modify, or release derivative/remixed versions of this game (whether public or private) for others to play.
- **Official Version Only:** Please share the link to this official repository rather than distributing files directly.
