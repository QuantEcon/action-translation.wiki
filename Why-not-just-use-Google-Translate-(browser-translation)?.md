# "Why not just use browser translation?"

> "All I need to do is click the 'translate' button at the top of my browser. Is this really valuable? Or is it a waste of time and money?"

**Short answer**: Browser translation is optimized for casual web browsing—not scientific/educational content. For technical documentation, it produces errors that range from confusing to completely wrong. In addition, browser translation is **read-only**—incorrect translations can't be fixed by readers or publishers. Translated repositories enable community contributions, consistent terminology, and discoverability by native-language search engines.

## The Real Problem: Technical Language

Browser translation doesn't understand domain context. The same English word can mean very different things:

| English | Browser Translation | Correct Translation | Problem |
|---------|---------------------|---------------------|---------|
| "operator" (math) | 操作员 (machine operator) | 算子 | Wrong domain |
| "draw a sample" | 画一幅图 (draw a picture) | 抽取样本 | Wrong verb sense |
| "draws no more z" | 不再抽烟z (not smoking z) | 不再抽取z | Bizarre error |
| "where" (math) | 在哪里 (where is it?) | 其中 | Wrong usage |
| "above" (greater than) | 以上 (everything above) | 大于 | Wrong meaning |

## Concrete Examples

**Example 1: "Draw" → "Draw a picture"**

**English source** (from [Wald-Friedman lecture](https://python.quantecon.org/wald_friedman_2.html)):
> "He postpones deciding and chooses instead to draw a $z_{k+1}$"

**Google Translate**:
> "他推迟了决定，转而选择画一幅图 $z_{k+1}$"  
> (He postponed the decision and chose to **draw a picture** $z_{k+1}$)

**action-translation**:
> "他推迟决定，选择继续抽取 $z_{k+1}$"  
> (He postpones deciding and chooses to **draw [a sample]** $z_{k+1}$)

The browser translation is **incorrect**. A student reading this would be confused about why the statistician is suddenly drawing pictures.

**Example 2: "Draws" → "Smoking"**

**English source** (same lecture):
> "and draws no more $z$"

**Google Translate**:
> "不再抽烟$z$的"  
> (**Not smoking** $z$)

This is completely nonsensical. "抽烟" means "smoking cigarettes"—it has nothing to do with sampling from a distribution. The browser somehow confused "draw" (sample) with "抽" (which can mean draw/pull, but combined with 烟 means smoking).

## Why This Happens

1. **No domain awareness**: "draw" means "抽取" (sample) in statistics, not "画" (sketch)
2. **No glossary**: Technical terms translate differently each time
3. **No context window**: Each sentence translated in isolation
4. **No human review**: Errors go directly to readers

## Beyond Quality: Why Maintain Translated Repositories?

Even if browser translation were perfect, translated repositories provide:

| Feature | Browser Translation | action-translation |
|---------|---------------------|-------------------|
| Community can fix errors | ❌ Read-only | ✅ Submit PRs |
| Consistent terminology | ❌ Varies | ✅ 357-term glossary |
| Stable, reproducible output | ❌ Changes with model updates | ✅ Version-controlled |
| Code comments translated | ❌ Left in English | ✅ Translated |
| Figure labels translated | ❌ Embedded in images | ✅ Translated in source |
| PDF/ePub generation | ❌ Not possible | ✅ Full format support |
| Search engines find it | ❌ No Chinese URL | ✅ Native Chinese site |
| Citable URL | ❌ Depends on Google | ✅ Permanent |

## The Bottom Line

| Use Case | Recommendation |
|----------|----------------|
| Quick personal reading of general content | Browser translation |
| Published educational materials | action-translation |
| Content with technical terminology | action-translation |
| Content that needs community improvement | action-translation |

Browser translation is **free and instant**. action-translation requires **setup and API costs**. 

But for scientific content, browser translation produces documents that are partially wrong—and worse, wrong in ways that readers may not recognize. A Chinese student reading "draw a picture $z_{k+1}$" might think they misunderstand the concept, when actually the translation is just broken.

---

*Examples from [Limitations of Browser Translation](https://github.com/QuantEcon/action-translation/wiki/Limitations-of-Browser-Translation-(Chinese)) wiki page. Tested December 2025.*
