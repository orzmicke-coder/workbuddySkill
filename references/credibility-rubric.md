# Source Credibility Rubric

Use this rubric to assign credibility ratings to all sources used in research.
Every claim in the report must have a traceable source with a credibility rating.

---

## Rating Scale

| Rating | Symbol | Meaning |
|--------|--------|---------|
| 5 — Authoritative | ★★★★★ | Primary source; directly verifiable; authored by domain authority |
| 4 — High | ★★★★ | Well-known institution; established methodology; cross-referenceable |
| 3 — Medium | ★★★ | Reputable outlet; may have editorial bias; worth verifying |
| 2 — Low | ★★ | Unverified secondary source; community-generated; self-reported |
| 1 — Unverified | ★ | No clear source; AI-generated without citations; promotional |

---

## Source Type Guidance

### ★★★★★ Authoritative Sources

These sources are treated as ground truth unless contradicted by multiple other high-quality sources.

- **Government and regulatory filings**: SEC filings, CSRC reports, PBOC statistics, NBS data
- **Peer-reviewed academic papers**: Published in indexed journals (Nature, Science, IEEE, ACM, SSRN)
- **Company official financial reports**: Annual reports, earnings releases, investor presentations
- **Central bank and international organization data**: World Bank, IMF, BIS, OECD, UN agencies
- **Standards bodies**: ISO, IEEE, NIST technical standards and guidelines

### ★★★★ High Credibility Sources

Use as primary evidence; note any known methodological limitations.

- **Tier-1 industry analyst reports**: McKinsey Global Institute, BCG, Gartner, IDC, Forrester, Frost & Sullivan, CB Insights
- **Recognized financial data providers**: Bloomberg, Reuters, Wind (万得), S&P Capital IQ, FactSet
- **Established financial journalism**: FT, WSJ, Bloomberg News, Reuters (factual reporting, not opinion)
- **Major Chinese financial and tech media**: 财新 (Caixin), 第一财经, 澎湃新闻 (factual reporting)
- **Verified industry associations**: reports from recognized trade bodies with published methodology

### ★★★ Medium Credibility Sources

Useful for context and triangulation; should not be sole basis for major claims.

- **General news media**: BBC, The Economist, CNN, 界面新闻, 36氪, 虎嗅
- **Expert opinion pieces**: Named experts with verifiable credentials, writing in professional context
- **Conference presentations**: Industry conferences (CES, Davos, etc.) — note self-promotional risk
- **Analyst commentary**: LinkedIn posts, Twitter/X threads from verified professionals (use with caution)
- **Company blog posts and press releases**: Self-reported; useful for stated positions, not objective facts

### ★★ Low Credibility Sources

Use only to identify community sentiment or surface leads; do not use as factual evidence.

- **Online forums and communities**: Reddit, Zhihu, Hacker News, Quora
- **Wikipedia**: Useful for background context; not citable as primary evidence
- **User reviews**: App stores, G2, Trustpilot — useful for qualitative texture only
- **Anonymous or pseudonymous sources**: Unless in investigative journalism context
- **Secondary aggregators**: Sites that aggregate without adding original research

### ★ Unverified / Do Not Use as Evidence

Never use as standalone factual evidence. Flag explicitly if cited.

- **AI-generated text without cited sources**: Including LLM summaries, AI-written articles
- **Promotional content**: Vendor white papers, sponsored content, marketing materials
- **Rumor and speculation**: Social media speculation without corroborating sources
- **Undated or origin-unknown statistics**: "Studies show that..." without traceable origin

---

## Credibility Adjustment Rules

Apply these modifiers to the base rating above:

| Situation | Adjustment |
|-----------|-----------|
| Source is more than 3 years old on a fast-moving topic | −1 |
| Source has obvious commercial interest in the claim | −1 |
| Multiple independent ★★★★+ sources confirm the same claim | +confidence boost (note consensus) |
| Claim is contradicted by a higher-rated source | Flag as contested; do not average |
| Source is paywalled but well-established | Keep rating; note access limitation |

---

## In-Report Citation Format

When citing sources in the report, use this format:

```
[Source: {Source Name} | {Date} | Credibility: ★★★★]
```

Example:
```
中国新能源汽车市场2023年销量达到949万辆，同比增长37.9%。
[Source: 中国汽车工业协会 (CAAM) | 2024-01 | Credibility: ★★★★★]
```

For conflicting information:
```
**观点A**: [claim] [Source: X | Date | ★★★★]
**观点B（矛盾）**: [claim] [Source: Y | Date | ★★★]
[矛盾信息 — 并列呈现，建议以更新数据核实]
```

For information gaps:
```
[信息不足 — {key question} 暂无可靠数据支撑。建议通过{suggested source type}补充。]
```
