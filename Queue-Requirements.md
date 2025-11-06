## Timeline Service
### SNS Message Structure
#### Topic Name: timeline-feed-posts-topic
```
{
  "event_type": "FeedWrite",
  "post_id": 98342,
  "author_id": 118,                           // author of the post
  "target_user_ids": [2001, 2002, 2003, 2004],// the follower lists receive the post (default: 10000)
  "content": "Weekend meetup highlights!",    // content of the post
  "timestamp": 1730754800000,
}
```