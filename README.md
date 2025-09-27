# Balance-py
# Simple Bank Balance Program in Python

balance = 0  # initial balance

def check_balance():
    print(f"\n💰 Your current balance is: {balance} PKR")

def deposit():
    global balance
    amount = float(input("\nEnter amount to deposit: "))
    if amount > 0:
        balance += amount
        print(f"✅ {amount} PKR deposited successfully.")
    else:
        print("❌ Invalid deposit amount.")

def withdraw():
    global balance
    amount = float(input("\nEnter amount to withdraw: "))
    if amount > balance:
        print("❌ Insufficient balance.")
    elif amount <= 0:
        print("❌ Invalid withdrawal amount.")
    else:
        balance -= amount
        print(f"✅ {amount} PKR withdrawn successfully.")

# Main Program
while True:
    print("\n=== Bank Menu ===")
    print("1. Check Balance")
    print("2. Deposit Money")
    print("3. Withdraw Money")
    print("4. Exit")

    choice = input("Choose an option: ")

    if choice == "1":
        check_balance()
    elif choice == "2":
        deposit()
    elif choice == "3":
        withdraw()
    elif choice == "4":
        print("Thank you for banking with us! 🏦")
        break
    else:
        print("❌ Invalid choice. Please try again.")
        
