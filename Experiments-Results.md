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
