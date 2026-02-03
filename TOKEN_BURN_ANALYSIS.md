# Lemmy Repository - AWS Semantic Refactoring Token Analysis

## Executive Summary

This document provides a comprehensive accounting of the token burn rate for semantically refactoring the Lemmy repository using AWS (Amazon Bedrock with Claude) through a Business Logic extraction and destination language conversion workflow.

---

## 1. Repository Metrics

### Source Code Inventory

| Component | Files | Lines | Bytes | Est. Tokens |
|-----------|-------|-------|-------|-------------|
| **Rust (.rs)** | 519 | 71,020 | 2,242,945 | ~560,736 |
| **SQL (.sql)** | 630 | 37,627 | 1,037,538 | ~259,385 |
| **TypeScript (.ts)** | 12 | 5,669 | 173,024 | ~43,256 |
| **TOML (.toml)** | 46 | ~2,500 | 71,381 | ~17,845 |
| **Other (MD, YAML, etc.)** | ~25 | ~1,500 | ~50,000 | ~12,500 |
| **TOTAL** | **1,232** | **~118,316** | **~3,574,888** | **~893,722** |

> **Token Estimation Formula**: ~4 bytes per token for code (Claude's tokenizer)

---

## 2. Crate-Level Token Breakdown

### Primary Rust Crates

| Crate | Lines | Est. Tokens | Complexity |
|-------|-------|-------------|------------|
| crates/api/ | 17,051 | ~134,000 | High |
| crates/db_views/ | 16,883 | ~132,500 | High |
| crates/apub/ | 13,092 | ~102,800 | Very High |
| crates/db_schema/ | 12,960 | ~101,800 | High |
| crates/routes/ | 3,175 | ~24,900 | Medium |
| crates/utils/ | 3,106 | ~24,400 | Medium |
| crates/diesel_utils/ | 2,135 | ~16,800 | Medium |
| crates/db_schema_file/ | 1,717 | ~13,500 | Low |
| crates/email/ | 479 | ~3,800 | Low |
| crates/server/ | 422 | ~3,300 | Low |

---

## 3. Semantic Refactoring Workflow

### Phase 1: Business Logic Extraction (Analysis)

**Objective**: Extract and document business rules, data models, and system behaviors.

| Step | Input Tokens | Output Tokens | Multiplier | Total |
|------|--------------|---------------|------------|-------|
| 1.1 Schema Analysis | 259,385 | 50,000 | 1x | 309,385 |
| 1.2 Data Model Extraction | 101,800 | 80,000 | 1x | 181,800 |
| 1.3 API Contract Analysis | 134,000 | 100,000 | 1x | 234,000 |
| 1.4 Federation Protocol (ActivityPub) | 102,800 | 80,000 | 1x | 182,800 |
| 1.5 Business Rules Documentation | 560,736 | 150,000 | 0.5x | 430,368 |
| 1.6 Integration Points Mapping | 43,256 | 30,000 | 1x | 73,256 |
| **Phase 1 Subtotal** | | | | **1,411,609** |

### Phase 2: Destination Language Refactoring

**Objective**: Convert Rust codebase to target language (e.g., Go, Python, Java, C#).

| Step | Input Tokens | Output Tokens | Multiplier | Total |
|------|--------------|---------------|------------|-------|
| 2.1 Core Types & Models | 101,800 | 120,000 | 1.2x | 266,160 |
| 2.2 API Layer Conversion | 134,000 | 160,000 | 1.2x | 352,800 |
| 2.3 Database Layer Conversion | 132,500 | 160,000 | 1.2x | 351,000 |
| 2.4 Federation Layer Conversion | 102,800 | 130,000 | 1.3x | 302,640 |
| 2.5 Utility Functions | 24,400 | 30,000 | 1.2x | 65,280 |
| 2.6 Route Handlers | 24,900 | 30,000 | 1.2x | 65,880 |
| 2.7 Test Generation | 43,256 | 100,000 | 2.0x | 286,512 |
| 2.8 Configuration Migration | 17,845 | 25,000 | 1.4x | 60,983 |
| **Phase 2 Subtotal** | | | | **1,751,255** |

### Phase 3: Validation & Refinement

| Step | Input Tokens | Output Tokens | Multiplier | Total |
|------|--------------|---------------|------------|-------|
| 3.1 Code Review Passes | 300,000 | 100,000 | 3x | 1,200,000 |
| 3.2 Bug Fix Iterations | 150,000 | 150,000 | 2x | 600,000 |
| 3.3 Optimization Passes | 100,000 | 100,000 | 1.5x | 300,000 |
| 3.4 Documentation Generation | 50,000 | 200,000 | 1x | 250,000 |
| **Phase 3 Subtotal** | | | | **2,350,000** |

---

## 4. Total Token Burn Summary

### By Phase

| Phase | Tokens | % of Total |
|-------|--------|------------|
| Phase 1: Business Logic Extraction | 1,411,609 | 25.6% |
| Phase 2: Destination Refactoring | 1,751,255 | 31.8% |
| Phase 3: Validation & Refinement | 2,350,000 | 42.6% |
| **TOTAL** | **5,512,864** | 100% |

### By Token Type

| Type | Tokens | Unit Cost (Claude Opus) | Estimated Cost |
|------|--------|-------------------------|----------------|
| Input Tokens | ~2,800,000 | $15.00 / 1M | $42.00 |
| Output Tokens | ~2,712,864 | $75.00 / 1M | $203.46 |
| **TOTAL** | **5,512,864** | | **$245.46** |

> **Note**: Costs based on Amazon Bedrock Claude Opus pricing (as of 2025).
> Actual costs may vary with model selection and batch processing discounts.

---

## 5. AWS Service Configuration

### Recommended Bedrock Configuration

```yaml
Model Selection:
  Primary: claude-3-5-sonnet (cost-effective for bulk conversion)
  Complex Logic: claude-opus-4 (for ActivityPub/federation complexity)

Throughput:
  Provisioned Throughput: Recommended for 5.5M+ tokens
  Batch Processing: Enable for 50% cost reduction on non-time-sensitive work

Context Windows:
  Per-file Processing: 8K-32K context
  Cross-file Analysis: 100K-200K context
  Full Module Analysis: 200K context (Opus)
```

### Cost Optimization Strategies

| Strategy | Savings | Implementation |
|----------|---------|----------------|
| Batch API | 50% | Process files in batches during off-peak |
| Model Tiering | 30-40% | Use Sonnet for simple conversions, Opus for complex |
| Caching | 15-20% | Cache common patterns and type definitions |
| Incremental Processing | Variable | Only re-process changed files |

---

## 6. Burn Rate Scenarios

### Scenario A: Full Sequential Processing
- **Duration**: ~8-12 hours (rate limited)
- **Total Tokens**: 5,512,864
- **Cost**: ~$245

### Scenario B: Optimized Batch Processing
- **Duration**: ~24-48 hours (batch mode)
- **Total Tokens**: 5,512,864
- **Cost**: ~$125 (50% batch discount)

### Scenario C: Tiered Model Approach
- **Sonnet for 70%**: 3,859,005 tokens @ $3/$15 per 1M = ~$70
- **Opus for 30%**: 1,653,859 tokens @ $15/$75 per 1M = ~$150
- **Total Cost**: ~$220

### Scenario D: Incremental Refactoring (Recommended)
- **Phase 1 Only**: 1,411,609 tokens = ~$63
- **Single Crate Pilot**: ~200,000 tokens = ~$9
- **Validate, then scale**

---

## 7. Token Burn Rate by Time

### Expected Processing Rates

| Phase | Tokens/Hour | Hours Required |
|-------|-------------|----------------|
| Analysis | ~500,000 | 2.8 |
| Conversion | ~300,000 | 5.8 |
| Validation | ~200,000 | 11.8 |
| **Total** | | **~20 hours** |

### Daily Burn Rate (8hr workday)

| Intensity | Tokens/Day | Cost/Day |
|-----------|------------|----------|
| Light | 500,000 | ~$22 |
| Medium | 1,500,000 | ~$67 |
| Heavy | 3,000,000 | ~$134 |

---

## 8. Crate Priority Matrix

### Recommended Processing Order

| Priority | Crate | Tokens | Dependencies | Risk |
|----------|-------|--------|--------------|------|
| 1 | db_schema | 101,800 | None | Low |
| 2 | db_schema_file | 13,500 | db_schema | Low |
| 3 | utils | 24,400 | None | Low |
| 4 | diesel_utils | 16,800 | db_schema | Medium |
| 5 | db_views | 132,500 | db_schema, diesel | Medium |
| 6 | api | 134,000 | db_views, utils | High |
| 7 | apub | 102,800 | api, db_views | Very High |
| 8 | routes | 24,900 | api | Medium |
| 9 | email | 3,800 | utils | Low |
| 10 | server | 3,300 | All | Low |

---

## 9. Risk Factors & Contingencies

### Token Burn Multipliers

| Risk Factor | Probability | Token Impact |
|-------------|-------------|--------------|
| Complex Rust idioms (lifetimes, traits) | High | +20-30% |
| ActivityPub protocol edge cases | Medium | +15-25% |
| Database migration complexity | Medium | +10-20% |
| Integration test failures | High | +25-40% |
| Destination language idiom mismatch | Medium | +15-25% |

### Recommended Contingency Buffer

**Add 40% buffer to estimates**:
- Base: 5,512,864 tokens
- With Buffer: **7,718,010 tokens**
- Buffered Cost: **~$345**

---

## 10. Conclusion

### Final Token Budget

| Category | Tokens | Cost |
|----------|--------|------|
| Base Estimate | 5,512,864 | $245 |
| 40% Contingency | 2,205,146 | $100 |
| **Total Budget** | **7,718,010** | **$345** |

### Key Metrics

- **Repository Size**: ~118K lines, 3.5MB source
- **Estimated Input Tokens**: ~894K (raw source)
- **Total Workflow Tokens**: ~5.5M - 7.7M
- **Estimated Cost Range**: $125 - $345
- **Processing Time**: 20-40 hours

### Recommendations

1. **Start with Pilot**: Process `db_schema` crate first (~$5-10)
2. **Validate Patterns**: Establish conversion templates before bulk processing
3. **Use Model Tiering**: Sonnet for simple, Opus for complex logic
4. **Enable Batch Processing**: 50% cost savings for non-urgent work
5. **Incremental Approach**: Phase the refactoring over multiple sessions

---

*Generated: 2026-02-03*
*Repository: Lemmy (github.com/LemmyNet/lemmy)*
*Analysis Tool: Claude Opus 4.5 via Claude Code CLI*
