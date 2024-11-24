package forloop;
import java.util.Scanner;
public class Forloop {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        System.out.print("Please enter the first letter of your name: ");
        char character = scanner.next().charAt(0);
        for (int i = 1; i <= 8; i++) {
            for (int x = 8; x >= i; x--) {
            System.out.print(" ");
            }
            for (int x = 1; x <= i; x++) {
            System.out.print(character + " ");
            }
            System.out.println(" ");
        }
        System.out.println("ZZZ \u005A\u0061\u006B\u0069\u0072\u0020\u006A\u006F\u006EZZZ");
        for (int i = 8; i >= 1; i--) {
            for (int x = 8; x >= i; x--) {
              System.out.print(" ");
            }
            for (int x = 1; x <= i; x++) {
                System.out.print(character + " ");
            }
            System.out.println(" ");
        }
        scanner.close();
        
    }
}
