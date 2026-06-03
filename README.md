# Banking System (Simple Java CLI)

A simple banking system project implemented in Java. It demonstrates basic domain modeling (Account, Customer, Transaction), repository layers, service layer, and input validation with custom exceptions.

## Features

- Create and manage customer accounts
- Perform deposits, withdrawals, and transfers
- Record transactions with types and timestamps
- Basic validation and custom exceptions

## Requirements

- Java 17 or newer
- POSIX-like shell (for build/run commands)

## Build

Compile all Java sources into the `bin` folder:

```bash
mkdir -p bin
find src -name "*.java" > sources.txt
javac -d bin @sources.txt
rm sources.txt
```

Alternatively, compile all at once:

```bash
javac -d bin $(find src -name "*.java")
```

## Run

Run the main class:

```bash
java -cp bin app.Main
```

## Project Structure

- `src/` - Java source files organized by package
  - `app/` - `Main.java` (application entrypoint)
  - `domain/` - domain models (`Account`, `Customer`, `Transaction`, `Type`)
  - `exceptions/` - custom exceptions for validation and business rules
  - `repository/` - repository interfaces and simple in-memory implementations
  - `service/` - service interfaces and implementations
  - `util/` - validation helpers
- `bin/` - compiled classes (generated after build)
- `lib/` - external libraries (if any)

## Notes

- Ensure the package declarations in the `.java` files match their folder structure under `src/` (e.g., `package app;` in `src/app/Main.java`).
- This project is a small learning/demo project and not intended for production use.

## Contributing

Feel free to open issues or make pull requests with improvements.

## License

MIT-style: use as you like for learning and demonstrations.
