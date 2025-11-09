System Architecture
======================
```mermaid
graph TB
    Users[👤 Users] --> ALB[Application Load Balancer]
    
    ALB --> AGW[API Gateway Service<br/>ECS Fargate<br/>Request Router]
    

    subgraph "Microservices Layer"
        AGW --> US[User Service<br/>ECS Fargate]
        AGW --> SGS[Social Graph Service<br/>ECS Fargate] 
        AGW --> PS[Post Service<br/>ECS Fargate]
        AGW --> TS[Timeline Service<br/>ECS Fargate]
    end
    
    subgraph "Data Layer"
        US --> RDS[(RDS PostgreSQL<br/>User Profiles<br/>Authentication)]
        SGS --> Neptune[(Neptune Graph DB<br/>Social Relationships<br/>Follow/Following)]
        PS --> DDB1[(DynamoDB<br/>Posts Storage)]
        TS --> DDB2[(DynamoDB<br/>Timeline Cache)]
    end
    
    subgraph "Message Queue Layer"
        PS --> SNS[SNS Topic<br/>Post Created Events]
        SNS --> SQS[SQS Queue<br/>Timeline Updates]
        SQS --> TS
    end
```

Push Model Data Flow
=========================
```mermaid
sequenceDiagram
    participant U as User
    participant PS as Post Service
    participant SNS as SNS Topic
    participant SQS as SQS Queue
    participant TS as Timeline Service
    participant TimelineDB as DynamoDB Timeline
    
    Note over U,TimelineDB: Post Creation Flow (Async)
    
    U->>PS: POST /posts
    PS->>U: 201 Created (immediate response)
    
    Note over PS,TimelineDB: Async Fan-out Process
    PS->>SNS: Publish post created event
    SNS->>SQS: Queue timeline update message
    SQS->>TS: Consume message (async)
    
    loop For each follower
        TS->>TimelineDB: Write post to follower's timeline
    end
    
    TimelineDB-->>TS: Timeline updates completed
    
    Note over U,TimelineDB: Timeline Retrieval Flow (Fast Read)
    
    U->>TS: GET /timeline/{user_id}
    TS->>TimelineDB: Query user's timeline table
    TimelineDB-->>TS: Return pre-computed timeline
    TS->>U: 200 OK with timeline data
```

Pull Model Data Flow
====================
```mermaid
sequenceDiagram
    participant U as User
    participant PS as Post Service
    participant TS as Timeline Service
    participant PostDB as DynamoDB Posts
    participant Social as Social Graph Service
    
    Note over U, Social: POST Creation (Fastest Response)
    U->>PS: POST /posts
    PS->>PostDB: Store post data only
    PostDB-->>PS: Post stored
    PS->>U: 201 Created ✅ (fastest response)
    
    Note over U, Social: Timeline Read (Slower - Real-time Aggregation)
    U->>TS: GET /timeline/{user_id}
    TS->> Social: Get users this user follows
    Social-->>TS: Return following list
    
    loop For each followed user
        TS->>PostDB: Get recent posts
        PostDB-->>TS: Return posts
    end
    
    TS->>TS: Merge & sort posts by timestamp
    TS->>U: 200 OK ⏳ (slower response)
```