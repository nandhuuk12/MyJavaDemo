# Java HelloWorld Project

A simple Java project created with Sketch that demonstrates basic Java functionality.

## Project Structure

```
.
├── README.md
└── src/
    └── main/
        └── java/
            └── com/
                └── sketch/
                    └── HelloWorld.java
```

## Description

This project contains a single Java class `HelloWorld` that prints "Welcome to Sketch!" to the console. The class includes comprehensive Javadoc comments demonstrating proper Java documentation practices.

## Features

- Simple console output
- Proper package structure
- Comprehensive Javadoc comments
- Standard Maven-style directory layout

## Requirements

- Java 8 or higher
- No external dependencies

## How to Build and Run

### Compile

```bash
javac -d build src/main/java/com/sketch/HelloWorld.java
```

### Run

```bash
java -cp build com.sketch.HelloWorld
```

### Alternative (compile and run in one step)

```bash
cd src/main/java
javac com/sketch/HelloWorld.java
java com.sketch.HelloWorld
```

## Expected Output

```
Welcome to Sketch!
```

## Documentation

The code includes Javadoc comments. To generate HTML documentation:

```bash
javadoc -d docs -sourcepath src/main/java com.sketch
```

## License

This is a simple example project created for demonstration purposes.
