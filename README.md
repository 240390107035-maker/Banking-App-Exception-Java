// Vedika Patel - 240390107035

// Custom Exception
class NotSufficientFundException extends Exception {
    public NotSufficientFundException(String msg) {
        super(msg);
    }
}

// BankAccount class
class BankAccount {
    double balance;

    // Constructor
    public BankAccount() {
        balance = 1000.00;
    }

    // Deposit method
    public void deposit(double amount) {
        balance += amount;
        System.out.println("Deposited: " + amount);
        System.out.println("Balance: " + balance);
    }

    // Withdraw method
    public void withdraw(double amount) throws NotSufficientFundException {
        if (amount > balance) {
            throw new NotSufficientFundException("Not Sufficient Fund");
        }
        balance -= amount;
        System.out.println("Withdrawn: " + amount);
        System.out.println("Balance: " + balance);
    }
}

// Main class
public class BankingApp {
    public static void main(String[] args) {

        BankAccount acc = new BankAccount();

        try {
            acc.deposit(1000.00);

            acc.withdraw(400.00);
            acc.withdraw(300.00);
            acc.withdraw(500.00); // This will throw exception

        } 
        catch (NotSufficientFundException e) {
            System.out.println("Exception: " + e.getMessage());
        } 
        finally {
            System.out.println("Transaction process completed");
        }
    }
}
