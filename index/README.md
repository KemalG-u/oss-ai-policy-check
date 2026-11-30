# AI contribution policy index

Weekly scan of popular open source repositories for their AI contribution rules. Latest run: **2026-11-30**, 13 repositories (**partial**: rate limit at torvalds/linux: read failed: Documentation/process/code-of-conduct.rst (rate limited); 300 were requested).

> **Read this first.** This is an automatic scan with the `rules` classifier of [oss-ai-policy-check](https://github.com/KemalG-u/oss-ai-policy-check) 0.3.1: fixed rules, no language model. Measured accuracy is 70% (42 of 60 repositories, see [Measured accuracy](../README.md#measured-accuracy)). A class is a hint that points you at the cited line, not a ruling: read the line. `banned` and `restricted` are shown only for a firm read; a weaker one is listed as `possible` (needs review) with its quote. If a row is wrong, [open an issue](https://github.com/KemalG-u/oss-ai-policy-check/issues).

## Counts

| class | repositories | meaning |
|---|---:|---|
| `banned` | 0 | a quoted line says AI-assisted work is refused (firm: two or more deciding sentences, in a contribution or agent file) |
| `restricted` | 0 | AI use is conditional (human in the loop, limits on scope; firm, as for `banned`) |
| `possible` | 3 | the rules read a ban or a restriction but not firmly (one deciding sentence, a hedged one, or a line outside the contribution files); read the quote, it is not counted as banned or restricted |
| `disclosure-required` | 2 | AI use has to be disclosed or labelled |
| `needs-review` | 3 | AI-policy text the tool could not decide on; a person must read it |
| `permitted` | 0 | an explicit welcome statement |
| `no-policy-found` | 5 | no AI-policy text in the scanned scope (not permission) |
| `unreadable` | 0 | files could not be read; no decision possible |

Selection: 24035 public repositories matched `pushed:>=2026-10-31 stars:>=1000 archived:false fork:false`; most-starred first, at most 45 per language, archived repositories and forks left out, repositories whose main language is (none), Markdown (mostly link lists and documentation) left out. Even so, a repository that is mainly a list of links or a documentation set can match on wording that is not a contribution rule; the cited line shows when it did.

## Changes since the previous run

Compared with 2026-11-25 (13 repositories in both runs): 0 changed class, 0 entered the selection. One of the two runs was partial, so departures are not counted.

## Repositories with a policy signal

Most-starred first inside each class. The link goes to the cited line at the scanned commit.

### `possible` - needs review (3)

| repository | stars | confidence | line |
|---|---:|---|---|
| public-apis/public-apis | 502119 | high, rules read: `restricted` | [README.md:74](https://github.com/public-apis/public-apis/blob/471427e76857d584a8e4ee5aaaa74105d4b6ca25/README.md#L74) \| \[CartViral\](https://cartviral.com/mcp) \| AI product videos, photos and ads for e-commerce from a product link |
| openclaw/openclaw | 395447 | high, rules read: `restricted` | [docs/providers/vercel-ai-gateway.md:136](https://github.com/openclaw/openclaw/blob/0dd4e0a2a83e5fec767e4030639d33e8b96111e6/docs/providers/vercel-ai-gateway.md#L136) A custom proxy \`baseUrl\` gets no attribution headers. |
| deepseek-ai/deepseek-harness | 288880 | low, rules read: `restricted` | [docs/deepseek-llm-api-wire-extensions.md:5](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/docs/deepseek-llm-api-wire-extensions.md#L5) This reference defines every DeepSeek Harness-specific HTTP header and additive JSON field sent by \[\`@​deepseek-ai/dsh-llm-deepseek\`\](../packages/llm/llm-deepseek/README.md) |

### `disclosure-required` (2)

| repository | stars | confidence | line |
|---|---:|---|---|
| morluto/rea | 483584 | high | [CONTRIBUTING.md:129](https://github.com/morluto/rea/blob/fc6867c5145d81031fe7637a56b75e4b720f20c9/CONTRIBUTING.md#L129) it or require another human sign-off. AI agents must leave human declarations to |
| obra/superpowers | 330017 | high | [AGENTS.md:32](https://github.com/obra/superpowers/blob/22f0b463e7a5e579904dd6211a520321035526f7/AGENTS.md#L32) \*\*Submitters MUST identify themselves.\*\* Every PR and issue must disclose the model, harness, harness version, |

### `needs-review` (3)

| repository | stars | confidence | line |
|---|---:|---|---|
| vinta/awesome-python | 338022 | low | [README.md:142](https://github.com/vinta/awesome-python/blob/79ad0e063e8ac4dba3712b22ae736fc2d61e4a5b/README.md#L142) - \[scientific-agent-skills\](https://github.com/K-Dense-AI/scientific-agent-skills) - Agent skills for scientific research and analysis with Python libraries like scikit-learn, |
| affaan-m/ECC | 313100 | low | [.github/ISSUE\_TEMPLATE/copilot-task.md:10](https://github.com/affaan-m/ECC/blob/4adeee6732a12d1540f49a4d50a38ce8c97f9a53/.github/ISSUE_TEMPLATE/copilot-task.md#L10) \<\!-- What should Copilot do? Be specific. --\> |
| NousResearch/hermes-agent | 267047 | low | [CONTRIBUTING.md:718](https://github.com/NousResearch/hermes-agent/blob/64a0dbbceddb39f81e54f01cc83b48d403b40274/CONTRIBUTING.md#L718) - \*\*Include helper scripts\*\* for XML/JSON parsing or complex logic — don't expect the LLM |

## Data

- [`latest.json`](latest.json): every repository with its decision, quoted line, source file and commit SHA.
- [`history/`](history): one compact snapshot per run, for your own comparisons.
- [`config.json`](config.json): the selection criteria. Changing them changes what is compared.

The data is public GitHub content read at pinned commits; quotes are cut at 15 words. It is not legal advice and `no-policy-found` is not permission to contribute with AI. Related: [melissawm/open-source-ai-contribution-policies](https://github.com/melissawm/open-source-ai-contribution-policies) (hand-curated policies) and [sujeito-operator/ai-contribution-policy](https://github.com/sujeito-operator/ai-contribution-policy) (one-time August 2026 measurement of the top 800 repositories).
