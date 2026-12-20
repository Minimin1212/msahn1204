# Source

Copied from https://github.com/pinshuai/literature-review-skill (MIT License, K-Dense Inc. and pinshuai): SKILL.md, assets, references, scripts, requirements.txt, LICENSE. The worked example and CI files were not copied. No changes were made to the original files.
SKILL.md calls the companion paper-search skill through the original author local path (/Users/shuai/github/paper-search-mcp). That companion (openags/paper-search-mcp) is NOT installed here, so searches fall back to WebSearch and WebFetch as SKILL.md describes.
scripts/verify_citations.py needs doi.org and api.crossref.org (both allowed in the msahn1204 cloud environment; tested with one real and one fake DOI); scripts/generate_pdf.py needs pandoc and xelatex.
