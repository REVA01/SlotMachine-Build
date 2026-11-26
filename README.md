# 3-Reel Slot Machine (Windows Build)

A standalone Windows build of the **3-Reel Slot Machine** game built with Unity.

---

## How to Run

1. Launch **`UnitySlotMachine.exe`**.
2. Keep all required runtime files and folders in the same directory as the `.exe`:
   - `UnitySlotMachine_Data/`
   - `MonoBleedingEdge/`
   - `D3D12/`
   - `UnityPlayer.dll`
   - `dstorage.dll`
   - `dstoragecore.dll`

> **Distribution Note:** Exclude `UnitySlotMachine_BackUpThisFolder_ButDontShipItWithYourGame/` if packaging or sharing this folder.

---

## How to Play

- You start with **200 Coins** (your coin balance and audio mute preference are saved automatically between runs).
- Select a wager (**10**, **50**, or **100** coins) and pull the lever or press **SPIN** to spin the 3 reels.
- Match symbols on the center payline to win multipliers of your active bet:

| Match | Outcome | Payout |
|---|---|---|
| `7` · `7` · `7` | **Jackpot** | **10x** bet |
| `BAR` · `BAR` · `BAR` | **Win** | **5x** bet |
| `Bell` · `Bell` · `Bell` | **Win** | **4x** bet |
| `Cherry` · `Cherry` · `Cherry` | **Win** | **3x** bet |
| Any 2 `Cherry` symbols | **Win** | **2x** bet |

- If your coin balance drops below the minimum bet (`10`), use **REFILL +200** (or press **`R`**) to reset your coins and keep playing.

---

## Controls

| Action | Input |
|---|---|
| Spin Reels | Click **SPIN**, click the **Lever**, or press **`Space`** |
| Dismiss Result Banner Early | Click or press **`Space`** |
| Change Bet | Click **Bet 10G** / **Bet 50G** / **Bet 100G** |
| Confirm / Cancel Bet Dialog | Click **YES** / **NO** or press **`Enter`** / **`Escape`** |
| Toggle Auto-Spin | Click **AUTO: ON/OFF** |
| Refill Coins (when < 10 coins) | Click **REFILL +200** or press **`R`** |
| Mute / Unmute Audio | Click **SOUND: ON/OFF** or press **`M`** |
| Exit Game | Click **EXIT** |
