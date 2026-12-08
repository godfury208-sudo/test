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
