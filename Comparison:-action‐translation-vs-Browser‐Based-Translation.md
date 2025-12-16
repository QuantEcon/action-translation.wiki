# Comparison: action-translation vs Browser-Based Translation

This document compares **action-translation** (GitHub Action using Claude AI) with **browser-based translation** like Google Translate.

## The Fundamental Question

> "Why build this tool when readers can just use Google Translate on the English site?"

**Short answer**: Google Translate is a general-purpose tool optimized for casual web browsing—not scientific/educational content. Our testing shows it produces **inconsistent, mixed-language documents** when applied to technical lectures.

---

## Head-to-Head Comparison

We tested both approaches on the same lecture:
- **English**: [intro.quantecon.org/linear_equations.html](https://intro.quantecon.org/linear_equations.html)
- **action-translation**: [lecture-intro.zh-cn/linear_equations.html](https://quantecon.github.io/lecture-intro.zh-cn/linear_equations.html)
- **Google Translate**: [translate.goog version](https://intro-quantecon-org.translate.goog/linear_equations.html?_x_tr_sl=en&_x_tr_tl=zh-CN&_x_tr_hl=en-GB)

### Results (Tested December 2025)

| Element | action-translation | Google Translate |
|---------|-------------------|------------------|
| **Code blocks** | ✅ Preserved | ✅ Preserved |
| **Code comments** | ✅ Translated | ❌ Left in English |
| **Section headings** | ✅ All Chinese | ✅ Translated (may need page load time) |
| **Technical terms** | ✅ Consistent (glossary) | ⚠️ Translated but may vary |
| **Math equations** | ✅ Renders | ✅ Renders |
| **Overall consistency** | ✅ Fully Chinese | ⚠️ Mostly Chinese |

### The Key Difference: Code Comments

The clearest distinction is **code comment handling**. Google Translate leaves code comments in English:

```python
# Google Translate:
x = np.ones(3)            # Vector of three ones    ← English

# action-translation:
x = np.ones(3)            # 三个元素为一的向量      ← Chinese
```

This matters for educational content where code comments explain what's happening. A Chinese student reading Google-translated content still encounters English explanations in the code itself.

---

## Why Maintain Translated Repositories?

Beyond translation quality, there are strategic reasons for separate translated repositories:

### 1. Discoverability & SEO
A Chinese student searching "Python 经济学 教程" finds `lecture-python.zh-cn`. They won't find "English site + Google Translate."

### 2. International Collaboration
Native speakers can submit PRs to improve translations. Google Translate is read-only.

### 3. Citability
Permanent URLs that can be cited in academic work. Google Translate URLs depend on their service and model changes.

### 4. Quality Control
- **Custom glossaries**: 357 terms ensure "marginal utility" → "边际效用" consistently
- **Human review**: All translations go through PR review before publication
- **Code-aware**: Translates comments while preserving variable names

### 5. Alternative Formats
Translated Markdown generates PDFs, ePubs, printed books—not possible with browser translation.

---

## When to Use Each

| Need | Tool |
|------|------|
| Maintain translated documentation | **action-translation** |
| Quick personal reading | **Browser translation** |
| Consistent terminology across corpus | **action-translation** |
| Instant translation of any webpage | **Browser translation** |
| Community contributions | **action-translation** |
| Zero setup/cost | **Browser translation** |

---

## Trade-offs

### action-translation
✅ Consistent, complete translations  
✅ Code-aware (comments vs syntax)  
✅ Glossary-enforced terminology  
✅ Version controlled with review  
❌ Setup complexity (API keys, workflows)  
❌ Cost (Claude API per-token pricing)  
❌ Limited languages (requires glossary creation)

### Browser Translation  
✅ Zero setup, instant, free  
✅ 100+ languages  
✅ Works on any website  
❌ Inconsistent coverage on technical content  
❌ No persistence or version history  
❌ No community contribution model  
❌ No terminology consistency

---

## Summary

**Google Translate** is optimized for general web content—news, blogs, commerce. It struggles with scientific writing, producing mixed-language documents with untranslated technical sections.

**action-translation** is purpose-built for technical documentation—consistent terminology, code-aware translation, human review, and community collaboration.

They serve different purposes: **consumption** vs **publication**.

---

*Last Updated: December 2025*
