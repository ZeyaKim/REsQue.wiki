# Diagrams

## ERD

```mermaid
erDiagram
    USER {
        int id
        int object_id FK
        string username
        string email
    }

    REQ-DOC {
        int id
        int object_id FK
        int user_id
        datetime created_at
        datetime updated_at
    }

    REQ-SECTION {
        int id
        int object_id FK
        int doc_id
        string section_name
    }

    REQ-SUBSECTION {
        int id
        int object_id FK
        int section_id
        int parent_section_id
        string subsection_name
    }

    REQ-NODE {
        int id
        int object_id FK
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

    TEST {
        int id
        int object_id FK
        int req_doc_id
        int req_node_id
        string name
        string description
    }

    OBJECT {
        int id PK
    }

    ACTIVITY {
        int id
        int parent_id
        int target_id
        ACTION action
        int created_at
    }

    USER ||--o{ REQ-DOC : creates
    REQ-DOC ||--o{ REQ-SECTION : contains
    REQ-DOC ||--o{ TEST : has
    REQ-SECTION ||--o{ REQ-NODE : contains
    REQ-SECTION ||--o{ REQ-SUBSECTION : contains
    REQ-NODE ||--o{ REQ-DEPENDENCY : has
    USER ||--o{ OBJECT : owns
    REQ-DOC ||--o{ OBJECT : owns
    REQ-SECTION ||--o{ OBJECT : owns
    REQ-SUBSECTION ||--o{ OBJECT : owns
    REQ-NODE ||--o{ OBJECT : owns
    TEST ||--o{ OBJECT : owns
    ACTIVITY ||--o{ OBJECT : targets

```