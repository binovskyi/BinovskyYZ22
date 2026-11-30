# Sila tiaže (F = m · g)

Aplikácia v Pythone (Tkinter + Matplotlib).

## Funkcie
- vygeneruje 50 náhodných hmotností (1 – 100 kg)
- minimum, maximum, priemer a zoradenie od najmenšej
- výpočet sily tiaže F = m · g (g = 9,81 m/s²)
- graf: modrá čiara = hmotnosť, červená čiara = sila
- výpočet pre vlastné číslo

## Spustenie
    pip install -r requirements.txt
    python main.py

## Vytvorenie .exe (Windows)
    python -m PyInstaller --onefile --windowed --name SilaTiaze main.py

Výsledný súbor: `dist/SilaTiaze.exe`
