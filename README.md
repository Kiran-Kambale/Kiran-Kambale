<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,100:336791&height=190&section=header&text=Kiran%20Kambale&fontSize=48&fontColor=ffffff&fontAlignY=38" width="100%" alt="Kiran Kambale" />

### PostgreSQL Database Engineer · L2/L3 Production Support · High Availability & Reliability

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=18&duration=3000&pause=900&color=4A90C2&center=true&vCenter=true&width=600&lines=Diagnosing+production+PostgreSQL+incidents;Patroni+%C2%B7+pgBackRest+%C2%B7+PITR+%C2%B7+Upgrades;Evidence+first%2C+then+root+cause" alt="Diagnosing production PostgreSQL incidents. Patroni, pgBackRest, PITR, upgrades. Evidence first, then root cause." />

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/kiran-kambale-69b963188)
[![Docs](https://img.shields.io/badge/DBA_Tutorials-Read-336791?style=for-the-badge&logo=readthedocs&logoColor=white)](https://pgsql-sphinx-docs.readthedocs.io/en/latest/)
[![Email](https://img.shields.io/badge/Email-Write-334155?style=for-the-badge&logo=gmail&logoColor=white)](mailto:kambalekiran102@gmail.com)

</div>

## About me

I’m a PostgreSQL engineer in Pune, India, with nearly 4 years in database administration and production support. I currently work as a Database Support Engineer at **CYBERTEC**, helping customers investigate incidents and keep their databases recoverable and available.

When something breaks, I start with the evidence: wait events, locks, WAL, replication slots, query plans and OS metrics. Then I fix the cause and write it down.

## Production impact

| 100+ | ~30% | Sole DBA |
|:---:|:---:|:---:|
| production incidents resolved within SLA | faster mean resolution through structured RCA | across dev, staging and production at a financial-services company |

## What I work on

| Area | In practice |
|---|---|
| **Incident response** | P1/P2 triage, disk-full events, WAL and slot bloat, blocking, deadlocks, connection exhaustion |
| **Performance** | `EXPLAIN (ANALYZE, BUFFERS)`, `pg_stat_statements`, indexing, vacuum and memory tuning |
| **High availability** | Patroni with etcd, streaming and logical replication, switchover testing, PgBouncer, HAProxy |
| **Recovery** | pgBackRest, WAL-G, WAL archiving, PITR and recovery drills |
| **Upgrades** | `pg_upgrade` and logical replication cutovers, including v14 to v17 |

## Toolbox

<img src="https://skillicons.dev/icons?i=postgres,linux,redhat,ubuntu,bash,python,nodejs,docker,kubernetes,aws,azure,prometheus,grafana,git" alt="PostgreSQL, Linux, Red Hat, Ubuntu, Bash, Python, Node.js, Docker, Kubernetes, AWS, Azure, Prometheus, Grafana, Git" />

- **Core:** PostgreSQL 9–17, SQL, PL/pgSQL, Patroni, etcd, PgBouncer, pgBackRest, WAL-G, pgBadger, pg_repack
- **Platforms:** RHEL, Ubuntu, AWS (RDS, EC2), Azure Database for PostgreSQL, CloudNativePG on Kubernetes, Docker
- **Monitoring:** Prometheus, Grafana, Zabbix, Nagios, pgActivity
- **Also used:** Pgpool-II, HAProxy, SymmetricDS with MS SQL Server, `postgres_fdw`, `redis_fdw`, Oracle connectivity from Node.js, Python

## Featured projects

### [PostgreSQL Incident Intelligence (DB Incident Replay)](https://github.com/Kiran-Kambale/postgresql-incident-intelligence)

A flight recorder and investigation workspace for PostgreSQL incidents. It records what the database was doing, so you can work out what happened and in what order.

`Python` `FastAPI` `psycopg 3` `SQLite` `PostgreSQL`

- Root vs. direct blocker graph, query trends, vacuum/XID and replication slot analysis
- Evidence-linked incident timeline with Markdown and JSON reports
- Read-only by design: it suggests next steps and never executes them
- Live-tested on PostgreSQL 16; demo mode runs without a database

### [PostgreSQL DBA Documentation](https://github.com/Kiran-Kambale/pgsql-Sphinx-docs)

My Sphinx library on administration, SQL, upgrades, backup and recovery, and incident investigation. [Read it online](https://pgsql-sphinx-docs.readthedocs.io/en/latest/).

## Currently exploring

Vector search with **pgvector** and what it takes to run it in production. See my [learning roadmap](https://github.com/Kiran-Kambale/pgvector-lab).

## GitHub activity

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=Kiran-Kambale&show_icons=true&theme=tokyonight&hide_border=true" alt="Kiran’s GitHub statistics" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Kiran-Kambale&layout=compact&theme=tokyonight&hide_border=true" alt="Most used languages" />

<img src="https://github-readme-activity-graph.vercel.app/graph?username=Kiran-Kambale&theme=tokyo-night&hide_border=true" width="100%" alt="Kiran’s contribution activity graph" />

</div>

---

<div align="center">

**A backup is only proven when you’ve restored it.**
© 2026 Kiran Kambale. Please don’t reuse without permission.

</div>
