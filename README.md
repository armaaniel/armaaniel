### Hi, I'm Armaan

I build full-stack apps and measure how they hold up in production. Recently I:

- [Nearly quadrupled API throughput](https://steakneggs.app/datacat/load/http) (80 → 308 req/s) on the same 0.25vCPU task
- [Autoscaled to 1,500 req/s in 6 minutes](https://steakneggs.app/datacat/load/autoscale), from 1 task to 12
- [Zero lost updates under 50 simultaneous orders](https://steakneggs.app/datacat/load/concurrency) on one account
- [Every deploy checked in production](https://steakneggs.app/datacat/deploys) by the canary, about 5 minutes after the push
- Caught a silent market data outage: every request returned 200, but the canary saw the data was empty

**Stack:** Ruby, Rails, TypeScript, React, React Native, GraphQL, PostgreSQL, Redis, AWS, Docker, Terraform, k6

[Resume (PDF)](https://github.com/armaaniel/resume/blob/main/Armaan_Manchanda_Resume.pdf) · ishmaan@hotmail.com
