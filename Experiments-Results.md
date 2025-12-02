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
<img width="1200" height="500" alt="strategy_tradeoffs" src="https://github.com/user-attachments/assets/48091769-5dd3-458c-8014-521eb271ad80" />

