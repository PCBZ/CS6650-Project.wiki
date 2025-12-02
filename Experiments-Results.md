## Post Inconsistency
### Data Environment Settings
Tests 200 users sending 2000 posts in total concurrently and right after the completion using timeline service to retrieve the feed content under post and pull strategy respectively
### Missing Rate
| algorithms   |     Pull     |      Push     | 
---------------|--------------|---------------|
| missing rate |     38%      |      100%     |      

### Missing Content
1. Pull
<img width="664" height="730" alt="image" src="https://github.com/user-attachments/assets/cb872e7d-c339-4eaa-a59f-24346ea0a288" />

2. Push
<img width="472" height="1304" alt="image" src="https://github.com/user-attachments/assets/e4bd8306-e6a5-4b54-89ba-5a55e66eec02" />

### Insights
<p>When using Pull-based model, Pull mode calls PostRepository.GetPostByUserID(), which is basically a DynamoDB query on the user_id-index GSI to fetch all the posts. DynamoDB only guarantees eventual consistency on GSIs, so right after 2000 concurrent writes there’s a propagation lag before those items become visible on the GSI. We also noticed there are some jump in the order of the missing posts when retrieve the timeline, thats also prove that we’re merging whatever the index happened to return at that moment, not because the posts are not saved in the database</p>
<p>While using Push-based model, the Fan-out runs asynchronously through SNS/SQS, so the test hits /api/timeline before the background writes finish. When we’re creating thousands of posts at high concurrency, those goroutines queue up and SQS/Dynamo writes can take seconds. The test immediately checks the timeline window and sees only older entries, so every new content is reported missing.</p>
<p>To sum up, the pull strategy supports more real-time retrieval because data is written to the database immediately. In contrast, the push strategy may introduce additional latency, as it relies on asynchronous processing and can involve queued updates.</p>

## Timeline Retrievel Time
### Data Environment Settings
1. Tests 3 different users timeline get API response time: 10 following, 100 following, and 1600 following. Each following user has 10 posts.
2. Hybrid follower count threshold: 20000
### Response time
| algorithms | 10 following | 100 following | 1600 following |
-------------|--------------|---------------|----------------|
|    push    |     45ms     |      43ms     |      48ms      |
|    pull    |     50ms     |     200ms     |     3200ms     |
|   hybrid   |     52ms     |     130ms     |     2200ms     |     

<img width="1200" height="800" alt="Fan-Out_Comparison" src="https://github.com/user-attachments/assets/5fc603ca-53ad-4650-9271-333d5eb177ce" />


## Database Storage
### Data Environment Settings

**User Base**: 5,000 users  
**Test Scenarios**: Push, Pull, and Hybrid fan-out strategies  
**Database**: Amazon DynamoDB  

---

## Storage Metrics by Strategy

| Strategy | Post Items | Post Storage (MB) | Timeline Items | Timeline Storage (MB) | Total Storage (MB) |
|----------|------------|-------------------|----------------|----------------------|-------------------|
| Push     | 0          | 0.00              | 3,686,351      | 812.71               | 812.71            |
| Pull     | 46,317     | 6.21              | 0              | 0.00                 | 6.21              |
| Hybrid   | 1,303      | 0.18              | 3,477,569      | 760.96               | 761.14            |

## Storage Cost Metrics by Strategy

| Strategy | Post Cost ($/mo) | Timeline Cost ($/mo) | Total Cost ($/mo) | Annual Cost ($) |
|----------|------------------|----------------------|-------------------|-----------------|
| Push     | $0.0000          | $0.1984              | $0.1984           | $2.38           |
| Pull     | $0.0015          | $0.0000              | $0.0015           | $0.02           |
| Hybrid   | $0.0001          | $0.1858              | $0.1859           | $2.23           |

## Average Item Size

| Strategy | Post Avg (bytes) | Timeline Avg (bytes) |
|----------|------------------|----------------------|
| Push     | 0                | 231.17               |
| Pull     | 140.69           | 0                    |
| Hybrid   | 141.00           | 229.45               |

## Storage Efficiency per User (5K users)

| Metric                    | Push    | Pull    | Hybrid  |
|---------------------------|---------|---------|---------|
| MB per user               | 0.163   | 0.001   | 0.152   |
| Timeline items per user   | 737.27  | 0       | 695.51  |
| Post items per user       | 0       | 9.26    | 0.26    |
<img width="1200" height="800" alt="strategy_comparison" src="https://github.com/user-attachments/assets/8e520943-a23b-455b-8596-ee3106277410" />
<img width="1200" height="450" alt="strategy_tradeoffs" src="https://github.com/user-attachments/assets/48091769-5dd3-458c-8014-521eb271ad80" />

## Throughput, AutoScale test
<img width="4170" height="5369" alt="autoscaling_behavior" src="https://github.com/user-attachments/assets/cd671415-cb88-4926-bac3-1213b8476684" />

<img width="4172" height="1769" alt="failure_rate_comparison" src="https://github.com/user-attachments/assets/861d69e9-55ab-46f6-a8fc-d801fe8552fc" />

<img width="4171" height="2966" alt="rps_comparison" src="https://github.com/user-attachments/assets/1ef101c0-972a-409e-8dbd-561aceb5d238" />

<img width="3980" height="3368" alt="pull_complete_analysis" src="https://github.com/user-attachments/assets/c51a12cf-850f-41e3-99e0-986602314e39" />

<img width="3934" height="3368" alt="push_complete_analysis" src="https://github.com/user-attachments/assets/2ca406cf-8529-4cf3-84d8-45ba7f70d958" />

<img width="4772" height="2966" alt="response_time_comparison" src="https://github.com/user-attachments/assets/0ef5ae55-c423-4e4e-becc-8fe7693cec64" />

<img width="4171" height="2966" alt="rps_comparison" src="https://github.com/user-attachments/assets/e4f90def-ca07-4d1f-9122-7f51a95716f9" />

<img width="3780" height="2040" alt="summary_table" src="https://github.com/user-attachments/assets/7e1b66e3-e6c5-4ea9-970c-a42c398b099e" />

<img width="4171" height="1767" alt="throughput_bar_comparison" src="https://github.com/user-attachments/assets/99441550-6b9c-442f-b53d-cba0f47f6d66" />
