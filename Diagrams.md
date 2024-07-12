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
    }

    REQ-DEPENDENCY {
        int id
        int source_node_id
        int target_node_id
    }

    TEST {
        int id PK
        int object_id FK
        int req_doc_id FK
        int req_node_id FK
        string name
        string description
    }

    OBJECT {
        int id PK
        datetime created_at
        datetime updated_at
    }

    ACTIVITY {
        int id PK
        int parent_id FK
        int target_id FK
        ACTION action
        datetime created_at
    }

    USER ||--o{ REQ-DOC : creates
    REQ-DOC ||--o{ REQ-SECTION : contains
    REQ-DOC ||--o{ TEST : has
    REQ-SECTION ||--o{ REQ-NODE : contains
    REQ-SECTION ||--o{ REQ-SUBSECTION : contains
    REQ-NODE ||--o{ REQ-DEPENDENCY : has
    USER ||--|| OBJECT : owns
    REQ-DOC ||--|| OBJECT : owns
    REQ-SECTION ||--|| OBJECT : owns
    REQ-SUBSECTION ||--|| OBJECT : owns
    REQ-NODE ||--|| OBJECT : owns
    TEST ||--|| OBJECT : owns
    ACTIVITY ||--o{ OBJECT : targets

```