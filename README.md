KRUTHI.N
NNM24IS112

LAB 5

package Stack;

public enum Gender {
    MALE, FEMALE, OTHER
}


package Stack;

public class Person {
    private String name;
    private int age;
    private Gender gender;

    public Person(String name, int age, Gender gender) {
        this.name = name;
        this.age = age;
        this.gender = gender;
    }

    public void displayPerson() {
        System.out.println("Name : " + name);
        System.out.println("Age  : " + age);
        System.out.println("Gender : " + gender);
    }
}


package Stack;

public class Stack {
    private Person[] arr;
    private int top;
    private int capacity;

    // empty stack constructor
    public Stack(int size) {
        capacity = size;
        arr = new Person[capacity];
        top = -1;
    }

    // initialize with array of Persons
    public Stack(Person[] input) {
        capacity = input.length;
        arr = new Person[capacity];
        top = -1;
        for (Person p : input) {
            push(p);
        }
    }

    // push one Person
    public void push(Person p) {
        if (top == capacity - 1) {
            System.out.println(" Stack overflow! Cannot insert.");
            return;
        }
        arr[++top] = p;
    }

    // push two Persons
    public void push(Person p1, Person p2) {
        push(p1);
        push(p2);
    }

    // pop one Person
    public Person pop() {
        if (top == -1) {
            System.out.println("⚠ Stack underflow! Nothing to pop.");
            return null;
        }
        return arr[top--];
    }

    // pop multiple Persons
    public void pop(int n) {
        if (n > top + 1) {
            System.out.println(" Not enough persons in stack. Only " + (top + 1) + " left.");
            n = top + 1;
        }
        for (int i = 0; i < n; i++) {
            Person p = pop();
            if (p != null) {
                System.out.println("Popped -> ");
                p.displayPerson();
            }
        }
    }

    // display all
    public void display() {
        if (top == -1) {
            System.out.println("Stack is empty.");
            return;
        }
        System.out.println("Current Persons in Stack (Total: " + (top + 1) + "):");
        for (int i = top; i >= 0; i--) {
            arr[i].displayPerson();
        }
    }

    // display top n
    public void display(int n) {
        if (top == -1) {
            System.out.println("⚠ Stack is empty.");
            return;
        }
        System.out.println("Top " + n + " Person(s):");
        for (int i = top; i >= 0 && n > 0; i--, n--) {
            arr[i].displayPerson();
        }
    }
}


package Stack;
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        Stack stackObj = null;

        System.out.println("=== Person Stack Program ===");
        System.out.println("1. Create empty stack (enter size)");
        System.out.println("2. Initialize with array of Persons");
        System.out.print("Enter your choice: ");
        int choice = sc.nextInt();

        if (choice == 1) {
            System.out.print("Enter size of stack: ");
            int size = sc.nextInt();
            stackObj = new Stack(size);
        } else if (choice == 2) {
            System.out.print("Enter number of Persons: ");
            int n = sc.nextInt();
            sc.nextLine();
            Person arr[] = new Person[n];
            for (int i = 0; i < n; i++) {
                System.out.println("\nEnter details for Person " + (i + 1) + ":");

                System.out.print("Name: ");
                String name = sc.nextLine();

                System.out.print("Age: ");
                int age = sc.nextInt();
                sc.nextLine();

                System.out.print("Gender (MALE/FEMALE/OTHER): ");
                String genderInput = sc.nextLine().toUpperCase();
                Gender gender;
                try {
                    gender = Gender.valueOf(genderInput);
                } catch (Exception e) {
                    gender = Gender.OTHER; // default if wrong input
                }

                arr[i] = new Person(name, age, gender);
            }
            stackObj = new Stack(arr);
        }

        int option;
        do {
            System.out.println("\n--- MENU ---");
            System.out.println("1. Push one Person");
            System.out.println("2. Push two Persons");
            System.out.println("3. Pop one Person");
            System.out.println("4. Pop multiple Persons");
            System.out.println("5. Display all Persons");
            System.out.println("6. Display top n Persons");
            System.out.println("7. Exit");
            System.out.print("Enter choice: ");
            option = sc.nextInt();

            switch (option) {
                case 1:
                    sc.nextLine();
                    System.out.print("Name: ");
                    String n1 = sc.nextLine();
                    System.out.print("Age: ");
                    int a1 = sc.nextInt();
                    sc.nextLine();
                    System.out.print("Gender: ");
                    String g1 = sc.nextLine().toUpperCase();
                    Gender gen1;
                    try { gen1 = Gender.valueOf(g1); } catch(Exception e) { gen1 = Gender.OTHER; }
                    stackObj.push(new Person(n1, a1, gen1));
                    break;

                case 2:
                    sc.nextLine();
                    System.out.print("Person1 Name: ");
                    String n2a = sc.nextLine();
                    System.out.print("Age: ");
                    int a2a = sc.nextInt();
                    sc.nextLine();
                    System.out.print("Gender: ");
                    String g2a = sc.nextLine().toUpperCase();
                    Gender gen2a;
                    try { gen2a = Gender.valueOf(g2a); } catch(Exception e) { gen2a = Gender.OTHER; }

                    System.out.print("Person2 Name: ");
                    String n2b = sc.nextLine();
                    System.out.print("Age: ");
                    int a2b = sc.nextInt();
                    sc.nextLine();
                    System.out.print("Gender: ");
                    String g2b = sc.nextLine().toUpperCase();
                    Gender gen2b;
                    try { gen2b = Gender.valueOf(g2b); } catch(Exception e) { gen2b = Gender.OTHER; }

                    stackObj.push(new Person(n2a, a2a, gen2a), new Person(n2b, a2b, gen2b));
                    break;

                case 3:
                    Person popped = stackObj.pop();
                    if (popped != null) {
                        System.out.println("Popped -> ");
                        popped.displayPerson();
                    }
                    break;

                case 4:
                    System.out.print("Enter number of Persons to pop: ");
                    int num = sc.nextInt();
                    stackObj.pop(num);
                    break;

                case 5:
                    stackObj.display();
                    break;

                case 6:
                    System.out.print("Enter number of top Persons: ");
                    int topN = sc.nextInt();
                    stackObj.display(topN);
                    break;

                case 7:
                    System.out.println("Exiting program...");
                    break;

                default:
                    System.out.println("Invalid choice!");
            }
        } while (option != 7);

        sc.close();
    }
}

