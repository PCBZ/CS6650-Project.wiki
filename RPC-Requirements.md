## Social Graph

Based on your feedback, here's the updated documentation without error messages:

---

## **GetFollowerCount()**

### **Overview**
Retrieves the total number of followers for a specified user. This count represents how many other users are following the given user.

### **Endpoint**
`POST /social-graph/getFollowerCount`

### **Request Schema**
```protobuf
message GetFollowerCountRequest {
  int64 user_id = 1;           // Required: ID of the user to get follower count for
}
```

### **Response Schema**
```protobuf
message GetFollowerCountResponse {
  int64 user_id = 1;           // The user ID from the request
  int32 follower_count = 2;    // Total number of followers
}
```

---

## **GetFollowingCount()**

### **Overview**
Retrieves the total number of users that a specified user is following. This count represents how many other users the given user has chosen to follow.

### **Endpoint**
`POST /social-graph/getFollowingCount`

### **Request Schema**
```protobuf
message GetFollowingCountRequest {
  int64 user_id = 1;           // Required: ID of the user to get following count for
}
```

### **Response Schema**
```protobuf
message GetFollowingCountResponse {
  int64 user_id = 1;           // The user ID from the request
  int32 following_count = 2;   // Total number of users being followed
}
```

---

### **Implementation Notes**
- Both methods currently return placeholder value `0` in main.go (lines 351-360)
- These functions need to be replaced with actual RPC calls to the follower/social-graph service
- The functions are called in `getUsersHandler()` to populate the `FollowerCount` and `FollowingCount` fields for each user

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
