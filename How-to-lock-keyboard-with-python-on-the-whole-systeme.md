## Lock keyboard with python on the whole systeme


### Linux


```
import subprocess

def block_keyboard_linux():
    # Finde die ID der Tastatur
    result = subprocess.run(["xinput", "--list"], capture_output=True, text=True)
    lines = result.stdout.split("\n")
    keyboard_id = None
    for line in lines:
        if "keyboard" in line.lower():
            parts = line.split("\t")
            for part in parts:
                if "id=" in part:
                    keyboard_id = part.split("=")[1]
                    break
            break
    if keyboard_id:
        # Blockiere die Tastatur
        subprocess.run(["xinput", "float", keyboard_id])
        print("Tastatureingaben blockiert.")
    else:
        print("Tastatur nicht gefunden.")

def unblock_keyboard_linux():
    # Entsperre die Tastatur
    subprocess.run(["xinput", "reattach", keyboard_id, "master"])
    print("Tastatureingaben aktiviert.")

# Beispiel: Tastatur für 10 Sekunden blockieren
block_keyboard_linux()
try:
    print("Tastatureingaben werden für 10 Sekunden blockiert...")
    time.sleep(10)
finally:
    unblock_keyboard_linux()
    print("Tastatureingaben sind wieder aktiviert.")

```



### Windows


```
import pyautogui

def block_keyboard_windows():
    pyautogui.FAILSAFE = False  # Deaktiviere den Failsafe-Modus
    pyautogui.blockWindowsKey(True)
    print("Tastatureingaben blockiert.")

def unblock_keyboard_windows():
    pyautogui.blockWindowsKey(False)
    print("Tastatureingaben aktiviert.")

# Beispiel: Tastatur für 10 Sekunden blockieren
block_keyboard_windows()
try:
    print("Tastatureingaben werden für 10 Sekunden blockiert...")
    time.sleep(10)
finally:
    unblock_keyboard_windows()
    print("Tastatureingaben sind wieder aktiviert.")

```