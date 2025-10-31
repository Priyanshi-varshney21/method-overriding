// Superclass
class Animal {
    public void sound() {
        System.out.println("Animal makes a sound");
    }
}

// Subclass
class Dog extends Animal {
    @Override
    public void sound() {
        System.out.println("Dog barks");
    }
}

public class Main {
    public static void main(String[] args) {
        Animal a1 = new Animal();
        Animal a2 = new Dog();  // reference of type Animal, object of type Dog

        a1.sound();  // outputs: Animal makes a sound
        a2.sound();  // outputs: Dog barks
    }
}
