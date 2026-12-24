# Yash Patel

[Portfolio](https://www.yashpatel.me/) · [LinkedIn](https://linkedin.com/in/yashpatel2006) · [Resume (PDF)](https://www.yashpatel.me/uploads/Yash_Patel_Resume.pdf)

## Selected projects

### [Zuuke](https://zuuke.shop) · TypeScript, Next.js, Supabase

I co-founded Zuuke to help people choose compatible PC parts within their budget. I built the backend for accounts and saved builds. I also integrated Stripe subscriptions and added compatibility checks to AI recommendations.

[Try the PC builder](https://zuuke.shop) · [View the code](https://github.com/Zuuke-AI/Zuuke-AI)

### [OrderRift](https://github.com/Spartan2516/OrderRift) · Python

I built a simulator that tests AI agents by changing the order of their tool calls. In one example, **3 of 6** valid sequences emailed a stale invoice. Requiring the update to finish before sending left three valid sequences. All sent the correct amount.

[Watch the demo](https://github.com/Spartan2516/OrderRift/blob/main/docs/images/demo.gif) · [See the benchmark results](https://github.com/Spartan2516/OrderRift/blob/main/benchmarks/RESULTS.md)

### [SeatLatch](https://github.com/Spartan2516/SeatLatch) · Java, Spring Boot, PostgreSQL

In a test across two servers, 100 students competed for the last seat in a class. With row locking and retry protection, my API double-booked the seat in **0 of 30 rounds**, down from **29 of 30**. Median latency rose from 7.9 to 19.2 ms.

[Replay the race](https://spartan2516.github.io/SeatLatch/) · [Read the design notes](https://github.com/Spartan2516/SeatLatch/blob/main/docs/DESIGN.md)

### [Temvian](https://github.com/Spartan2516/Temvian) · Python, DuckDB, SQL

Temvian finds training data that gives a model a peek into the future. In a demo with 12,000 synthetic shipments, a delay model scored **0.92 ROC AUC** offline. With only the information available at prediction time, it scored **0.67**.

[Explore the audit report](https://spartan2516.github.io/Temvian/demo/) · [Compare the models](https://github.com/Spartan2516/Temvian#what-it-costs-a-model)

## More projects

- **[Heliovyn](https://github.com/Spartan2516/heliovyn)** shows where direct sunlight falls in a room through the day and year, then finds the best place for a desk or plant. Its sun positions stay within 0.01° of a reference algorithm at 1,200 test points. [Try it with an example room](https://spartan2516.github.io/heliovyn/).
- **[SrcFold](https://github.com/Spartan2516/SrcFold)** ranks files for coding assistants using BM25 and imports. Across [40 commits in eight repositories](https://github.com/Spartan2516/SrcFold/blob/main/benchmarks/HELDOUT.md), its top five results covered 59% of changed files on average, up from 44.7% for keyword counting.
- **[Tivorla](https://github.com/Spartan2516/tivorla)** turns a photo of a remote or appliance into an offline guide that highlights one button at a time. [Try an example](https://spartan2516.github.io/tivorla/).
- **[QuarryCode](https://github.com/Spartan2516/quarrycode)** answers questions about GitHub repositories with citations to specific lines of code. [See how retrieval works](https://github.com/Spartan2516/quarrycode/blob/main/backend/app/services/retrieval.py).
