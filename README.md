# #include <iostream>
#include <vector>
#include <string>
#include <iomanip>
#include <ctime>
using namespace std;
// PRODUCT CLASS
class Product {
public:
    int id;
    string name;
    string category;
    double costPrice;
    double sellingPrice;
    int quantity;
    Product(int i, string n, string c,
            double cp, double sp, int q) {
        id = i;
        name = n;
        category = c;
        costPrice = cp;
        sellingPrice = sp;
        quantity = q;
    }
};
// SALE CLASS
class Sale {
public:
    int productID;
    int quantity;
    double total;
    Sale(int id, int q, double t) {
        productID = id;
        quantity = q;
        total = t;
    }
};
// EXPENSE CLASS
class Expense {
public:
    string description;
    double amount;
    Expense(string d, double a) {
        description = d;
        amount = a;
    }
};
// MAIN POS SYSTEM
class StationeryPOS {
private:
    vector<Product> products;
    vector<Sale> sales;
    vector<Expense> expenses;
    double totalRevenue = 0;
    double totalCost = 0;
public:
    // ADD PRODUCT
    void addProduct() {
        int id, quantity;
        string name, category;
        double cost, selling;
        cout << "\nEnter Product ID: ";
        cin >> id;
        cin.ignore();
        cout << "Product Name: ";
        getline(cin, name);
        cout << "Category: ";
        getline(cin, category);
        cout << "Cost Price (GHS): ";
        cin >> cost;
        cout << "Selling Price (GHS): ";
        cin >> selling;
        cout << "Quantity: ";
        cin >> quantity;
        if (cost < 0 || selling < 0 || quantity < 0) {
            cout << "Invalid product information!\n";
            return;
        }
        for (const auto& p : products) {
            if (p.id == id) {
                cout << "Product ID already exists!\n";
                return;
            }
        }
        products.emplace_back(
            id, name, category, cost, selling, quantity
        );
        cout << "\nProduct added successfully!\n";
    }
    // DISPLAY PRODUCTS
    void displayProducts() {
        cout << "\n========== INVENTORY ==========\n";
        cout << left << setw(8) << "ID"
             << setw(20) << "Product"
             << setw(15) << "Category"
             << setw(12) << "Price"
             << setw(10) << "Stock" << endl;
        for (const auto& p : products) {
            cout << left << setw(8) << p.id
                 << setw(20) << p.name
                 << setw(15) << p.category
                 << setw(12) << p.sellingPrice
                 << setw(10) << p.quantity << endl;
        }
    }
    // SEARCH PRODUCT
    void searchProduct() {
        int id;
        cout << "\nEnter Product ID: ";
        cin >> id;
        for (const auto& p : products) {
            if (p.id == id) {
                cout << "\nProduct: " << p.name;
                cout << "\nCategory: " << p.category;
                cout << "\nSelling Price: GHS "
                     << p.sellingPrice;
                cout << "\nAvailable Stock: "
                     << p.quantity << endl;
                return;
            }
        }
        cout << "Product not found!\n";
    }
    // PROCESS SALE
    void processSale() {
        int id, quantity;
        cout << "\nEnter Product ID: ";
        cin >> id;
        for (auto& p : products) {
            if (p.id == id) {
                cout << "Product: " << p.name << endl;
                cout << "Available Stock: "
                     << p.quantity << endl;
                cout << "Enter Quantity: ";
                cin >> quantity;
                if (quantity <= 0 ||
                    quantity > p.quantity) {
                    cout << "Invalid quantity!\n";
                    return;
                }
                double subtotal =
                    quantity * p.sellingPrice;
                double cost =
                    quantity * p.costPrice;
                cout << "\nTotal: GHS "
                     << fixed << setprecision(2)
                     << subtotal << endl;
                double payment;
                cout << "Amount Paid: GHS ";
                cin >> payment;
                if (payment < subtotal) {
                    cout << "Insufficient payment!\n";
                    return;
                }
                double change = payment - subtotal;
                p.quantity -= quantity;
                totalRevenue += subtotal;
                totalCost += cost;
                sales.emplace_back(
                    id, quantity, subtotal
                );
                cout << "\n======= SALES RECEIPT =======\n";
                cout << "Product: " << p.name << endl;
                cout << "Quantity: " << quantity << endl;
                cout << "Total: GHS " << subtotal << endl;
                cout << "Paid: GHS " << payment << endl;
                cout << "Change: GHS " << change << endl;
                cout << "Thank you for shopping!\n";
                cout << "=============================\n";
                return;
            }
        }
        cout << "Product not found!\n";
    }
    // ADD EXPENSE
    void addExpense() {
        string description;
        double amount;
        cin.ignore();
        cout << "\nExpense Description: ";
        getline(cin, description);
        cout << "Expense Amount (GHS): ";
        cin >> amount;
        if (amount <= 0) {
            cout << "Invalid expense amount!\n";
            return;
        }
        expenses.emplace_back(description, amount);
        cout << "Expense recorded successfully!\n";
    }
    // SALES REPORT
    void salesReport() {
        double totalExpenses = 0;
        for (const auto& e : expenses) {
            totalExpenses += e.amount;
        }
        double grossProfit = totalRevenue - totalCost;
        double netProfit = grossProfit - totalExpenses;
        cout << "\n========== BUSINESS REPORT ==========\n";
        cout << fixed << setprecision(2);
        cout << "Total Sales: GHS "
             << totalRevenue << endl;
        cout << "Cost of Goods Sold: GHS "
             << totalCost << endl;
        cout << "Gross Profit: GHS "
             << grossProfit << endl;
        cout << "Total Expenses: GHS "
             << totalExpenses << endl;
        cout << "Net Profit: GHS "
             << netProfit << endl;
        cout << "Total Transactions: "
             << sales.size() << endl;
        cout << "=====================================\n";
    }
    // LOW STOCK ALERT
    void lowStockAlert() {
        cout << "\n======= LOW STOCK PRODUCTS =======\n";
        for (const auto& p : products) {
            if (p.quantity <= 5) {
                cout << p.name
                     << " - Remaining: "
                     << p.quantity << endl;
            }
        }
    }
    // MAIN MENU
    void menu() {
        int choice;
        do {
            cout << "\n";
            cout << "====================================\n";
            cout << " SMART STATIONERY POS SYSTEM\n";
            cout << "====================================\n";
            cout << "1. Add Product\n";
            cout << "2. View Inventory\n";
            cout << "3. Search Product\n";
            cout << "4. Process Sale\n";
            cout << "5. Record Expense\n";
            cout << "6. Sales Report\n";
            cout << "7. Low Stock Alert\n";
            cout << "8. Exit\n";
            cout << "\nSelect Option: ";
            cin >> choice;
            switch (choice) {
                case 1:
                    addProduct();
                    break;
                case 2:
                    displayProducts();
                    break;
                case 3:
                    searchProduct();
                    break;
                case 4:
                    processSale();
                    break;
                case 5:
                    addExpense();
                    break;
                case 6:
                    salesReport();
                    break;
                case 7:
                    lowStockAlert();
                    break;
                case 8:
                    cout << "Thank you for using Smart Stationery POS!\n";
                    break;
                default:
                    cout << "Invalid option. Try again!\n";
            }
        } while (choice != 8);
    }
};
// MAIN FUNCTION
int main() {
    StationeryPOS system;
    system.menu();
    return 0;
}