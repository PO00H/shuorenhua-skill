# Shuorenhua Skill (说人话Skill)

[简体中文](./README.md) | English

`Shuorenhua Skill` (`shuorenhua`, literally "Speak Plain Human Language") is a general-purpose Chinese writing and rewriting Agent Skill. It removes common AI-sounding phrasing and turns Chinese drafts into clear, logical, readable prose with an objective and restrained tone. It is domain-agnostic and works across Markdown, Word documents, and everyday Chinese writing.

## Key Advantages

- **Domain-agnostic across writing formats:** Defines content clarity, register boundaries, and structural layout without tying rules to a specific industry or workflow. User-specified formats, lengths, and sections always take precedence.
- **Principle-driven and future-proof as models improve:** Relies on durable editorial standards rather than brittle word-count caps or bloated banned-word lists, so stronger models remain unconstrained while still matching your preferred reading style.
- **Two-sided register calibration for plain, professional Chinese:** Eliminates vague jargon and bureaucratic AI filler on one end, while blocking derogatory, sensational, or internet-slang overcorrections on the other, keeping natural everyday action verbs intact.
- **Complete Subject-Verb-Object clarity and clean document structure:** Keeps top-level titles, table column names, and table cells concise, while requiring subheadings, table lead-ins, and list lead sentences to state the subject, action, and concrete object or outcome. Breaks walls of text into tables, shallow ordered/unordered lists, or short paragraphs, with restrained bolding in Markdown for scannability.
- **Strict protection for verbatim evidence and machine instructions:** Preserves code, configs, raw prompts, evaluation rubrics, CoT traces, tool arguments, error logs, formulas, and direct quotes verbatim. Plain explanations may only be added outside those snippets.

## Use Cases

The table below summarizes the primary scenarios where `Shuorenhua Skill` delivers the most value:

| Use Case | Common Pain Points | Result with Shuorenhua Skill |
| --- | --- | --- |
| De-AI-ifying LLM drafts | Verbose openings, repetitive wrap-ups, hollow bold tag prefixes, and deeply nested lists | Clean, conclusion-first prose with shallow structure and complete Subject-Verb-Object points |
| Technical specs and design reviews | Heavy abstract jargon, plus risk of accidentally rewriting code blocks or error logs | Plain action verbs for technical explanations while keeping code, configs, logs, and formulas untouched |
| Research notes and option comparisons | Costs, capabilities, maintenance overhead, and risks buried in dense paragraphs | Structured Markdown or Word tables with a clear lead-in sentence and zero redundant prose repetition |
| Weekly reports and project retrospectives | Headings and bullets omit objects or outcomes (e.g., vague "performance improved") | Every key point names the actor, action, and measurable result or target |
| Product docs and user guides | Sequential steps mixed with parallel caveats inside walls of text | Ordered lists for steps, unordered lists for parallel notes, tailored for quick reading |
| Markdown and Word document cleanup | Poor visual hierarchy, walls of text, or entire paragraphs bolded indiscriminately | Balanced mix of tables, lists, and short paragraphs, with selective Markdown bolding on core conclusions and metrics |

## Register Calibration Preview

The table below shows how the skill keeps wording in the plain, objective sweet spot between AI jargon and overly casual slang:

| Abstract Jargon / AI Filler (Avoid) | Emotional, Sensational, or Slangy (Avoid) | Plain, Objective Expression (Recommended) |
| --- | --- | --- |
| 提出多维度改进诉求 | 反复挑刺 | 指出三处具体问题 / 严格审查 |
| 异常指标呈规模化显现 | 问题集中爆发 / 全面暴雷 | 报错在高峰期集中出现 / 数量大幅上升 |
| 链路稳定性显著劣化 | 表现拉胯 / 直接翻车 | 响应变慢且频繁超时 |
| 跨部门权责边界模糊 | 互相甩锅 | 上下游未明确故障处理负责人 |

See [SKILL.md](./SKILL.md) for the complete rule set, rewrite examples, Markdown bolding guidance, and pre-delivery checklist.

## Installation and Usage

1. Clone this repository into your local Agent Skills directory (for example, Codex):

```bash
git clone https://github.com/PO00H/shuorenhua-skill.git ~/.agents/skills/shuorenhua
```

2. Invoke it explicitly with `$shuorenhua` or trigger it naturally in Chinese prompts (such as `说人话`, `用白话文`, `精简文字`, `去掉 AI 味`, or `整理文档表达`):

```text
请使用 $shuorenhua，把下面这段技术方案改成逻辑清晰、主谓宾完整、便于扫读的 Markdown 文档。
```

## Repository Structure

```text
.
├── SKILL.md            # Core skill specification and before/after examples
├── agents/
│   └── openai.yaml     # Skill metadata and default prompt configuration
├── README.md           # Chinese documentation
├── README.en.md        # English documentation
└── LICENSE             # MIT License
```

## License

Released under the [MIT License](./LICENSE).
