Welcome to the Releases-Board wiki!
## 📦 Releases Board

현재 브랜치별 작업 현황 및 `main` 통합 상태입니다.

```mermaid
gitGraph
    commit id: "Init"
    
    branch V1-DEV1
    branch V2-DEV2
    branch V3-PEV
    
    checkout V1-DEV1
    commit id: "V1-feat"
    commit id: "V1-fix" tag: "TAG_V1"
    
    checkout main
    merge V1-DEV1 id: "Merge_V1"
    
    checkout V2-DEV2
    commit id: "V2-feat"
    commit id: "V2-QA" tag: "TAG_V2"
    
    checkout main
    merge V2-DEV2 id: "Merge_V2"
    
    checkout V3-PEV
    commit id: "V3-POC" tag: "TAG_V3"
    
    checkout main
    merge V3-PEV id: "Merge_V3"