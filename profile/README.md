# Stratum

We build and benchmark tools for small language models (SLMs) and open models. Our goal is to make smaller models useful for everyday software engineering, starting with pull request review.

We benchmark models on real code changes. For code review, that means measuring which bugs a model catches, how often it flags clean code, and how much time and memory it takes to run. We use those results to improve how smaller models gather context, review changes, and verify their findings.

Our open-source project, [Stratum Open](https://github.com/stratum-org/stratum-open), brings this work to pull request review and triage. Maintainers can run it with models they host themselves, on hardware they control, and define review rules in their own repositories.
