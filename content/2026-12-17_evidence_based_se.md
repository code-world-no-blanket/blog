---
tags: education, teaching, ai
authors: dcbrown
---
# Integrating Evidence-Based Software Engineering in an Undergraduate SE Course

Software engineering in practice is based on widely held claims about how to best build software. However, a growing problem is that we don't actually know which of these practices are effective, and teams often adopt them based on folklore and hype rather than evidence [Enoiu2026]. Prior work suggests educational contexts are the best time to incorporate evidence-based software engineering for future developers [Wilson2024]. To support this, I incorporated **evidence-based software engineering** readings, a dedicated lecture, and hands-on activities in my [undergraduate software engineering course](https://github.com/CS3704-VT/Course) this semester. This effort, along with integrating the [Evidence-Based Software Engineering](https://open.umn.edu/opentextbooks/textbooks/evidence-based-software-engineering) open textbook (which will hopefully be covered in a follow-up post), was supported by a [Virginia's Academic Library Consortium](https://vivalib.org/viva/homepage) (VIVA) Open Adopt grant.

## Overview

For students who will soon be choosing tools, being measured on their own performance, and making development decisions in industry (often based on a manager's choice of the latest AI tool), I wanted students to be able to question these claims and gather evidence themselves. A brief [lecture](https://github.com/CS3704-VT/Course/blob/main/resources/lectures/Evidence-Based_SE.pdf) opened with a timeline of popular software development claims and a few examples of what happens when they meet reality, based on prior work. For instance, inspired by Netflix and Amazon, many small and mid-sized companies split their codebases into microservices, but lacked the team size and operational maturity to support them, leading to months of debugging complex CI/CD pipelines [Bharti2025]. Students also completed a quick stand-up meeting in class (what I did, what I'll do next, what is blocking me), before we discussed study results showing that, even though stand-ups are used by most agile teams, developers' opinions of them are split: junior developers were the most positive, and senior developers and members of large teams were the most negative [Stray2017]. From there, we highlighted the limited applicability of research to industry practice [Winters2024, Jones2020] and introduced **evidence-based software engineering**, which Kitchenham et al. adapted from evidence-based medicine as a systematic approach that combines the best available empirical evidence with domain expertise [Kitchenham2004].

The second half of the lecture focused on how we measure software development. We discussed common **software metrics** and the gap between what we think they measure and what they actually measure. For example, lines of code are often used as a proxy for productivity but really measure code volume, test coverage is used for quality but measures code execution, and AI acceptance rate is used to show AI productivity gains but ignores rework. This led to a discussion of Goodhart's Law: _"When a measure becomes a target, it ceases to be a good measure"_. Finally, we covered empirical measurement techniques used by researchers and engineering teams (benchmarks, mining software repositories, controlled experiments, case studies, surveys, interviews, and program analysis) and discussed the challenges of AI benchmarks using a widely cited study on GitHub Copilot and developer productivity [Peng2023]. These challenges include LLMs being non-deterministic, lack of real-world context, overfitting, data leakage, small sample sizes, and cost tradeoffs.

## The Activity

The [class activity](https://github.com/CS3704-VT/Course/blob/main/resources/activities/mining.md) gave students hands-on experience gathering evidence with two of these techniques: benchmarking and mining software repositories. Students worked in groups and started with a short discussion on how they decide whether or not to adopt a new model or AI-based tool, and to what extent benchmarks, social media, cost, and other factors play into that decision. To lower the barrier to entry, I provided two starter Python scripts that rely only on the standard library and do not need to be modified to complete the activity. 

### Initial Discussion

In the initial discussion, the most common answer for how students decided on AI tools was word of mouth: recommendations from classmates and social media, followed by trying the tool on their own work. Few groups said they rely on benchmarks. Several said they rarely check what a benchmark tests. Cost and access were major factors, and students leaned on free or university-provided tools like ARC over paid subscriptions. A few responses went further. One group said they would compare a tool with similar tools and with not using AI for the task at all. Another student said they switch to the newest version of a model they already use without much evaluation.

> * "Benchmark headline numbers get attention, but we rarely check what the benchmark actually tests." 

> * "Typically, if it is a model I already know and I see a that it went from 5.4 to 5.5 I will just switch to the latest and greatest."


### Phase 1: Benchmarking an LLM

In the first phase, students used [`llmbench.py`](https://github.com/CS3704-VT/Course/blob/main/resources/llmbench.py) to benchmark an LLM provided through the Virginia Tech Advanced Research Computing (ARC) API, which is freely available to VT students. The script sends five small programming tasks to the model, each with a short prompt and a set of hidden unit tests the model never sees:

| Task | What it asks for |
| --- | --- |
| `letter_grade` | Convert a course score to a letter grade using a syllabus scale |
| `fix_last` | Debug a function that should return the last index of an item |
| `binary_search` | Implement binary search over a sorted list |
| `password_rules` | Check a password against length, character, and whitespace rules |
| `playlist` | Implement a small class that adds, removes, and counts song titles |

A task only counts as passed if the model's answer passes every one of its tests. Students ran the benchmark multiple times (`python3 llmbench.py --runs 10 > llmbench.csv`), and could compare multiple models in a single command (e.g., `--model DeepSeek-V4.1-Flash,GLM-5.3`). The script records the results in a CSV file, saves every generated answer so attempts can be compared directly, and prints a summary of the per-run scores and per-task pass rates. There is also a `--dry-run` option to check the test harness locally against reference solutions without making any API calls.

Running the benchmark was only half of the task. Since a benchmark is also a dataset, students then examined the benchmark itself by reading the task definitions and tests in the script. Groups had to describe what each task's tests actually measure, find at least one weakness in the benchmark as a measure of coding ability (e.g., an untested edge case, a reasonable answer that would fail, a wrong answer that would pass, or an ambiguous prompt), and decide what a vendor's mean score would hide. Finally, students analyzed the distribution of their results and discussed **threats to validity** for this benchmarking strategy, including construct validity (_do five toy Python tasks measure "coding ability"?_), internal validity (_what else could explain run-to-run or model-to-model differences?_), and external validity (_would the results hold for other models, languages, or their own project work?_).

### Phase 2: Mining Software Repositories

The second phase introduced students to mining software repositories. This began with an overview of APIs and REST APIs, which was one of the most-reported gaps in our department's curriculum from students at the [CS@VT Internship Symposium](https://chbrown13.github.io/files/posters/Intern_Symposium.pdf). Students explored the GitHub REST API directly in the browser and with `curl`, comparing rate limits with and without authentication and following pagination headers.

Next, students used the [`mine.py`](https://github.com/CS3704-VT/Course/blob/main/resources/mine.py) script to collect pull request, issue, and commit data from GitHub into CSV files:

```sh
python3 mine.py prs     owner/repo --limit 30  > prs.csv
python3 mine.py issues  owner/repo --limit 30  > issues.csv
python3 mine.py commits owner/repo --limit 100 > commits.csv
```

The script includes columns for analysis such as code churn (additions + deletions), files changed, time to merge pull requests, whether a pull request touches test files, and whether a commit includes an AI co-author trailer (e.g., `Co-authored-by: Copilot`). Students first applied these to answer questions about [VS Code](https://github.com/microsoft/vscode) (the editor most of them were typing their commands in) such as: _Who are the top contributors? What fraction of the last 100 commits have an AI co-author, and how does code churn compare with and without one? Do pull requests that change tests take longer to merge?_

Then, students pointed the same tools at their own semester-long team project repositories. Groups analyzed how long their pull requests stayed open, how many people wrote most of their code, and how quickly issues and pull requests received responses. One of my favorite questions asked students to compare the fraction of commits with AI co-author trailers against how much AI their team _actually_ used, highlighting that the measurement only detects _disclosed_ AI usage. Unfortunately, a bug in `mine.py` affected the AI co-author detection, so I omit those results below. Students also reflected on where the numbers disagreed with how their sprint _felt_ and which they trusted more. Lastly, each group came up with their own question about their codebase or development process, recorded a prediction, answered it with data, and compared the outcome with their initial intuition.

To wrap up, each student individually posted a reflection in our class Mattermost channel with: (1) a "benchmark headline" summarizing their main takeaway from Phase 1; (2) a surprising finding from VS Code or their project repository; and (3) a reflection on what evidence would influence their decision making for development tasks.

## Student Feedback

Students posted individual reflections at the end of the activity. Below is an overview of key themes. 

##### _1. Benchmark Headlines_

The most common takeaway was that a single benchmark run, or a single benchmark, is not enough to judge a model. Most groups saw the model pass every task on every run, and students interpreted the perfect score as a sign that the tasks were too simple rather than evidence of a perfect model---which was the outcome I was hoping for. This meant students were evaluating the benchmark itself instead of taking the headline number at face value. Some sample quotes from students are below:

> * "DeepSeek got a perfect score on all 10 runs, which tells me the benchmark was too easy, not that the model is perfect."

> * "I would not trust this to mean that it is the 'perfect' model. The tasks seem to be pretty simple and similar to each other which means the benchmark doesn't represent a true stress test on a model to see the limitations."

> * "One run doesn't really tell you anything, because the model can pass a task one time and fail it the next, and the average just hides that."


##### _2. Findings from Repository Mining_

Students were surprised by the amount of development in VS Code, particularly the number of commits from the top few contributors. Several students said this made sense for a popular open-source project, but they had never thought about how much work goes into a tool they use every day.

> * "The most interesting thing about the development processes for VS code were the amount of commitments. It shows how heavily worked on vs code is, especially coming from the top few contributors." 

> *  "It was surprising to see the number of commits and updates to the VSCode repository. This makes sense, I just never thought about it."


When students turned to their own project repositories, some noticed the numbers did not match how their sprints felt. One student said commit counts could raise concerns about uneven contributions, but would still trust personal experience with teammates over the data.

> * "My project 2 numbers did not match how the project felt."

> * "A really big imbalance of commits would raise some flags about how much each person is contributing since it is pretty easy to inflate work in a stand-up. But I would still never blindly trust the numbers here over personal experience when working with others."

##### _3. Evidence and Decision Making_

When asked what evidence would influence their development decisions, students consistently wanted results that hold up across repeated runs and on tasks that resemble their own work. Many said they would try a tool on their own project before trusting published numbers. Students also valued human feedback and personal experience with teammates over repository metrics, and one student explicitly contrasted evidence-based decisions with following hype. These responses stand out against the initial discussion, where most groups chose AI tools by word of mouth and rarely checked what a benchmark tests. By the end of the activity, students wanted repeated runs on realistic tasks before trusting a headline number.

> * "It made me realize numbers can look super convincing while missing half the story. Before I'd change how a team works, I'd want to see something hold up more than once and actually try it on our own stuff first." 

> * "Going forward, I'd trust results from tasks that look like real work, run many times and compared across models, rather than a single headline number."

> * "I would have to see where the numbers came from and what the tests actually mean in order for the results to influence my decision making for development tasks." 

> * "I learned that statistics don't tell the whole story and I would test tools on real projects before trusting them" 

> * "I'd rather focus on real world and human feedback to understand what is being done within a team."

> * "Not 'oh, everyone is using this model so we should too,' but 'this model provided more concise and readable code while providing better upfront performance and scalability potential.'"


## Conclusion

This activity provided an overview of evidence-based software engineering in my undergraduate software engineering course, and student reflections showed the activity seemed to meet the goal. Students questioned what the benchmark and repository metrics measured, compared repository metrics with their own experience on team projects, and described the evidence they would want before adopting a new tool or practice. In future iterations, I hope to make the benchmark more challenging to include variance in model performance, and organize the class so students can spend more time on interpreting and applying evidence on their own. The activity and starter scripts are available in the [course repository](https://github.com/CS3704-VT/Course/blob/main/resources/activities/mining.md), so feel free to use or adapt them for your own classes. Feedback and suggestions are welcome!

---
**Footnotes and References**
>>>

[Enoiu2026] Eduard Paul Enoiu, Jean Malm, and Gregory Gay. _"Folklore in Software Engineering: A Definition and Conceptual Foundations"_. In Proceedings of the 19th International Conference on Cooperative and Human Aspects of Software Engineering (CHASE 2026), pp. 166-176. 2026. [https://doi.org/10.1145/3794860.3794897](https://doi.org/10.1145/3794860.3794897)

[Wilson2024] Greg Wilson, Jorge Aranda, Michael Hoye, and Brittany Johnson-Matthews. "It will never work in theory." arXiv preprint, 2024. [arXiv:2405.01546](https://arxiv.org/pdf/2405.01546)

[Bharti2025] Prince Bharti. _"Why Microservices Badly Fail in 6 Out of 10 Companies?"_. Medium, 2025. [https://medium.com/javaguides/why-microservices-badly-fail-in-6-out-of-10-companies-20102e01fc61](https://medium.com/javaguides/why-microservices-badly-fail-in-6-out-of-10-companies-20102e01fc61)

[Stray2017] Viktoria Stray, Nils Brede Moe, and Gunnar R. Bergersen. "Are daily stand-up meetings valuable? A survey of developers in software teams." International Conference on Agile Software Development. Cham: Springer International Publishing, 2017.

[Winters2024] Titus Winters. _"Thoughts on applicability"_. Journal of Systems and Software 215 (2024): 112086.

[Jones2020] Derek M. Jones. _"Evidence-based Software Engineering: based on the publicly available data"_. 2020.

[Kitchenham2004] Barbara A. Kitchenham, Tore Dybå, and Magne Jørgensen. _"Evidence-based software engineering"_. In Proceedings of the 26th International Conference on Software Engineering (ICSE 2004). IEEE, 2004.

[Peng2023] Sida Peng, Eirini Kalliamvakou, Peter Cihon, and Mert Demirer. _"The Impact of AI on Developer Productivity: Evidence from GitHub Copilot"_. arXiv:2302.06590, 2023. [https://arxiv.org/abs/2302.06590](https://arxiv.org/abs/2302.06590)
