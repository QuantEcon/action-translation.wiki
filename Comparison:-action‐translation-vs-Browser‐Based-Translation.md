# Comparison: action-translation vs Browser-Based Translation

This document compares **action-translation** (GitHub Action using Claude AI) with **browser-based translation** like Google Translate.

## The Fundamental Question

> "Why build this tool when readers can just use Google Translate on the English site?"

**Short answer**: Google Translate is optimized for casual web browsing—not scientific/educational content. More importantly, it's **read-only**. Translated repositories enable international collaboration, quality control, and long-term maintenance.

---

## Why Maintain Translated Repositories?

### 1. International Collaboration

Google Translate is read-only—if a translation is wrong, readers can't fix it.

Translated repositories enable a **community contribution model**:
- Native speakers submit PRs to improve translations
- Domain experts correct technical terminology
- Translations improve over time through contributions

**How action-translation enables this**: When the English source is updated, the action automatically creates a PR in the translated repository with only the changed sections. Contributors review and refine the AI translation before merging. The translated repository stays in sync with source while benefiting from human expertise.

**Planned feature**: Suggestions from translated repositories could flow back to improve the English source. Native speakers often catch errors or ambiguities that English authors missed.

### 2. Quality Control
- **Custom glossaries**: 357 terms ensure "marginal utility" → "边际效用" consistently
- **Human review**: All translations go through PR review before publication
- **Code-aware**: Translates comments while preserving variable names

### 3. Alternative Formats
Translated Markdown generates PDFs, ePubs, printed books—not possible with browser translation.

### 4. Discoverability & SEO
A Chinese student searching "Python 经济学 教程" finds `lecture-python.zh-cn`. They won't find "English site + Google Translate."

### 5. Citability
Permanent URLs that can be cited in academic work. Google Translate URLs depend on their service and model changes.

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

### Key Differences

**Code comments**: Google Translate leaves code comments in English:

```python
# Google Translate:
x = np.ones(3)            # Vector of three ones    ← English

# action-translation:
x = np.ones(3)            # 三个元素为一的向量      ← Chinese
```

This matters for educational content where code comments explain what's happening.

**Figure labels**: Matplotlib figures have titles, axis labels, and legends embedded in code. Google Translate cannot reach into rendered images—a Chinese student sees English labels on every plot. action-translation translates these strings in the source code before execution.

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
