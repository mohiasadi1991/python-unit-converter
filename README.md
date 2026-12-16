
def convert_length(value, source, target):
    units = {
        "m": 1,
        "km": 1000,
        "cm": 0.01,
        "mm": 0.001,
        "mile": 1609.344,
        "ft": 0.3048
    }
    return value * units[source] / units[target]


def convert_weight(value, source, target):
    units = {
        "kg": 1,
        "g": 0.001,
        "mg": 0.000001,
        "lb": 0.45359237,
        "ton": 1000
    }
    return value * units[source] / units[target]


def convert_temperature(value, source, target):
    if source == target:
        return value

    if source == "C":
        celsius = value
    elif source == "F":
        celsius = (value - 32) * 5 / 9
    else:
        celsius = value - 273.15

    if target == "C":
        return celsius
    elif target == "F":
        return celsius * 9 / 5 + 32
    else:
        return celsius + 273.15


def convert_time(value, source, target):
    units = {
        "sec": 1,
        "min": 60,
        "hour": 3600,
        "day": 86400
    }
    return value * units[source] / units[target]


def main():
    print("=" * 35)
    print("       PYTHON UNIT CONVERTER")
    print("=" * 35)

    categories = {
        "1": ("Length", convert_length, ["m", "km", "cm", "mm", "mile", "ft"]),
        "2": ("Weight", convert_weight, ["kg", "g", "mg", "lb", "ton"]),
        "3": ("Temperature", convert_temperature, ["C", "F", "K"]),
        "4": ("Time", convert_time, ["sec", "min", "hour", "day"])
    }

    while True:
        print("\nChoose a category:")
        for key, (name, _, _) in categories.items():
            print(f"{key}. {name}")
        print("5. Exit")

        choice = input("\nYour choice: ").strip()

        if choice == "5":
            print("Thanks for using Unit Converter!")
            break

        if choice not in categories:
            print("Invalid choice. Try again.")
            continue

        name, converter, units = categories[choice]

        print(f"\nAvailable {name} units:")
        print(", ".join(units))

        source = input("Convert from: ").strip()
        target = input("Convert to: ").strip()

        if source not in units or target not in units:
            print("Invalid unit. Please try again.")
            continue

        try:
            value = float(input("Enter value: "))
            result = converter(value, source, target)

            print("\n" + "-" * 35)
            print(f"{value:g} {source} = {result:.6g} {target}")
            print("-" * 35)

        except ValueError:
            print("Please enter a valid number.")


if __name__ == "__main__":
    main()
