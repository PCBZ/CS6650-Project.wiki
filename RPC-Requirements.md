## Social Graph

### GetFollowing()
#### Overview
Retrieves the list of users that a specified user follows, with optional filtering by minimum follower count and result limiting.
#### Endpoint
```
POST /social-graph/getFollowing
```
#### Request Schema
```protobuf
message GetFollowingRequest {
  int64 user_id = 1;           // Required: ID of the user whose following list to retrieve
  int32 min_followers = 2;     // Optional: Minimum follower count filter (default: 0)
  int32 limit = 3;             // Optional: Maximum number of users to return (default: 1000)
}
```
#### Response Schema
```protobuf
message GetFollowingResponse {
  repeated int64 user_ids = 1;     // List of user IDs that the user follows
  int32 total_count = 2;           // Total count before limit applied
  bool has_more = 3;               // Whether there are more results available
  string error_message = 4;        // Error message if request failed
}
```
### GetFollowers()
##### Overview
Retrieves the list of users who follow a specified user, used for fan-out operations when a post is created.
#### Endpoint
```
POST /social-graph/getFollowers
```
#### Request Schema
```protobuf
message GetFollowersRequest {
  int64 user_id = 1;           // Required: ID of the user whose followers to retrieve
  int32 limit = 2;             // Optional: Maximum number of followers to return (default: 1000)
  int32 offset = 3;            // Optional: Pagination offset (default: 0)
}
```
#### Response Schema
```protobuf
message GetFollowersResponse {
  repeated int64 user_ids = 1;     // List of follower user IDs
  int32 total_count = 2;           // Total follower count before pagination
  bool has_more = 3;               // Whether there are more results available
  string error_message = 4;        // Error message if request failed
}
```

## Post Service

### BatchGetPosts()
#### Overview
Efficiently retrieves recent posts from multiple users in a single batch request, optimized for timeline generation.

#### Endpoint
```
POST /post-service/batchGetPosts
```

#### Request Schema
```Protobuf
message BatchGetPostsRequest {
  repeated int64 user_ids = 1;     // Required: List of user IDs whose posts to retrieve
  int32 limit = 2;                 // Optional: Maximum posts per user (default: 50)
}
```

#### Response Schema
```Protobuf
message BatchGetPostsResponse {
  map<int64, repeated Post> user_posts = 1;
  string error_message = 2;
}

message Post {
  int64 post_id = 1;
  int64 user_id = 2;
  string content = 3;
  int64 timestamp = 4;
}
```
## Timeline Service

### BatchWriteFeedPosts()
#### Overview
Optimized batch write operation for high-throughput fan-out, processing multiple posts or large follower lists efficiently.

#### Endpoint
```
POST /timeline-service/batchWriteFeedPosts
```
#### Request Schema
```protobuf
message BatchWriteFeedPostsRequest {
  repeated FeedWrite writes = 1;   // Required: Batch of write operations
  bool async_mode = 2;             // Optional: Enable fire-and-forget mode (default: false)
}

message FeedWrite {
  int64 post_id = 1;               
  int64 author_id = 2;                 // author of the post
  repeated int64 target_user_ids = 3;  // the user receive the post
  string content = 4;                  // content of the post
  int64 timestamp = 5;
}
```

#### Response Schema
```protobuf
message BatchWriteFeedPostsResponse {
  int32 total_success = 1;         // Total successful writes across all batches
  int32 total_failed = 2;          // Total failed writes
  map<int64, int32> success_by_post = 3;  // Success count per post_id
  string error_message = 4;        // Error message if request failed
}
```
