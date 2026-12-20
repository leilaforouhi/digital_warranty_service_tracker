
import json
from pathlib import Path
from datetime import datetime, date, timedelta

DATA_FILE = Path("warranty_data.json")

VALID_STATUSES = [
    "submitted",
    "under_review",
    "approved",
    "in_repair",
    "completed",
    "rejected"
]


def load_data():
    if not DATA_FILE.exists():
        return {"products": [], "claims": []}

    try:
        data = json.loads(DATA_FILE.read_text(encoding="utf-8"))

        if not isinstance(data, dict):
            raise ValueError("Invalid data structure")

        products = data.get("products", [])
        claims = data.get("claims", [])

        return {
            "products": products if isinstance(products, list) else [],
            "claims": claims if isinstance(claims, list) else []
        }

    except (json.JSONDecodeError, OSError, ValueError):
        print("Warning: Could not load saved warranty information.")
        return {"products": [], "claims": []}


def save_data(data):
    DATA_FILE.write_text(
        json.dumps(data, indent=4),
        encoding="utf-8"
    )


def next_id(items):
    return max(
        (
            item.get("id", 0)
            for item in items
            if isinstance(item, dict)
            and isinstance(item.get("id"), int)
        ),
        default=0
    ) + 1


def get_date(prompt):
    value = input(prompt).strip()

    try:
        return datetime.strptime(value, "%Y-%m-%d").date()
    except ValueError:
        print("Invalid date. Use YYYY-MM-DD format.")
        return None


def register_product(data):
    name = input("Product name: ").strip()
    brand = input("Brand: ").strip()
    serial = input("Serial number: ").strip()
    purchase_date = get_date("Purchase date (YYYY-MM-DD): ")

    if not name or not brand or not serial or not purchase_date:
        print("All product details are required.")
        return

    if any(
        item.get("serial_number", "").lower() == serial.lower()
        for item in data["products"]
    ):
        print("A product with this serial number already exists.")
        return

    try:
        months = int(input("Warranty duration in months: "))
        if months < 1 or months > 120:
            print("Warranty duration must be between 1 and 120 months.")
            return
    except ValueError:
        print("Enter a valid number of months.")
        return

    expiration = purchase_date + timedelta(days=months * 30)

    product = {
        "id": next_id(data["products"]),
        "name": name,
        "brand": brand,
        "serial_number": serial,
        "purchase_date": purchase_date.isoformat(),
        "warranty_months": months,
        "expiration_date": expiration.isoformat()
    }

    data["products"].append(product)
    save_data(data)

    print("Product registered successfully.")
    print(f"Warranty expiration date: {expiration}")


def list_products(data):
    if not data["products"]:
        print("No registered products.")
        return

    print("\nREGISTERED PRODUCTS")

    for product in data["products"]:
        try:
            expiration = date.fromisoformat(product["expiration_date"])
            status = "Active" if expiration >= date.today() else "Expired"
        except (ValueError, KeyError, TypeError):
            status = "Unknown"

        print("-" * 40)
        print(f"ID: {product.get('id', 'N/A')}")
        print(f"Product: {product.get('name', 'N/A')}")
        print(f"Brand: {product.get('brand', 'N/A')}")
        print(f"Serial: {product.get('serial_number', 'N/A')}")
        print(f"Expiration: {product.get('expiration_date', 'N/A')}")
        print(f"Warranty status: {status}")


def find_product(data, product_id):
    return next(
        (
            product for product in data["products"]
            if product.get("id") == product_id
        ),
        None
    )


def create_claim(data):
    try:
        product_id = int(input("Enter product ID: "))
    except ValueError:
        print("Invalid product ID.")
        return

    product = find_product(data, product_id)

    if not product:
        print("Product not found.")
        return

    try:
        expiration = date.fromisoformat(product["expiration_date"])
        if expiration < date.today():
            print("This product's warranty has expired.")
            return
    except (ValueError, KeyError, TypeError):
        print("Product warranty date is invalid.")
        return

    issue = input("Describe the product issue: ").strip()

    if not issue:
        print("Issue description cannot be empty.")
        return

    claim = {
        "id": next_id(data["claims"]),
        "product_id": product_id,
        "product_name": product.get("name", "Unknown"),
        "issue": issue,
        "created_at": datetime.now().strftime("%Y-%m-%d"),
        "status": "submitted"
    }

    data["claims"].append(claim)
    save_data(data)

    print(f"Service request created. Claim ID: {claim['id']}")


def update_claim(data):
    try:
        claim_id = int(input("Enter claim ID: "))
    except ValueError:
        print("Invalid claim ID.")
        return

    claim = next(
        (
            item for item in data["claims"]
            if item.get("id") == claim_id
        ),
        None
    )

    if not claim:
        print("Claim not found.")
        return

    print("\nCLAIM STATUSES")
    for index, status in enumerate(VALID_STATUSES, start=1):
        print(f"{index}. {status}")

    try:
        selection = int(input("Choose a new status: "))
        if selection < 1 or selection > len(VALID_STATUSES):
            raise ValueError
    except ValueError:
        print("Invalid status selection.")
        return

    claim["status"] = VALID_STATUSES[selection - 1]
    claim["updated_at"] = datetime.now().strftime("%Y-%m-%d")

    save_data(data)
    print("Claim status updated successfully.")


def show_claims(data):
    if not data["claims"]:
        print("No service claims found.")
        return

    print("\nSERVICE CLAIM HISTORY")

    for claim in data["claims"]:
        print(
            f"Claim #{claim.get('id')} | "
            f"Product: {claim.get('product_name')} | "
            f"Issue: {claim.get('issue')} | "
            f"Status: {claim.get('status')}"
        )


def expiring_products(data):
    today = date.today()
    limit = today + timedelta(days=30)

    matches = []

    for product in data["products"]:
        try:
            expiration = date.fromisoformat(product["expiration_date"])
            if today <= expiration <= limit:
                matches.append((product, expiration))
        except (ValueError, KeyError, TypeError):
            continue

    if not matches:
        print("No warranties are expiring within the next 30 days.")
        return

    print("\nWARRANTIES EXPIRING SOON")

    for product, expiration in sorted(
        matches,
        key=lambda item: item[1]
    ):
        remaining = (expiration - today).days

        print(
            f"{product.get('name', 'Unknown')} | "
            f"Serial: {product.get('serial_number', 'N/A')} | "
            f"Expires: {expiration} | "
            f"Days remaining: {remaining}"
        )


def main():
    data = load_data()

    while True:
        print("\nDIGITAL WARRANTY SERVICE TRACKER")
        print("1. Register product")
        print("2. View registered products")
        print("3. Create service claim")
        print("4. Update claim status")
        print("5. View service claims")
        print("6. Check expiring warranties")
        print("7. Exit")

        choice = input("Choose an option: ").strip()

        if choice == "1":
            register_product(data)
        elif choice == "2":
            list_products(data)
        elif choice == "3":
            create_claim(data)
        elif choice == "4":
            update_claim(data)
        elif choice == "5":
            show_claims(data)
        elif choice == "6":
            expiring_products(data)
        elif choice == "7":
            print("Warranty tracker closed.")
            break
        else:
            print("Invalid option. Please try again.")


if __name__ == "__main__":
    main()
