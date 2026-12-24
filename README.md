from pathlib import Path

PROJECT_ROOT = Path("SOIL ")

MOISTURE_MODULE = '''import random import time from pathlib import Path

LOW_LIMIT = 30 HIGH_LIMIT = 70

def check_moisture(moisture): if moisture < LOW_LIMIT: return "LOW - soil is dry, turn ON the pump" elif moisture > HIGH_LIMIT: return "HIGH - soil is too wet, turn OFF the pump" else: return "NORMAL - no action needed"

def save_reading(moisture, result, log_path): log_path.parent.mkdir(parents=True, exist_ok=True) file = open(log_path, "a", encoding="utf-8") current_time = time.strftime("%d-%m-%Y %H:%M:%S") file.write(current_time + " , " + str(moisture) + " % , " + result + "\n") file.close()

def show_result(moisture, log_path): result = check_moisture(moisture) print("Moisture:", moisture, "%") print("Status:", result) save_reading(moisture, result, log_path)

def manual_input(log_path): try: moisture = float(input("Enter soil moisture (0 to 100): ")) except ValueError: print("Please enter a number only") return

if 0 <= moisture <= 100:
    show_result(moisture, log_path)
else:
    print("Value should be between 0 and 100")
def sensor_simulation(log_path): for i in range(5): print("\nReading", i + 1) show_result(random.randint(0, 100), log_path) time.sleep(1) '''

MAIN_MODULE = '''from pathlib import Path import sys

PROJECT_ROOT = Path(file).resolve().parent.parent if str(PROJECT_ROOT) not in sys.path: sys.path.insert(0, str(PROJECT_ROOT))

from src.modules.moisture import manual_input, sensor_simulation # noqa: E402

def main(): log_path = PROJECT_ROOT / "logs" / "execution.log" while True: print("\n--- Soil Moisture Detection ---") print("1. Enter value manually") print("2. Simulate sensor readings") print("3. Exit") choice = input("Enter your choice: ").strip()

    if choice == "1":
        manual_input(log_path)
    elif choice == "2":
        sensor_simulation(log_path)
    elif choice == "3":
        print("Program closed")
        break
    else:
        print("Invalid choice, try again")
if name == "main": try: main() except (KeyboardInterrupt, EOFError): print("\nProgram stopped") '''

FILES = { "README.md": "# Soil Moisture Detection\nRun: ./scripts/run.sh\n", "config/settings.conf": "LOW_LIMIT=30\nHIGH_LIMIT=70\nLOG_FILE=logs/execution.log\n", "src/modules/init.py": "", "src/modules/moisture.py": MOISTURE_MODULE, "src/main.py": MAIN_MODULE, "scripts/install.sh": "#!/usr/bin/env bash\nmkdir -p data/input data/processed logs results/output results/reports\n", "scripts/run.sh": "#!/usr/bin/env bash\npython3 "$(dirname "$0")/../src/main.py"\n", "tests/test_main.py": "import sys, unittest\nfrom pathlib import Path\nROOT = Path(file).resolve().parent.parent\nsys.path.insert(0, str(ROOT))\nfrom src.modules.moisture import check_moisture\n\nclass TestMoisture(unittest.TestCase):\n def test_check(self):\n self.assertEqual(check_moisture(20), "LOW - soil is dry, turn ON the pump")\n self.assertEqual(check_moisture(50), "NORMAL - no action needed")\n self.assertEqual(check_moisture(80), "HIGH - soil is too wet, turn OFF the pump")\n\nif name == "main":\n unittest.main()\n", }

DIRS = [ "docs", "data/input", "data/processed", "logs", "results/output", "results/reports", ]

def main(): for d in DIRS: (PROJECT_ROOT / d).mkdir(parents=True, exist_ok=True)

for rel_path, content in FILES.items():
    target = PROJECT_ROOT / rel_path
    target.parent.mkdir(parents=True, exist_ok=True)
    target.write_text(content, encoding="utf-8")

for doc in ("project_documentation.docx", "requirements.docx", "user_manual.pdf"):
    p = PROJECT_ROOT / "docs" / doc
    if not p.exists():
        p.write_bytes(b"")

print("Done:", PROJECT_ROOT.resolve())
if name == "main": main()
