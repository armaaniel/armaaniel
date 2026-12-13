### Hi, I'm Armaan

I build full-stack apps and measure how they hold up in production. For my [paper-trading app](https://steakneggs.app) I:

- [Reduced stock price ingestion lag by 99%](https://steakneggs.app/datacat/ingester) (41s → ~600ms) at market close
- [Nearly quadrupled API throughput](https://steakneggs.app/datacat/load/http) (80 → 308 req/s) on the same 0.25vCPU task
- [Autoscaled to 1,500 req/s in 6 minutes](https://steakneggs.app/datacat/load/autoscale), from 1 task to 12
- [Verified zero lost updates under 50 simultaneous orders](https://steakneggs.app/datacat/load/concurrency) on one account
- [Kept prices streaming through 100% of market hours](https://steakneggs.app/datacat/ingester) and [app uptime at 100%](https://steakneggs.app/datacat#uptime) across 34 deploys in 30 days

**Stack:** Ruby, Rails, TypeScript, React, React Native, GraphQL, PostgreSQL, Redis, AWS, Docker, Terraform, k6

[Resume (PDF)](https://github.com/armaaniel/resume/blob/main/Armaan_Manchanda_Resume.pdf) · ishmaan@hotmail.com
