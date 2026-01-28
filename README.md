# APARICHIT
import time
import sys

def slow_print(text, delay=0.05):
    for char in text:
        sys.stdout.write(char)
        sys.stdout.flush()
        time.sleep(delay)
    print()

def header():
    print("\n" + "=" * 50)
    slow_print("⚖️  APARICHIT JUSTICE SYSTEM ⚖️", 0.03)
    slow_print("📜 Garuda Purana Based Judgement", 0.03)
    print("=" * 50)

def judgement(crime):
    crime = crime.lower()

    if crime in ["corruption", "bribe", "scam"]:
        return "⛓️ PUNISHMENT: LIFE IMPRISONMENT"
    elif crime in ["rape", "murder", "terrorism"]:
        return "☠️ PUNISHMENT: MAUT"
    elif crime in ["cheating", "fraud", "lie"]:
        return "⚒️ PUNISHMENT: SEVERE TORTURE"
    else:
        return "⚠️ PUNISHMENT: UNDER GARUDA INVESTIGATION"

def main():
    header()

    name = input("Enter criminal name: ")
    crime = input("Enter crime committed: ")

    slow_print("\n📖 Analyzing crime according to Garuda Purana...")
    time.sleep(1)

    slow_print("⚙️ Justice engine activated...")
    time.sleep(1)

    verdict = judgement(crime)

    print("\n" + "-" * 50)
    slow_print(f"CRIMINAL : {name}", 0.03)
    slow_print(f"CRIME    : {crime.upper()}", 0.03)
    slow_print(f"VERDICT  : {verdict}", 0.03)
    print("-" * 50)

    slow_print("\n❗ GALTI KI SAJA MAUT ❗", 0.07)
    slow_print("⚖️ Justice Delivered by APARICHIT ⚖️", 0.05)

if __name__ == "__main__":
    main()
#OUTPUTS
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/d486ba39-08e6-44de-bf9d-9a3f0d5bd354" />😱
