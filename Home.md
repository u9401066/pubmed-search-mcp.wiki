# PubMed Search MCP Wiki

This wiki is a GitHub-native mirror of the main documentation set. The full
interactive documentation site remains the preferred reading surface:

- **Docs Site**: https://u9401066.github.io/pubmed-search-mcp/
- **Repository**: https://github.com/u9401066/pubmed-search-mcp

## Start Here

- [Team preview capability inventory](Documentation-Map#capability-inventory)
- [User Guide](User-Guide): practical workflows for search, PICO, full text, exports, local notes, and pipelines
- [使用者指南](User-Guide.zh-TW): 繁體中文使用者工作流
- [Advanced Research Workflows](Advanced-Research-Workflows): research timeline/chronicle, Open-i image search, uploaded-image handoff, and persistent query memory
- [進階研究工作流](Advanced-Research-Workflows.zh-TW): 研究脈絡時間軸、Open-i 圖片搜尋、上傳圖片 handoff、持久化 query memory
- [Developer Guide](Developer-Guide): DDD boundaries, tool registration, docs generation, validation, and release hygiene
- [開發者指南](Developer-Guide.zh-TW): 繁體中文開發者指南

## Reference Pages

- [Publication and Citation](Publication): manuscript, evidence, bibliography and proposed evaluation
- [Tools Usage Guide](Tools-Usage-Guide) / [工具使用指南](Tools-Usage-Guide.zh-TW)
- [Pipeline Tutorial](Pipeline-Tutorial) / [Pipeline 教學](Pipeline-Tutorial.zh-TW)
- [Unified Search Architecture](Unified-Search-Architecture) / [Unified Search 架構](Unified-Search-Architecture.zh-TW)
- [Tool Quality Audit](Tool-Quality-Audit) / [工具品質稽核](Tool-Quality-Audit.zh-TW)
- [Architecture](Architecture)
- [Quick Reference](Quick-Reference)
- [Source Contracts](Source-Contracts)
- [Semantic Scholar Data Plane](Semantic-Scholar-Data-Plane)
- [OpenAlex Search And Data Plane](OpenAlex-Search-And-Data-Plane)
- [ClinicalKey AI Boundary](ClinicalKey-AI-Boundary)
- [BioMCP Architecture Analysis](BioMCP-Architecture-Analysis)
- [Troubleshooting](Troubleshooting)
- [Deployment](Deployment)

## Maintenance

These pages are generated from canonical Markdown files in the repository.
Update the source docs first, then run:

```bash
uv run python scripts/build_github_wiki.py --output /path/to/wiki
```
