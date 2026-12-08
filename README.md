```mermaid
classDiagram
    class Downloadable {
        <<interface>>
        +download() void
    }

    class Streamable {
        <<interface>>
        +stream() void
    }

    class User {
        <<abstract>>
        #String userId
        #String name
        +login() void
    }

    class Reader {
        -int borrowedCount
        +borrowResource(Resource r) BorrowRecord
        +returnResource(BorrowRecord rec) void
    }

    class Librarian {
        -String employeeId
        +addResource(Resource r) void
        +removeResource(Resource r) void
    }

    class Resource {
        <<abstract>>
        #String resourceId
        #String title
        #int maxConcurrentUsers
        #int currentUsers
        +checkAvailability() boolean
        +access()* void
    }

    class EBook {
        -double fileSizeMB
        +download() void
        +stream() void
        +access() void
    }

    class LearningVideo {
        -int durationMinutes
        +stream() void
        +access() void
    }

    class PdfDocument {
        -int pageCount
        +download() void
        +stream() void
        +access() void
    }

    class BorrowRecord {
        -String recordId
        -LocalDate borrowDate
        -LocalDate returnDate
        +markReturned() void
    }

    class LibrarySystem {
        -List~User~ users
        -List~Resource~ resources
        -List~BorrowRecord~ records
    }

    User <|-- Reader
    User <|-- Librarian

    Resource <|-- EBook
    Resource <|-- LearningVideo
    Resource <|-- PdfDocument

    Downloadable <|.. EBook
    Streamable <|.. EBook
    Streamable <|.. LearningVideo
    Downloadable <|.. PdfDocument
    Streamable <|.. PdfDocument

    Reader "1" --> "0..*" BorrowRecord : creates
    BorrowRecord "0..*" --> "1" Resource : refers to

    LibrarySystem o-- User
    LibrarySystem o-- Resource
    LibrarySystem o-- BorrowRecord
```

```mermaid
classDiagram
    class Singleton {
        -Singleton instance$
        -Singleton()
        +getInstance()$ Singleton
    }
    Singleton --> "1" Singleton : creates
```
```mermaid
classDiagram
    class Product {
        <<interface>>
        +doStuff() void
    }
    class ConcreteProduct {
        +doStuff() void
    }
    class Creator {
        <<abstract>>
        +factoryMethod()* Product
        +someOperation() void
    }
    class ConcreteCreator {
        +factoryMethod() Product
    }
    Product <|.. ConcreteProduct
    Creator <|-- ConcreteCreator
    ConcreteCreator ..> ConcreteProduct : creates
```
```mermaid
classDiagram
    class Context {
        -Strategy strategy
        +setStrategy(Strategy s) void
        +doWork() void
    }
    class Strategy {
        <<interface>>
        +execute() void
    }
    class ConcreteStrategyA {
        +execute() void
    }
    class ConcreteStrategyB {
        +execute() void
    }
    Context o--> Strategy
    Strategy <|.. ConcreteStrategyA
    Strategy <|.. ConcreteStrategyB
```
```mermaid
classDiagram
    class Component {
        <<interface>>
        +operation() void
    }
    class ConcreteComponent {
        +operation() void
    }
    class Decorator {
        <<abstract>>
        -Component wrappee
        +Decorator(Component c)
        +operation() void
    }
    class ConcreteDecorator {
        +operation() void
        +extraBehavior() void
    }
    Component <|.. ConcreteComponent
    Component <|.. Decorator
    Decorator o--> Component
    Decorator <|-- ConcreteDecorator
```
```mermaid
classDiagram
    class Subject {
        -List~Observer~ observers
        +attach(Observer o) void
        +detach(Observer o) void
        +notifyObservers() void
    }
    class Observer {
        <<interface>>
        +update() void
    }
    class ConcreteSubject {
        -String state
        +getState() String
        +setState(String s) void
    }
    class ConcreteObserver {
        -ConcreteSubject subject
        +update() void
    }
    Subject "1" --> "0..*" Observer : notifies
    Subject <|-- ConcreteSubject
    Observer <|.. ConcreteObserver
    ConcreteObserver --> ConcreteSubject
```
```mermaid
classDiagram
    class Client
    class Target {
        <<interface>>
        +request() void
    }
    class Adaptee {
        +specificRequest() void
    }
    class Adapter {
        -Adaptee adaptee
        +request() void
    }
    Client --> Target
    Target <|.. Adapter
    Adapter --> Adaptee
```

