# PubMed Search MCP Wiki

This wiki is a GitHub-native mirror of the main documentation set. The full
interactive documentation site remains the preferred reading surface:

- **Docs Site**: https://u9401066.github.io/pubmed-search-mcp/
- **Repository**: https://github.com/u9401066/pubmed-search-mcp

## Start Here

- [User Guide](User-Guide): practical workflows for search, PICO, full text, exports, local notes, and pipelines
- [使用者指南](User-Guide.zh-TW): 繁體中文使用者工作流
- [Developer Guide](Developer-Guide): DDD boundaries, tool registration, docs generation, validation, and release hygiene
- [開發者指南](Developer-Guide.zh-TW): 繁體中文開發者指南

## Reference Pages

- [Tools Usage Guide](Tools-Usage-Guide) / [工具使用指南](Tools-Usage-Guide.zh-TW)
- [Pipeline Tutorial](Pipeline-Tutorial) / [Pipeline 教學](Pipeline-Tutorial.zh-TW)
- [Architecture](Architecture)
- [Quick Reference](Quick-Reference)
- [Source Contracts](Source-Contracts)
- [Troubleshooting](Troubleshooting)
- [Deployment](Deployment)

## Maintenance

These pages are generated from canonical Markdown files in the repository.
Update the source docs first, then run:

```bash
uv run python scripts/build_github_wiki.py --output /path/to/wiki
```
