# Diagrams

## ERD

```mermaid
erDiagram
    USER {
        int id
        str email
        str password
        date created_at
    }

    PROJECT {
        int id
        int founder_id
        str title
        str description
        date created_at
        date updated_at
    }

    PROJECT_MEMBER {
        int id
        int project_id
        int user_id
        ROLE_ENUM role
    }

    DOCUMENT {
        int id
        int project_id
        str title
        str description
    }

    DOCUMENT_PAT {
        int id
        int document_id
        int user_id
        str pat
    }

    MODULE {
        int id
        int object_id
        int document_id
        str module_name
    }

    FEATURE {
        int id
        int object_id
        int module_id
        str feature_name
    }

    REQUIREMENT-NODE {
        int id
        int object_id
        int feature_id
        str title
        str description
        PRIORITY_ENUM priority
    }

    REQUIREMENT_PREREQUISITE {
        int id
        int requirement_id
        int prerequisite_id
    }

    TEST-NODE {
        int id
        int object_id
        int req_node_id
        str name
        str purpose
        TEST_STATUS_ENUM status
    }

    OBJECT {
        int id
        int author_id
        date created_at
        date updated_at
        bool is_deleted
    }

    ACTIVITY {
        int id
        int user_id
        date created_at
        bool is_rollbacked
        ACTIVITY_TYPE_ENUM activity_type
    }

    CREATE-ACTIVITY {
        int id PK
        int activity_id FK
        int parent_object FK
        int child_object FK
    }

    UPDATE-ACTIVITY {
        int id PK
        int changed_object_id FK
        str attr_name
        str attr_type
        str pre_val_str
        str cur_val_str
    }

    DELETE-ACTIVITY {
        int id PK
        int activity_id FK
        int parent_object FK
        int child_object FK
    }

    PROJECTCHAT {
        int id
        int project_id
    }

    CHATMEMBER {
        int id
        int chat_id
        int user_id
        int last_read_chat_id
    }

    CHATMESSAGE {
        int id
        int chat_id
        int author_id
        str content
        date timestamp
        int reads
    }

    BUILD_INFO {
        int id
        int document_id FK
        str build_name
        date created_at
        BUILD_TYPE_ENUM build_type
        str builded_json
    }

USER ||--o{ PROJECT : founds
USER ||--o{ PROJECT_MEMBER : is
USER ||--o{ ACTIVITY : performs
USER ||--o{ OBJECT : authors

PROJECT ||--o{ PROJECT_MEMBER : has
PROJECT ||--o{ DOCUMENT : contains

DOCUMENT ||--o{ DOCUMENT_PAT: "has"
DOCUMENT ||--o{ MODULE : contains
DOCUMENT ||--o{ BUILD_INFO: "builds"

MODULE ||--o{ FEATURE : contains

FEATURE ||--o{ REQUIREMENT-NODE : contains

REQUIREMENT-NODE ||--o{ REQUIREMENT_PREREQUISITE : "has prerequisite"
REQUIREMENT-NODE ||--o{ TEST-NODE : "is tested by"

OBJECT ||--|| MODULE : represents
OBJECT ||--|| FEATURE : represents
OBJECT ||--|| REQUIREMENT-NODE : represents
OBJECT ||--|| TEST-NODE : represents

ACTIVITY ||--|| OBJECT : "acts on"

PROJECT ||--o{ PROJECTCHAT : "has chat"

PROJECTCHAT ||--o{ CHATMEMBER : "has member"
PROJECTCHAT ||--o{ CHATMESSAGE : "contains message"

CHATMEMBER ||--o{ CHATMESSAGE : "last read"

ACTIVITY ||--|| CREATE-ACTIVITY : "creates"
ACTIVITY ||--|| UPDATE-ACTIVITY : "updates"
ACTIVITY ||--|| DELETE-ACTIVITY : "deletes"
```