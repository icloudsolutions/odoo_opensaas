# odoo_opensaas

graph TD
    %% Style
    classDef frontend fill:#a3d8f4,stroke:#0366d6,stroke-width:2px,color:#0366d6
    classDef orchestration fill:#f7c59f,stroke:#d46a0f,stroke-width:2px,color:#d46a0f
    classDef infra fill:#a1c490,stroke:#3b6b22,stroke-width:2px,color:#3b6b22
    classDef monitoring fill:#f4e285,stroke:#b38b00,stroke-width:2px,color:#b38b00
    classDef external fill:#d3d3d3,stroke:#7a7a7a,stroke-width:1px,color:#555

    %% Nodes
    Client[Client Web Browser]
    Portal[Odoo SaaS Portal App]
    API[API Integration Layer<br/>(Odoo RPC/REST calls)]
    AWX[Ansible Tower / AWX<br/>Orchestration Engine]
    Runbot[Runbot CI/CD<br/>Build & Push Images]
    Registry[Docker Registry<br/>Image Storage]

    Cluster[Docker/Kubernetes Cluster]

    OdooContainer[Odoo Instance<br/>(custom config per client)]
    PostgresContainer[PostgreSQL Container]
    RedisContainer[Redis Container]
    WebSSHContainer[WebSSH Service<br/>(ttyd or wetty)]
    JupyterLabContainer[JupyterLab<br/>(Python & Data Science)]

    Nginx[Nginx Reverse Proxy<br/>SSL Certbot / Let’s Encrypt]

    MonitoringStack[Monitoring Stack<br/>Prometheus + Grafana + Loki]

    BackupSystem[Backup System<br/>DB + Filestore]

    DNS[DNS Provider]
    EmailService[Email Service]

    IdP[Identity Provider<br/>(Keycloak / Okta)]

    %% Edges
    Client -->|Login / UI| Portal
    Portal -->|API Calls (RPC/REST)| API
    API --> AWX
    Runbot --> Registry
    AWX -->|Uses images| Registry
    AWX -->|Deploys / Configures| Cluster

    Cluster -->|Hosts| OdooContainer
    Cluster --> PostgresContainer
    Cluster --> RedisContainer
    Cluster --> WebSSHContainer
    Cluster --> JupyterLabContainer

    Client -->|HTTPS (domains, certs)| Nginx
    Nginx --> Cluster

    MonitoringStack --> Cluster
    BackupSystem --> Cluster

    Portal -->|Manage DNS records| DNS
    Portal -->|Send emails| EmailService
    Portal -->|SSO Auth| IdP
    Client -->|SSO Auth| IdP
    Portal -->|Auth tokens| WebSSHContainer
    Portal -->|Auth tokens| JupyterLabContainer

    %% Classes
    class Client frontend
    class Portal frontend
    class API orchestration
    class AWX orchestration
    class Runbot orchestration
    class Registry orchestration
    class Cluster infra
    class OdooContainer infra
    class PostgresContainer infra
    class RedisContainer infra
    class WebSSHContainer infra
    class JupyterLabContainer infra
    class Nginx infra
    class MonitoringStack monitoring
    class BackupSystem monitoring
    class DNS external
    class EmailService external
    class IdP external
