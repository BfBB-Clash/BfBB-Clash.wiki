# Instructions for setting up the client and accessing the closed beta.
***Note***: Windows will currently most likely flag the client as a threat and quarantine it automatically.

1. Download the latest client version from [releases.](https://github.com/999gary/BfBB-Clash/releases)
1. Extract the .zip to it's own folder.
1. Restore the binary from quarantine, if required
1. Place the `ipaddress` file alongside the exe. This file is available in the Clash discord server and will no longer be required after the closed beta concludes.

## Playing the game
1. Launch the client and Launch BfBB with Dolphin (in either order).
1. Host a lobby or connect to an existing one using the Lobby ID.
1. When all players are on the main menu, the host may begin the game with the "Start Game" button. (Currently this button will be available when players are in the Demo Cutscene or still in the initial splash screens. These player's games will not be started correctly in this case).

## Running the client on Linux
Due to Linux's security model, the client's executable must be given permission to access external process memory. There are (at least) two ways to go about this.
1. Simply run the client with `sudo` (not recommended)
1. Set the `ptrace` capability on the binary (recommended): `sudo setcap cap_sys_ptrace=eip clash`
  - After settings the `ptrace` capability you can run the binary normally.