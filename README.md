import subprocess
import sys
from pathlib import Path

PROJECT_ROOT = Path("SOIL")

MOISTURE_MODULE = r'''import random
import time

LOW_LIMIT = 30
HIGH_LIMIT = 70


def check_moisture(moisture):
    if moisture < LOW_LIMIT:
        return "LOW - soil is dry, turn ON the pump"
    elif moisture > HIGH_LIMIT:
        return "HIGH - soil is too wet, turn OFF the pump"
    else:
        return "NORMAL - no action needed"


def save_reading(moisture, result, log_path):
    log_path.parent.mkdir(parents=True, exist_ok=True)
    current_time = time.strftime("%d-%m-%Y %H:%M:%S")
    with open(log_path, "a", encoding="utf-8") as file:
        file.write(current_time + " , " + str(moisture) + " % , " + result + "\n")


def show_result(moisture, log_path):
    result = check_moisture(moisture)
    print("Moisture:", moisture, "%")
    print("Status:", result)
    save_reading(moisture, result, log_path)


def manual_input(value, log_path):
    try:
        moisture = float(value)
    except ValueError:
        print("Please enter a number only")
        return

    if 0 <= moisture <= 100:
        show_result(moisture, log_path)
    else:
        print("Value should be between 0 and 100")


def sensor_simulation(log_path):
    for i in range(5):
        print("\nReading", i + 1)
        show_result(random.randint(0, 100), log_path)
        time.sleep(1)
'''

MAIN_MODULE = r'''from pathlib import Path
import sys

PROJECT_ROOT = Path(__file__).resolve().parent.parent
if str(PROJECT_ROOT) not in sys.path:
    sys.path.insert(0, str(PROJECT_ROOT))

from src.modules.moisture import manual_input, sensor_simulation  # noqa: E402


def main():
    log_path = PROJECT_ROOT / "logs" / "execution.log"
    print("--- Soil Moisture Detection ---")
    while True:
        value = input("\nEnter soil moisture (0 to 100), s = simulate, q = quit: ").strip().lower()

        if value == "q":
            print("Program closed")
            break
        elif value == "s":
            sensor_simulation(log_path)
        else:
            manual_input(value, log_path)


if __name__ == "__main__":
    try:
        main()
    except (KeyboardInterrupt, EOFError):
        print("\nProgram stopped")
'''

TEST_MODULE = r'''import sys
import unittest
from pathlib import Path

ROOT = Path(__file__).resolve().parent.parent
sys.path.insert(0, str(ROOT))

from src.modules.moisture import check_moisture


class TestMoisture(unittest.TestCase):
    def test_check(self):
        self.assertEqual(check_moisture(20), "LOW - soil is dry, turn ON the pump")
        self.assertEqual(check_moisture(50), "NORMAL - no action needed")
        self.assertEqual(check_moisture(80), "HIGH - soil is too wet, turn OFF the pump")


if __name__ == "__main__":
    unittest.main()
'''

FILES = {
    "README.md": "# Soil Moisture Detection\nRun: bash scripts/run.sh\n",
    "config/settings.conf": "LOW_LIMIT=30\nHIGH_LIMIT=70\nLOG_FILE=logs/execution.log\n",
    "src/modules/__init__.py": "",
    "src/modules/moisture.py": MOISTURE_MODULE,
    "src/main.py": MAIN_MODULE,
    "scripts/install.sh": "#!/usr/bin/env bash\nmkdir -p data/input data/processed logs results/output results/reports\n",
    "scripts/run.sh": '#!/usr/bin/env bash\npython3 "$(dirname "$0")/../src/main.py"\n',
    "tests/test_main.py": TEST_MODULE,
}

DIRS = [
    "docs", "data/input", "data/processed", "logs",
    "results/output", "results/reports",
]


def main():
    for d in DIRS:
        (PROJECT_ROOT / d).mkdir(parents=True, exist_ok=True)

    for rel_path, content in FILES.items():
        target = PROJECT_ROOT / rel_path
        target.parent.mkdir(parents=True, exist_ok=True)
        target.write_text(content, encoding="utf-8", newline="\n")

    for doc in ("project_documentation.docx", "requirements.docx", "user_manual.pdf"):
        p = PROJECT_ROOT / "docs" / doc
        if not p.exists():
            p.write_bytes(b"")

    print("Done:", PROJECT_ROOT.resolve())
    subprocess.run([sys.executable, str(PROJECT_ROOT / "src" / "main.py")])


if __name__ == "__main__":
    main()
