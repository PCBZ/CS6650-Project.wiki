## Post Inconsistency
### Data Environment Settings 1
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

### Data Environment Settings 2
Tests 200 users sending 200 posts in total concurrently to simulate real following behaviour, 50 were sending by regular users (push) and 150 were sending by celebrity users (pull) and right after the completion using timeline service to retrieve the feed content under hybrid strategy respectively
### Missing Rate
| algorithms   |     Pull     |      Push     | 
---------------|--------------|---------------|
| missing rate |    8.89%     |       60%     |      

### Missing Content
1. Celebrity (Pull)
<img width="688" height="178" alt="image" src="https://github.com/user-attachments/assets/804c96b0-e0ed-4018-b3b1-5174efea42be" />

2. Regular (Push)
<img width="746" height="208" alt="image" src="https://github.com/user-attachments/assets/c5f5b4a6-0b9d-43e6-a554-84d8a5b01656" />

### Insights
<p>When using Pull-based model, Pull mode calls PostRepository.GetPostByUserID(), which is basically a DynamoDB query on the user_id-index GSI to fetch all the posts. DynamoDB only guarantees eventual consistency on GSIs, so right after 2000 concurrent writes there’s a propagation lag before those items become visible on the GSI. We also noticed there are some jump in the order of the missing posts when retrieve the timeline, thats also prove that we’re merging whatever the index happened to return at that moment, not because the posts are not saved in the database</p>
<p>While using Push-based model, the Fan-out runs asynchronously through SNS/SQS, so the test hits /api/timeline before the background writes finish. When we’re creating thousands of posts at high concurrency, those goroutines queue up and SQS/Dynamo writes can take seconds. The test immediately checks the timeline window and sees only older entries, so every new content is reported missing.</p>
<p>This pattern is also confirmed in Setting 2, where we tested with 50 regular-user posts (processed via the push strategy under the hybrid mode) and 150 celebrity-user posts (processed via the pull strategy) that simulated the real life cases. The celebrity posts exhibited a significantly lower missing rate. This suggests that the queueing behavior introduces additional delay before posts can be retrieved by the timeline service, resulting in higher latency and more opportunities for missing posts.</p>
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

<img width="1200" height="800" alt="Figure_1" src="https://github.com/user-attachments/assets/473e7b91-7239-4421-a232-557664d1a627" />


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
<img width="4170" height="1600" alt="autoscaling_behavior" src="https://github.com/user-attachments/assets/6fe57207-5cf4-410b-8eee-9115c459a81b" />


<img width="4172" height="550" alt="failure_rate_comparison" src="https://github.com/user-attachments/assets/b2aaba27-f48f-4db9-b643-f1ee20cb5faa" />

<img width="3980" height="1050" alt="hybrid_complete_analysis" src="https://github.com/user-attachments/assets/475cd43c-00a7-4193-9551-b7521631c0f5" />

<img width="3980" height="1050" alt="pull_complete_analysis" src="https://github.com/user-attachments/assets/42959fdc-7340-43f9-9b1b-74d29890e5bd" />

<img width="3934" height="1050" alt="push_complete_analysis" src="https://github.com/user-attachments/assets/3ed1405a-3a34-4f79-a2af-8e101321b053" />


<img width="4772" height="790" alt="response_time_comparison" src="https://github.com/user-attachments/assets/3d634120-dd87-4f30-bca4-1b852f4afe00" />


<img width="4171" height="890" alt="rps_comparison" src="https://github.com/user-attachments/assets/228c39a6-387d-4014-8cca-5bcfa3c29514" />

<img width="3780" height="700" alt="summary_table" src="https://github.com/user-attachments/assets/6028303a-80bd-4da1-af87-fb6e9fe36223" />

<img width="4171" height="600" alt="throughput_bar_comparison" src="https://github.com/user-attachments/assets/ff3f751b-2c03-41c3-96c9-d08972c0fd33" />

