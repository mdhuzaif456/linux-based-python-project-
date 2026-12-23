# linux-based-python-project-
# Detection of Low and High Soil Moisture Levels using Python

import random
import time

LOW_LIMIT = 30    # below this the soil is dry
HIGH_LIMIT = 70   # above this the soil is too wet


def check_moisture(moisture):
    if moisture < LOW_LIMIT:
        return "LOW - soil is dry, turn ON the pump"
    elif moisture > HIGH_LIMIT:
        return "HIGH - soil is too wet, turn OFF the pump"
    else:
        return "NORMAL - no action needed"


def save_reading(moisture, result):
    # add each reading to a file so we can check it later
    file = open("moisture_log.txt", "a")
    current_time = time.strftime("%d-%m-%Y %H:%M:%S")
    file.write(current_time + " , " + str(moisture) + " % , " + result + "\n")
    file.close()


def show_result(moisture):
    result = check_moisture(moisture)
    print("Moisture:", moisture, "%")
    print("Status:", result)
    save_reading(moisture, result)


def manual_input():
    try:
        moisture = float(input("Enter soil moisture (0 to 100): "))
    except ValueError:
        print("Please enter a number only")
        return

    if 0 <= moisture <= 100:
        show_result(moisture)
    else:
        print("Value should be between 0 and 100")


def sensor_simulation():
    # random values are used because no real sensor is connected
    for i in range(5):
        print("\nReading", i + 1)
        show_result(random.randint(0, 100))
        time.sleep(1)


def main():
    while True:
        print("\n--- Soil Moisture Detection ---")
        print("1. Enter value manually")
        print("2. Simulate sensor readings")
        print("3. Exit")
        choice = input("Enter your choice: ").strip()

        if choice == "1":
            manual_input()
        elif choice == "2":
            sensor_simulation()
        elif choice == "3":
            print("Program closed")
            break
        else:
            print("Invalid choice, try again")

except (KeyboardInterrupt, EOFError):
    print("\nProgram stopped")
