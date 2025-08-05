# Library App

## Description

Library App is a console-based library management system built with .NET 8 and C#. It demonstrates clean architecture principles, dependency injection, and test-driven development. The application allows users to search for patrons, manage book loans, and handle membership renewals through a command-line interface.

## Project Structure

- AccelerateDevGitHubCopilot.sln
- README.md
- src/
    - Library.ApplicationCore/
        - Library.ApplicationCore.csproj
        - Entities/
        - Enums/
        - Interfaces/
        - Services/
    - Library.Console/
        - appSettings.json
        - CommonActions.cs
        - ConsoleApp.cs
        - ConsoleState.cs
        - Library.Console.csproj
        - Json/
        - Program.cs
    - Library.Infrastructure/
        - Library.Infrastructure.csproj
        - Data/
- tests/
    - UnitTests/
        - LoanFactory.cs
        - ...

## Key Classes and Interfaces

- **[ConsoleApp](src/Library.Console/ConsoleApp.cs)**  
  Main state machine and controller for the console UI.

- **[Program](src/Library.Console/Program.cs)**  
  Application entry point; configures dependency injection and starts the app.

- **[IPatronRepository](src/Library.ApplicationCore/Interfaces/IPatronRepository.cs)**  
  Interface for patron data access.

- **[ILoanRepository](src/Library.ApplicationCore/Interfaces/ILoanRepository.cs)**  
  Interface for loan data access.

- **[ILoanService](src/Library.ApplicationCore/Services/ILoanService.cs)**  
  Business logic for loan operations.

- **[IPatronService](src/Library.ApplicationCore/Services/IPatronService.cs)**  
  Business logic for patron operations.

- **[JsonPatronRepository](src/Library.Infrastructure/Data/JsonPatronRepository.cs)**  
  JSON-backed implementation of patron repository.

- **[JsonLoanRepository](src/Library.Infrastructure/Data/JsonLoanRepository.cs)**  
  JSON-backed implementation of loan repository.

## Usage

1. **Build the project:**
    ```sh
    dotnet build
    ```

2. **Run the console application:**
    ```sh
    dotnet run --project src/Library.Console/Library.Console.csproj
    ```

3. **Follow the on-screen prompts** to search for patrons, view details, manage loans, and renew memberships.

## License

This project is licensed under the MIT License. See the LICENSE file for details.
