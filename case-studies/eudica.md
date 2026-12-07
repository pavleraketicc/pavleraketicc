# eUdica — Serbian-language phishing detection

## Problem

Help a Gmail user decide whether to trust an email. The prototype focuses on Serbian-language messages and shows why a message received its risk score instead of showing only a binary verdict.

## Architecture and decisions

```text
Gmail extension → analysis service → sender, link, and attachment checks
                                  → text classification service
                                  → combined risk score and indicators
```

Rules produce concrete indicators that a user can inspect. Text classification adds a signal beyond sender or link metadata. Keeping text inference separate from the rule checks lets the two parts be evaluated independently. The combined score is a triage signal, not a guarantee that an email is safe.

## Demo, tests, and benchmark status

The [public demo repository](https://github.com/pavleraketic22/eUdica) contains the presentation site and [`demo.mp4`](https://github.com/pavleraketic22/eUdica/blob/main/demo.mp4). It does not contain the detector or its training data, so the video can be reviewed but it is not an independently reproducible test. No public benchmark numbers or automated test results are claimed here.

To validate the approach for release, compare rules-only, text-only, and combined scoring on the same labeled Serbian test set. Keep related messages from the same campaign in one split, and report precision, recall, and false-positive rate at the chosen threshold. Use only examples cleared for publication.

## Limitations

- Real emails and attachments can contain private information; the team dataset is not published with the demo.
- Performance on unseen campaigns and the effect of the decision threshold have not been established by a public evaluation.
