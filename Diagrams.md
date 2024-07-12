# Diagrams

## ERD

```mermaid
erDiagram
    USER {
        int id
        string username
        string email
    }

    REQ-DOC {
        int id
        int user_id
        datetime created_at
        datetime updated_at
    }

    REQ-SECTION {
        int id
        int doc_id
        string section_name
    }

    REQ-SUBSECTION {
        int id
        int section_id
        int parent_section_id
        string subsection_name
    }

    REQ-NODE {
        int id
        int subsection_id
        string req_id
        string title
        string description
        bool is_functional
        PRIORITY priority
        datetime created_at
        datetime updated_at
    }

    REQ-DEPENDENCY {
        int id
        int source_node_id
        int target_node_id
    }

    Test {
        int id
        int req_doc_id
        int req_node_id
        string name
        string description
    }

    USER ||--o{ REQ-DOC : creates
    REQ-DOC ||--o{ REQ-SECTION : contains
    REQ-DOC ||--o{ Test : has
    REQ-SECTION ||--o{ REQ-NODE : contains
    REQ-SECTION ||--o{ REQ-SUBSECTION : contains
    REQ-NODE ||--o{ REQ-DEPENDENCY : has
```