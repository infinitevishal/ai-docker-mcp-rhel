This project demonstrates an advanced DevOps workflow leveraging *
Model Context Protocol (MCP)** and **Cursor AI** to provision, deploy, and manage a multi-container environment via natural language. The entire environment is orchestrated inside a **Red Hat Enterprise Linux (RHEL 9)** Virtual Machine on VMware.
[ Cursor AI Chat ] ──> [ Docker MCP Server ] ──> [ Local Unix Socket ] ──> [ Docker Engine (RHEL) ] ──> [ Postgres + Adminer Stack ]
## 🛠️ Tech Stack
* **OS:** Red Hat Enterprise Linux 9 (RHEL 9) on VMware
* **AI Tooling:** Cursor AI Editor + Model Context Protocol (MCP)
* **Containerization:** Docker Engine & Docker Compose
* **Database & Management:** PostgreSQL 16 & Adminer Web UI

## 🚀 Repository Structure
```text
├── .cursor/
│   └── mcp.json          # Workspace MCP server configuration
├── docker-compose.yml    # Multi-container PostgreSQL and Adminer stack
└── README.md             # Project documentation
💡 Lessons Learned
Docker Embedded DNS Resolution: Solved communication blocks between web interfaces and databases by aligning precise YAML service definitions with runtime configuration parameters (my-db).

Systemd & Unix Sockets: Managed secure permissions on /var/run/docker.sock to enable seamless non-root/external tool orchestration.
EOF
