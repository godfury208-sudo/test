flowchart TB
    subgraph ClientLayer ["Module: client (JavaFX MVC + Gateway)"]
        Views["FXML Views + Controllers<br/>(Login, Register, AuctionList, Detail,<br/>LiveBidding, SellerProduct, MainLayout)"]
        CServices["Client Services<br/>(AuthService, AuctionClientService,<br/>SellerProductService)"]
        Gateways["Gateway Interfaces<br/>(IAuthClientGateway, IAuctionClientGateway)"]
        SocketGW["SocketAuthGateway<br/>SocketAuctionGateway"]
        MockGW["MockAuthGateway<br/>MockAuctionGateway"]
        Conn["SocketClientConnection<br/>(sendLock + readerThread + CompletableFuture)"]
        Mapper["ClientModelMapper"]

        Views --> CServices
        Views -.->|Subscribe / Listen events| Gateways
        CServices --> Gateways
        SocketGW ..|> Gateways
        MockGW ..|> Gateways
        SocketGW --> Conn
        SocketGW --> Mapper
    end

    subgraph SharedLayer ["Module: shared (Serializable)"]
        Protocol["Request / Response"]
        Domain["Entity, User, Item, Auction,<br/>BidTransaction (+ Bid)"]
    end

    subgraph ServerLayer ["Module: server (Multi-threaded TCP Server)"]
        Server["AuctionServer<br/>(ServerSocket :8080, FixedThreadPool 20)"]
        Handler["ClientHandler (Runnable)<br/>+ commandMap (12 action)"]
        Cmds["11 *Command classes<br/>(Command Pattern)"]
        Manager["ClientManager (Singleton)<br/>(AuctionEventPublisher / Observer)"]
        SServices["ItemService & AuctionScheduler<br/>(+ BidService độc lập)"]
        DAOs["4 *DAO Interfaces<br/>+ 4 File*DAOImpl (RAM Cache + synchronized)"]

        Server -->|spawn| Handler
        Handler --> Cmds
        Handler --> Manager
        Cmds --> SServices
        Cmds --> DAOs
        Cmds --> Manager
        SServices --> DAOs
        Server -->|onFinishCallback| SServices
        Server -->|onAuctionFinished| Manager
    end

    subgraph Storage ["Lưu trữ tệp nhị phân"]
        Files[("data/*.dat<br/>items, auctions, users, bids")]
    end

    Conn <-->|"TCP Socket<br/>ObjectInputStream / ObjectOutputStream<br/>(Request / Response / EVENT)"| Handler
    Manager -.->|"Push EVENT: BID_UPDATED,<br/>TIME_EXTENDED, AUCTION_FINISHED"| Conn
    DAOs <-->|Object Serialization| Files
    Conn -.-> Protocol
    Handler -.-> Protocol
    DAOs -.-> Domain
