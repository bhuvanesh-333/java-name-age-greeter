# Java Name & Age Greeter

A very simple Java console program that asks for the user's name and age, then prints a friendly greeting and shows how old they will be next year.

## Features

- Reads the user's name using `Scanner`
- Reads the user's age as an integer
- Prints a greeting with the name
- Displays current age and age next year
- Demonstrates basic console input/output in Java

## Code

The main class:

package pratice;

import java.util.Scanner;

public class Nameage {
public static void main(String[] args) {
Scanner sc = new Scanner(System.in);

text
    System.out.print("Enter your name: ");
    String name = sc.nextLine();

    System.out.print("Enter your age: ");
    int age = sc.nextInt();

    System.out.println("\nHello, " + name + "!");
    System.out.println("You are " + age + " years old.");
    System.out.println("Next year, you will be " + (age + 1) + " years old.");

    sc.close();
}
}

text

## How to Run

1. Make sure Java (JDK) is installed and `javac` / `java` work in your terminal.

2. Clone this repository:
