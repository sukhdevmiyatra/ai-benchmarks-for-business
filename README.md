# A Curated List of AI Benchmarks for Business

Benchmarks that test AI models and agents on real business work, with links to each leaderboard, paper and code.

_Last updated: December 2026 · Maintained by the [Business Bench](https://businessbench.org) team at ERP.AI_

## Which benchmark should you check?

| If you want to know... | Start with |
| --- | --- |
| Which model does everyday business tasks best, and at what cost | [Business Bench](https://businessbench.org) |
| Which model is most accurate at accounting work | [Business Bench](https://businessbench.org), [Accounting AI Benchmark](https://www.dualentry.com/benchmark), [AccountingBench](https://accounting.penrose.com/), [APEX-Accounting](https://arxiv.org/abs/2607.27189) |
| How models handle professional work across many jobs | [GDPval](https://evals.openai.com/gdpval/leaderboard), [APEX](https://www.mercor.com/apex) |
| Whether an agent can work inside an ERP system | [ERP-Bench](https://huggingface.co/datasets/agentic1/erp-bench) |
| Whether an agent can run customer service or CRM work | [τ-bench](https://taubench.com), [CRMArena-Pro](https://www.salesforce.com/blog/crmarena-pro/) |
| How models do with payroll and employment rules | [HRmark and Paymark](https://remote.com/blog/benchmarking-global-hr-and-payroll) |
| How models do with spreadsheets | [SpreadsheetBench](https://spreadsheetbench.github.io), [SpreadsheetBench 2](https://github.com/RUCKBReasoning/SpreadsheetBench-2) |

## Everyday business work across departments

| Benchmark | What it tests | Made by | Code or data |
| --- | --- | --- | --- |
| [Business Bench](https://businessbench.org) | Everyday tasks in accounting, sales, HR, inventory and procurement, graded by automatic checks, with cost and speed per model. | ERP.AI | [GitHub](https://github.com/erphq/business-bench) |
| [APEX](https://www.mercor.com/apex) | Work written and graded by professionals in investment banking, consulting and law. APEX-Agents tests long tasks across several apps. | Mercor | [GitHub](https://github.com/Mercor-Intelligence/archipelago) |
| [EnterpriseBench](https://ast-fri.github.io/EnterpriseBench) | Agents working in a simulated company across software engineering, HR, finance and other teams, with access controls on data. | Fujitsu Research | [GitHub](https://github.com/ast-fri/EnterpriseBench) |
| [GDPval](https://evals.openai.com/gdpval/leaderboard) | Real work products from 44 occupations in the 9 sectors that add most to US GDP, compared with the work of experienced professionals. | OpenAI | [Paper](https://arxiv.org/abs/2510.04374) |
| [Spring Prompt](https://springprompt.com/leaderboard) | Everyday business deliverables such as product listings, slide decks, survey analysis and ad budgets. | Spring Prompt | |
| [TheAgentCompany](https://the-agent-company.com) | Agents in a simulated software company doing engineering, HR, admin, project management and finance tasks, with partial credit per checkpoint. | Carnegie Mellon University and collaborators | [GitHub](https://github.com/TheAgentCompany/TheAgentCompany) |
| [Zapier Benchmarks](https://zapier.com/benchmarks) | Business automation tasks across sales, marketing, operations, support, finance and HR. | Zapier | |

## Accounting, bookkeeping and finance

Benchmarks for bookkeeping, month-end close, financial analysis and tax.

| Benchmark | What it tests | Made by | Code or data |
| --- | --- | --- | --- |
| [Accounting AI Benchmark](https://www.dualentry.com/benchmark) | Accounting workflow tasks such as transaction classification, journal entries, payables and receivables, graded deterministically. | DualEntry | |
| [AccountingBench](https://accounting.penrose.com/) | Closing the books month by month for a real SaaS company over a year, where early mistakes carry into later months. | Penrose | |
| [Aiera Leaderboard](https://huggingface.co/spaces/Aiera/aiera-finance-leaderboard) | Financial text tasks such as speaker identification, summarization, calculation questions and sentiment tagging. | Aiera | |
| [APEX-Accounting](https://arxiv.org/abs/2607.27189) | Agents doing close tasks inside a simulated company's accounting system and files, graded with rubrics written by accountants. | Mercor and Ramp | |
| [BizFinBench](https://github.com/HiThink-Research/BizFinBench) | Financial tasks grounded in real business scenarios, covering reasoning, prediction and knowledge questions. | HiThink Research | [GitHub](https://github.com/HiThink-Research/BizFinBench) |
| [BookSQL](https://huggingface.co/spaces/Exploration-Lab/BookSQL-Leaderboard) | Turning accounting questions into SQL over a large bookkeeping database. | Exploration Lab | |
| [Finance & Accounting Index](https://artificialanalysis.ai/indexes/finance-and-accounting) | A weighted index of evaluations covering finance knowledge, agentic knowledge work, reasoning, tool use and long documents, with cost and time per task. | Artificial Analysis | |
| [FinanceBench](https://github.com/patronus-ai/financebench) | Answering questions about public companies from their SEC filings, with evidence for each answer. | Patronus AI | [GitHub](https://github.com/patronus-ai/financebench) |
| [FinBen](https://github.com/The-FinAI/PIXIU) | A broad open financial benchmark covering extraction, text analysis, question answering, risk management, forecasting and decision-making. | The Fin AI | [GitHub](https://github.com/The-FinAI/PIXIU) |
| [Vals AI](https://www.vals.ai) | Industry benchmarks on private data, including Finance Agent (research using SEC filings), CorpFin (questions over long credit agreements) and TaxEval. | Vals AI | |

## HR and payroll

Benchmarks for employment rules, payroll and recruiting.

| Benchmark | What it tests | Made by | Code or data |
| --- | --- | --- | --- |
| [HRmark and Paymark](https://remote.com/blog/benchmarking-global-hr-and-payroll) | HRmark tests HR and employment questions that depend on local law. Paymark tests payroll calculations, where a payslip only passes if every total matches. | Remote | |
| [JobResQA](https://arxiv.org/abs/2601.23183) | Reading comprehension on résumés and job descriptions in several languages. | Avature | [GitHub](https://github.com/Avature/jobresqa-benchmark) |

## Sales, CRM and customer service

Benchmarks for agents that talk to customers or work in CRM systems.

| Benchmark | What it tests | Made by | Code or data |
| --- | --- | --- | --- |
| [BizAgentBench (BizBench)](https://arxiv.org/abs/2610.20424) | Multi-turn tasks based on a payments company's real procedures, checking that every step follows policy, not only the final result. | Peking University and Ant International | |
| [CRMArena-Pro](https://www.salesforce.com/blog/crmarena-pro/) | Agents in a sandbox Salesforce org doing sales, service and configure-price-quote tasks for B2B and B2C, including confidentiality checks. | Salesforce AI Research | [Paper](https://arxiv.org/abs/2505.18878) |
| [LLM Leaderboard for CRM](https://huggingface.co/spaces/Salesforce/crm_llm_leaderboard) | How well models handle CRM use cases in sales and service. | Salesforce | |
| [τ-bench](https://taubench.com) | Customer service agents talking to a simulated user while following policy and using tools, in retail, airline, telecom and banking. | Sierra | [GitHub](https://github.com/sierra-research/tau2-bench) |
| [WorkArena](https://github.com/ServiceNow/WorkArena) | Web agents doing common knowledge-work tasks in the ServiceNow platform, such as forms, lists, catalogs and knowledge bases. | ServiceNow Research | [GitHub](https://github.com/ServiceNow/WorkArena) |

## ERP, procurement and supply chain

Benchmarks for agents that work inside ERP systems or manage supply.

| Benchmark | What it tests | Made by | Code or data |
| --- | --- | --- | --- |
| [ERP-Bench](https://huggingface.co/datasets/agentic1/erp-bench) | Long procurement, inventory, order and manufacturing tasks in an Odoo ERP system, checked against solver-certified best solutions. | See [paper](https://arxiv.org/abs/2605.26321) | [Dataset](https://huggingface.co/datasets/agentic1/erp-bench) |
| [SupChain-Bench](https://arxiv.org/abs/2602.07342) | Supply chain knowledge and long, tool-based workflows that follow standard operating procedures. | Guan, Liu and Cao (ACL 2026) | |

## Spreadsheets and office apps

Benchmarks for the files and apps most business work runs through.

| Benchmark | What it tests | Made by | Code or data |
| --- | --- | --- | --- |
| [OdysseyBench](https://arxiv.org/abs/2508.09124) | Long office workflows across Word, Excel, PDF, email and calendar that depend on earlier context. | University of Edinburgh and Microsoft | [GitHub](https://github.com/microsoft/OdysseyBench) |
| [OfficeBench](https://arxiv.org/abs/2407.19056) | Office tasks that need planning across one, two or three apps in a simulated office. | UC San Diego, UCLA and Allen Institute for AI | [GitHub](https://github.com/zlwang-cs/OfficeBench) |
| [SpreadsheetBench](https://spreadsheetbench.github.io) | Real spreadsheet questions from online forums, graded on the resulting cells. | Renmin University of China, Tsinghua University and Zhipu AI | [GitHub](https://github.com/RUCKBReasoning/SpreadsheetBench) |
| [SpreadsheetBench 2](https://github.com/RUCKBReasoning/SpreadsheetBench-2) | End-to-end business spreadsheet workflows, from analysis to editing. | Renmin University of China | [GitHub](https://github.com/RUCKBReasoning/SpreadsheetBench-2) |

## Running a business

Simulations where an agent runs a business and is scored on the outcome.

| Benchmark | What it tests | Made by | Code or data |
| --- | --- | --- | --- |
| [MerchantBench](https://air.1688.com/kapp/next1688/merchantbench/) | Running a simulated e-commerce store for a year: sourcing, listings, pricing and cash flow, scored on final net assets. | Alibaba 1688 | |
| [RetailBench](https://arxiv.org/abs/2606.15862) | Running retail operations over a long period with tools, scored on net worth and sales against an ideal policy. | See paper | |
| [SMB Bench](https://oroagents.com/benchmarks/smb-bench) | Running the buying desk of a simulated produce wholesaler for a quarter, scored on profit. | Oro Agents | |
| [Vending Bench 2](https://andonlabs.com/evals/vending-bench-2) | Running a simulated vending machine business for a year, scored on the final bank balance. | Andon Labs | |

## Adding a benchmark

Open a pull request. An entry should test AI models or agents on business work, have a public leaderboard, paper or code, and be actively maintained or clearly dated. Keep tables alphabetical (Business Bench, the maintainers' own benchmark, stays first in its table) and describe each benchmark in one sentence, without scores.

## License and reuse

[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)
