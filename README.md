### ПРАКТИКА №1: "Hello, World!"
```java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Привет, мир! Это моя первая программа на Java.");
    }
}
ПРАКТИКА №2: Переменные и типы данных
code
Java
public class StudentInfo {
    public static void main(String[] args) {
        String name = "Александр";
        int age = 19;
        double averageGeographyGrade = 4.8;
        boolean isStudent = true;
        char gradeLetter = 'A';

        System.out.println("Имя: " + name);
        System.out.println("Возраст: " + age);
        System.out.println("Средний бал по географии: " + averageGeographyGrade);
        System.out.println("Является студентом: " + (isStudent ? "Да" : "Нет"));
        System.out.println("Оценка (символ): " + gradeLetter);
    }
}
ПРАКТИКА №3: Циклы
code
Java
import java.util.Scanner;

public class LoopsPractice {
    public static void main(String[] args) {
        System.out.print("Числа от 1 до 10: ");
        for (int i = 1; i <= 10; i++) System.out.print(i + " ");
        
        int sum = 0, j = 1;
        while (j <= 100) { sum += j; j++; }
        System.out.println("\nСумма чисел от 1 до 100: " + sum);

        Scanner scanner = new Scanner(System.in);
        String password;
        do {
            System.out.print("Введите пароль: ");
            password = scanner.nextLine();
        } while (!password.equals("java123"));
        System.out.println("Доступ разрешён!");
        scanner.close();
    }
}
ПРАКТИКА №4: Массивы
code
Java
public class ArraysPractice {
    public static void main(String[] args) {
        int[] numbers = {10, 25, 7, 42, 18};
        int sum = 0, max = numbers[0];
        for (int num : numbers) {
            sum += num;
            if (num > max) max = num;
        }
        System.out.println("Сумма элементов: " + sum + ", Максимум: " + max);
    }
}
ПРАКТИКА №5: Методы
code
Java
public class MethodsPractice {
    public static void main(String[] args) {
        System.out.println("Сумма (10+20): " + sum(10, 20));
        System.out.println("Число 8 четное? " + isEven(8));
    }
    public static int sum(int a, int b) { return a + b; }
    public static boolean isEven(int n) { return n % 2 == 0; }
}
ПРАКТИКА №6: Классы и объекты
code
Java
class Book {
    private String title;
    private String author;
    public Book(String title, String author) { this.title = title; this.author = author; }
    public void display() { System.out.println("Книга: " + title + " (" + author + ")"); }
}

public class BookMain {
    public static void main(String[] args) {
        new Book("1984", "Дж. Оруэлл").display();
    }
}
ПРАКТИКА №7: Наследование
code
Java
abstract class Vehicle {
    protected String brand;
    public Vehicle(String brand) { this.brand = brand; }
    public abstract void start();
}

class Car extends Vehicle {
    public Car(String brand) { super(brand); }
    @Override
    public void start() { System.out.println(brand + " заведён."); }
}

public class InheritanceDemo {
    public static void main(String[] args) {
        new Car("Toyota").start();
    }
}
ПРАКТИКА №8: ArrayList
code
Java
import java.util.*;

public class ToDoList {
    public static void main(String[] args) {
        ArrayList<String> tasks = new ArrayList<>(Arrays.asList("Выучить Java", "Сдать практику"));
        System.out.println("Задачи: " + tasks);
    }
}
ПРАКТИКА №9: Исключения
code
Java
public class ExceptionDemo {
    public static void main(String[] args) {
        try {
            int res = 10 / 0;
        } catch (ArithmeticException e) {
            System.out.println("Ошибка: деление на ноль.");
        }
    }
}
ПРАКТИКА №10: Работа с файлами
code
Java
import java.io.*;
import java.nio.file.*;

public class FilePractice {
    public static void main(String[] args) throws IOException {
        Files.write(Paths.get("output.txt"), "Java Core Practice".getBytes());
        System.out.println("Файл успешно создан.");
    }
}
ПРАКТИКА №11: Stream API
code
Java
import java.util.*;
import java.util.stream.*;

public class StreamDemo {
    public static void main(String[] args) {
        List<Integer> list = Arrays.asList(1, 2, 3, 4, 5);
        List<Integer> res = list.stream().filter(n -> n > 2).collect(Collectors.toList());
        System.out.println("Числа > 2: " + res);
    }
}
ПРАКТИКА №12: Дата и время
code
Java
import java.time.LocalDate;

public class DateTimePractice {
    public static void main(String[] args) {
        System.out.println("Текущая дата: " + LocalDate.now());
    }
}
ПРАКТИКА №13: Коллекции (Set, Map)
code
Java
import java.util.*;

public class CollectionsTask {
    public static void main(String[] args) {
        Map<String, Integer> map = new HashMap<>();
        map.put("Студент", 5);
        System.out.println("Оценка: " + map);
    }
}
ПРАКТИКА №14: Многопоточность
code
Java
public class Multithreading {
    public static void main(String[] args) {
        new Thread(() -> System.out.println("Дополнительный поток запущен")).start();
    }
}
ПРАКТИКА №15: Рандом и массивы
code
Java
import java.util.Random;

public class RandomArrays {
    public static void main(String[] args) {
        int[] arr = new int[5];
        for(int i=0; i<5; i++) arr[i] = new Random().nextInt(100);
        System.out.println("Массив заполнен случайными числами.");
    }
}
ПРАКТИКА №16: Двумерные массивы
code
Java
public class MatrixIdentity {
    public static void main(String[] args) {
        int[][] m = new int[3][3];
        for(int i=0; i<3; i++) m[i][i] = 1;
        System.out.println("Матрица с диагональю создана.");
    }
}
ПРАКТИКА №17: Хеш-таблицы (HashMap)
code
Java
import java.util.HashMap;

public class Gradebook {
    public static void main(String[] args) {
        HashMap<String, Integer> journal = new HashMap<>();
        journal.put("Иван", 85);
        System.out.println("Журнал: " + journal);
    }
}
ПРАКТИКА №18: Сумма матрицы
code
Java
public class MatrixSum {
    public static void main(String[] args) {
        int[][] m = {{1, 2}, {3, 4}};
        int sum = 0;
        for(int[] row : m) for(int v : row) sum += v;
        System.out.println("Итоговая сумма: " + sum);
    }
}
