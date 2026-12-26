<p align="center">
  <img src="docs/banner.png" alt="java-experiments: small Java programs for learning by running them" width="100%">
</p>

[![GitHub stars](https://img.shields.io/github/stars/viveknaskar/java-experiments)](https://github.com/viveknaskar/java-experiments/stargazers)
[![GitHub last commit](https://img.shields.io/github/last-commit/viveknaskar/java-experiments)](https://github.com/viveknaskar/java-experiments/commits/master)
[![Open issues](https://img.shields.io/github/issues/viveknaskar/java-experiments)](https://github.com/viveknaskar/java-experiments/issues)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

# Java Experiments

Small Java programs that I use to practise and understand core ideas. Most files show one idea and have their own `main` method, so you can run them one at a time.

- [Quick start](#quick-start)
- [Core examples](#core-examples)
- [Breaking and protecting a singleton](#breaking-and-protecting-a-singleton)
- [Multithreading](#multithreading)
- [Small apps](#small-apps)

## Quick start

You need **JDK 17 or newer**. The core examples don't need any other libraries.

```bash
git clone https://github.com/viveknaskar/java-experiments.git
cd java-experiments

javac -d out src/main/java/com/javaexperiments/*.java
java -cp out com.javaexperiments.DecoratorExample
```

Output:

```text
Margherita Cost :$100.0
FarmHouse with Fresh Tomato topping  Cost :$235.0
Margherita with Cheese Burst topping  Cost :$150.0
```

To run another example, change the class name at the end.

## Core examples

Programs marked with * wait for you to type something.

### Strings

| Program | What it shows |
| --- | --- |
| [ReverseString](src/main/java/com/javaexperiments/ReverseString.java) | Reverses a string with a character array |
| [StringExamples](src/main/java/com/javaexperiments/StringExamples.java) | Common string methods, such as substrings and changing case |
| [StringComparison](src/main/java/com/javaexperiments/StringComparison.java) | Different ways to compare strings |
| [CountingNumberOfWords](src/main/java/com/javaexperiments/CountingNumberOfWords.java) | Counts the words in a sentence |
| [CountingNumberOfCharactersInAWord](src/main/java/com/javaexperiments/CountingNumberOfCharactersInAWord.java) | Counts how often each character appears |
| [DuplicateElementFromAString](src/main/java/com/javaexperiments/DuplicateElementFromAString.java) | Finds the characters that appear more than once |
| [UniqueElementFromAString](src/main/java/com/javaexperiments/UniqueElementFromAString.java) | Finds the characters that appear only once |
| [FirstDuplicateElementFromAString](src/main/java/com/javaexperiments/FirstDuplicateElementFromAString.java) | Finds the first character that repeats |
| [FirstUniqueElementFromAString](src/main/java/com/javaexperiments/FirstUniqueElementFromAString.java) | Finds the first character that does not repeat |
| [IntegerToString](src/main/java/com/javaexperiments/IntegerToString.java) | Converts a number to a string * |

### Streams, arrays and maps

| Program | What it shows |
| --- | --- |
| [StreamsExample](src/main/java/com/javaexperiments/StreamsExample.java) | Filtering, counting and sorting with and without streams |
| [FindingMaxInJava8](src/main/java/com/javaexperiments/FindingMaxInJava8.java) | Finds the largest and smallest number, with a loop and with streams |
| [FindingSecondHighestNumberInArray](src/main/java/com/javaexperiments/FindingSecondHighestNumberInArray.java) | Finds the second highest number |
| [FindingLongestStringInArray](src/main/java/com/javaexperiments/FindingLongestStringInArray.java) | Finds the longest string in two ways |
| [MapAggregationExample](src/main/java/com/javaexperiments/MapAggregationExample.java) | Groups products by category and averages their prices |
| [NestedMapExtractor](src/main/java/com/javaexperiments/NestedMapExtractor.java) | Reads values from nested maps safely |

### Design patterns

| Program | What it shows |
| --- | --- |
| [AdapterExample](src/main/java/com/javaexperiments/AdapterExample.java) | Adapter: one audio player for several file formats |
| [DecoratorExample](src/main/java/com/javaexperiments/DecoratorExample.java) | Decorator: adds toppings to a pizza |
| [FactoryMethodExample](src/main/java/com/javaexperiments/FactoryMethodExample.java) | Factory method: builds a car by its name * |
| [StateExample](src/main/java/com/javaexperiments/StateExample.java) | State: follows a parcel from order to delivery |
| [SingletonExample](src/main/java/com/javaexperiments/SingletonExample.java) | Singleton: allows only one instance |

### Language basics

| Program | What it shows |
| --- | --- |
| [ConstructorExample](src/main/java/com/javaexperiments/ConstructorExample.java) | Constructors, getters and setters |
| [MethodOverloadingExample](src/main/java/com/javaexperiments/MethodOverloadingExample.java) | Methods with the same name and different parameters |
| [GenericsExample](src/main/java/com/javaexperiments/GenericsExample.java) | A generic class |
| [GenericsMethod](src/main/java/com/javaexperiments/GenericsMethod.java) | A generic method |
| [ComparatorExample](src/main/java/com/javaexperiments/ComparatorExample.java) | Sorts players by score, then by name * |
| [StaticInitialization](src/main/java/com/javaexperiments/StaticInitialization.java) | Static initialization blocks * |
| [TryCatchFinallyExample](src/main/java/com/javaexperiments/TryCatchFinallyExample.java) | Exception handling with try, catch and finally * |
| [DateAndTime](src/main/java/com/javaexperiments/DateAndTime.java) | Finds the day of the week for a date * |
| [ScannerClass](src/main/java/com/javaexperiments/ScannerClass.java) | Reads input line by line * |

### Security

| Program | What it shows |
| --- | --- |
| [GenerateKeyPairs](src/main/java/com/javaexperiments/GenerateKeyPairs.java) | Creates a public and private key pair with X25519 |
| [GenerateRandomUsernameAndPassword](src/main/java/com/javaexperiments/GenerateRandomUsernameAndPassword.java) | Creates random passwords, with and without `SecureRandom` |

## Breaking and protecting a singleton

A singleton should only ever have one instance. These programs show three ways to break that rule, and how to stop each one.

| Way to break it | Broken | Protected | How it is protected |
| --- | --- | --- | --- |
| Cloning | [SingletonCloningExample](src/main/java/com/javaexperiments/SingletonCloningExample.java) | [SingletonCloningPreventExample](src/main/java/com/javaexperiments/SingletonCloningPreventExample.java) | `clone()` is overridden |
| Deserialization | [SingletonDeserializationExample](src/main/java/com/javaexperiments/SingletonDeserializationExample.java) | [SingletonDeserializationPreventExample](src/main/java/com/javaexperiments/SingletonDeserializationPreventExample.java) | `readResolve()` returns the same instance |
| Reflection | [SingletonReflectionExample](src/main/java/com/javaexperiments/SingletonReflectionExample.java) | [SingletonReflectionPreventExample](src/main/java/com/javaexperiments/SingletonReflectionPreventExample.java) | The constructor throws an error. The program then stops with an exception |

Each program prints the hash codes of two objects. Different numbers mean the singleton is broken.

## Multithreading

The [java-multithreading](java-multithreading) folder covers how threads work together.

| Topic | Code |
| --- | --- |
| Creating threads | [ThreadOne.java](java-multithreading/src/com/viveknaskar/ThreadOne.java) |
| Anonymous threads | [AnonymousThread.java](java-multithreading/src/com/viveknaskar/AnonymousThread.java) |
| The `synchronized` keyword | [SynchronizedKeywordDemo.java](java-multithreading/src/com/viveknaskar/SynchronizedKeywordDemo.java) |
| The `volatile` keyword | [volatilekeyword](java-multithreading/src/com/viveknaskar/volatilekeyword) |
| Multiple locks | [multiplelocks](java-multithreading/src/com/viveknaskar/multiplelocks) |
| Thread pools | [threadpools](java-multithreading/src/com/viveknaskar/threadpools) |
| Countdown latch | [countdownlatch](java-multithreading/src/com/viveknaskar/countdownlatch) |
| Producer and consumer | [producerconsumer](java-multithreading/src/com/viveknaskar/producerconsumer) |
| `wait()` and `notify()` | [waitandnotify](java-multithreading/src/com/viveknaskar/waitandnotify) |
| Reentrant locks | [reentrantlocks](java-multithreading/src/com/viveknaskar/reentrantlocks) |
| Deadlock | [deadlock](java-multithreading/src/com/viveknaskar/deadlock) |
| Semaphores | [semaphores](java-multithreading/src/com/viveknaskar/semaphores) |
| `Callable` and `Future` | [callablefuture](java-multithreading/src/com/viveknaskar/callablefuture) |
| Interrupting threads | [interruptingthreads](java-multithreading/src/com/viveknaskar/interruptingthreads) |

## Small apps

| Folder | What it does | Needs Maven |
| --- | --- | --- |
| [banking-app](banking-app) | Creates bank accounts from a CSV file of made-up people | No |
| [email-administration-app](email-administration-app) | Creates company email addresses and random passwords | No |
| [encryptor-demo](encryptor-demo) | Encrypts and decrypts text with AES | Yes |
| [pdf-generator](pdf-generator) | Creates PDFs and reads text from them with Apache PDFBox | Yes |

Run Maven from inside the app's own folder. `banking-app` has a fixed path to its CSV file, so change the path in [BankAccountApp.java](banking-app/src/com/viveknaskar/bankaccountapp/BankAccountApp.java) before you run it.

## Contributing

Found a mistake or have an idea for a new example? Open an [issue](https://github.com/viveknaskar/java-experiments/issues) or a pull request.

## License

[MIT](LICENSE)
