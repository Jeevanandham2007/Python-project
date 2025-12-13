House Rental System

house_list = []

def add_house():
    print("\n🏠 \033[94mAdd a House Listing\033[0m")
    print("-" * 60)
    
    house_id = input("House ID         : ")
    location = input("Location         : ")
    bedrooms = input("Number of Rooms  : ")
    price = input("Monthly Rent ($) : ")
    owner = input("Owner Name       : ")

    house = {
        "id": house_id,
        "location": location,
        "bedrooms": bedrooms,
        "price": price,
        "owner": owner
    }

    house_list.append(house)
    print("\n✅ \033[92mHouse added successfully!\033[0m\n")

def view_houses():
    print("\n📋 \033[94mAll Available Houses\033[0m")
    print("-" * 60)

    if not house_list:
        print("No house listings available.\n")
        return

    for h in house_list:
        print(f"ID       : {h['id']}")
        print(f"Location : {h['location']}")
        print(f"Rooms    : {h['bedrooms']}")
        print(f"Rent     : ${h['price']}")
        print(f"Owner    : {h['owner']}")
        print("-" * 40)

def search_house():
    location_query = input("\n🔍 Enter location to search: ").lower()
    print(f"\n🏘 Houses in '{location_query.title()}':\n" + "-" * 60)
    
    found = False
    for h in house_list:
        if location_query in h['location'].lower():
            print(f"ID       : {h['id']}")
            print(f"Location : {h['location']}")
            print(f"Rooms    : {h['bedrooms']}")
            print(f"Rent     : ${h['price']}")
            print(f"Owner    : {h['owner']}")
            print("-" * 40)
            found = True

    if not found:
        print("No listings found for that location.\n")

def main():
    while True:
        print("\n🏡 \033[1mHouse Rental System Menu\033[0m")
        print("1. Add House Listing")
        print("2. View All Houses")
        print("3. Search by Location")
        print("4. Exit")
        print("-" * 60)
        choice = input("Choose an option (1-4): ")

        if choice == '1':
            add_house()
        elif choice == '2':
            view_houses()
        elif choice == '3':
            search_house()
        elif choice == '4':
            print("👋 Exiting House Rental System. Goodbye!")
            break
        else:
            print("❌ Invalid option. Please try again.\n")

# ✅ Fixed this line
if __name__ == "__main__":
    main()
