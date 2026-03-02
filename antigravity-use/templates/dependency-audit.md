# Dependency Audit

> Periodic review of third-party dependencies for security, freshness, and necessity.

**Date:** {YYYY-MM-DD}
**Auditor:** {name}
**Project:** {project name}

---

## Automated Checks

```bash
# Run these and record results below

# 1. Security vulnerabilities
npm audit
# Result: {X vulnerabilities (Y critical, Z high, ...)}

# 2. Outdated packages
npm outdated
# Result: {X packages outdated}

# 3. Unused dependencies (optional)
npx depcheck
# Result: {X unused dependencies found}
```

## Vulnerability Summary

| Package | Severity | CVE | Fix Available? | Action |
|---------|----------|-----|---------------|--------|
| {name} | Critical | {CVE-XXXX-XXXXX} | Yes / No | {Update to vX.Y.Z / Replace / Accept risk} |
| {name} | High | {CVE-XXXX-XXXXX} | Yes / No | {Action} |

## Outdated Packages

| Package | Current | Latest | Update Type | Action |
|---------|---------|--------|-------------|--------|
| {name} | {current} | {latest} | Patch / Minor / Major | {Update / Skip / Schedule} |

## Unused Dependencies

| Package | Installed As | Action |
|---------|-------------|--------|
| {name} | dependency / devDependency | Remove / Keep (reason) |

## Major Version Upgrades Needed

| Package | Current | Target | Breaking Changes | Branch |
|---------|---------|--------|-----------------|--------|
| {name} | v{X} | v{Y} | {summary of migration} | chore/upgrade-{name}-v{Y} |

## Decisions & Notes

- {Any decisions made during this audit}
- {Packages accepted with known risks and rationale}
- {Next audit scheduled: YYYY-MM-DD}

## Summary

| Metric | Count |
|--------|-------|
| Total dependencies | {N} |
| Vulnerabilities found | {N} |
| Vulnerabilities fixed | {N} |
| Packages updated | {N} |
| Packages removed | {N} |
| Deferred to next audit | {N} |
