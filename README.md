# Basic-Programs
Write a program to print whether a number is even or odd, also take input from the user.
import java.util.*;
class Main {
    public static void main(String[] args) {
        Scanner sc=new Scanner(System.in);
        System.out.println("Enter a number:");
        int n=sc.nextInt();
        if(n%2==0)
           System.out.println("Even:"+n);
        else
           System.out.println("Odd:"+n);
    }
}
