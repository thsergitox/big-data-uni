# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

This is a **complete Hadoop Big Data course environment** with:
- **Docker-based Hadoop labs** (two independent versions: 3.5.0 and 2.10.2)
- **Full coursework**: syllabus, lab manual, student instructions
- **Presentation materials**: Beamer slides with speaker notes and execution guide
- **Research documentation**: bibliographic investigation of MINCETUR dataset

### Lab structure

- **F1 SILABO_262_cc531.pdf**: Official course syllabus (227 KB)
- **labs/labca1/L1-cc531-262.pdf**: Lab 1 assignment manual (127 KB) — students read this
- **labs/labca1/Plantilla201latex/**: LaTeX report template (658 lines compiled, 1.6 MB PDF)
- **labs/labca1/beamer/**: Student presentation slides with speaker notes (798 KB PDF)
- **labs/labca1/referencias/**: Complete bibliographic research (8 documents, 36 verified references)

### Hadoop infrastructure

Each Hadoop environment runs a full HDFS cluster (NameNode + DataNode), YARN (ResourceManager + NodeManager), MapReduce, and JobHistory Server. The environments share ports 8088, 8042, and 19888, so only one can run at a time.
- **Hadoop 3.5.0**: current stable version with modern YARN UI (port 9870)
- **Hadoop 2.10.2**: legacy version for backward compatibility (port 50070)

## Quick start

From the repo root:

```bash
# Start Hadoop 3
cd hadoop3
./scripts/start.sh
./scripts/smoke-test.sh      # validates HDFS and MapReduce with wordcount

# See URLs
# HDFS NameNode:  http://localhost:9870
# YARN:           http://localhost:8088
# NodeManager:    http://localhost:8042
# JobHistory:     http://localhost:19888

# Stop when done
./scripts/stop.sh
```

For Hadoop 2, replace `hadoop3` with `hadoop2` (but deactivate Hadoop 3 first).

## Key commands

From the `hadoop3/` or `hadoop2/` directory:

| Command | Purpose |
| --- | --- |
| `./scripts/start.sh` | Start the Hadoop environment and wait for all services healthy |
| `./scripts/stop.sh` | Stop containers (preserves HDFS volumes) |
| `./scripts/reset.sh` | **Dangerous**: delete containers and ALL HDFS data; requires typing `BORRAR` |
| `./scripts/smoke-test.sh` | Run a simple MapReduce wordcount job to verify the environment works |
| `docker compose ps` | Check service status |
| `docker compose logs --tail=100 <service>` | Stream logs (namenode, datanode, resourcemanager, nodemanager, historyserver) |
| `docker compose exec --user hadoop namenode bash` | Enter a shell in the NameNode container |

### Running MapReduce jobs

```bash
# Interactive mode (Hadoop 3 only)
./hadoop3/scripts/run-job.sh

# With arguments
./hadoop3/scripts/run-job.sh \
  --source Ventas \
  --main SalesCountry.SalesCountryDriver \
  --input Ventas/SalesJan2009.csv \
  --output ventas
```

The script:
1. Compiles all `.java` files in `--source` folder
2. Builds a JAR
3. Uploads input from `--input` to HDFS at `/labs/<output>/input`
4. Clears `/labs/<output>/output` if it exists
5. Runs the job
6. Combines and saves results to `resultados/<output>/resultado.txt` on the host

For multiple MapReduce jobs in sequence, the Driver class must chain them and use intermediate paths derived from the `--output` name.

## Architecture & important details

### Container structure
- All services defined in `hadoop{2,3}/compose.yaml`
- Images: official `hadoop:X.Y.Z` images from Docker Hub
- Volumes: `namenode-data` and `datanode-data` persist HDFS across container restarts
- User inside containers: `hadoop` (unprivileged)

### Ports (cannot overlap between versions)

| Service | Hadoop 3 | Hadoop 2 | What it does |
| --- | --- | --- | --- |
| HDFS NameNode | 9870 | 50070 | Web UI + metadata queries |
| HDFS DataNode | 9864 | 50075 | Block serving |
| YARN ResourceManager | 8088 | 8088 | Job submission + cluster UI |
| YARN NodeManager | 8042 | 8042 | Node metrics |
| JobHistory Server | 19888 | 19888 | Historical job tracking |

### Key HDFS paths in jobs
- Input staging: `/labs/<output>/input` (populated by run-job.sh from host)
- Output location: `/labs/<output>/output` (created by MapReduce)
- Results saved back to host: `resultados/<output>/resultado.txt`

### Java/compilation
- JDK is inside the containers (already installed)
- Compilation happens inside namenode container via run-job.sh
- JAR packaging is automatic via the script
- Main class must be in the format `PackageName.ClassName` (e.g., `SalesCountry.SalesCountryDriver`)

## Testing

Static validation scripts in `/tests/`:

```bash
# Validate both Hadoop 2 and Hadoop 3 compose files and structure
./tests/test-hadoop-environments.sh

# Test the run-job.sh script by running a sample MapReduce job
./tests/test-run-job.sh
```

These check:
- compose.yaml syntax and structure
- Required services (namenode, datanode, resourcemanager, nodemanager, historyserver)
- Correct image pinning and ports
- run-job.sh script behavior

## Lab structure & student materials

### Laboratorio 1 (labca1): MINCETUR Occupancy Indicators

**PDFs for students:**
- **L1-cc531-262.pdf** (127 KB) — Complete lab manual. This is what students read first:
  - Assignment description and objectives
  - Dataset documentation and provenance
  - Required deliverables (report + presentation)
  - Constraints and hints

**Report & presentation:**
- **Plantilla201latex/Template.pdf** (1.6 MB) — Compiled example/template report showing final structure (658 lines of LaTeX)
  - Sections for dataset description, methodology, MapReduce queries, classification, regression, resource monitoring, conclusions
  - BibTeX integration ready (36 verified references in `referencias/referencias.bib`)
- **beamer/beamer.pdf** (798 KB) — Student presentation slides
  - 25 minutes of slides with speaker notes (see `beamer/GUION-PRESENTACION.md`)
  - Execution walkthrough in `beamer/TUTORIAL-EJECUCION.md`

**Research & dataset:**
- **referencias/** — Bibliographic investigation (8 documents):
  - Methodology, findings (schema change 2023→2024, 54% aggregate rows, decimal/encoding quirks)
  - Official sources, Peruvian research, Big Data & ML frameworks, comparative table, presentation bullets, verification notes
  - **referencias.bib**: 36 entries (Tier 1: 15 papers to analyze; Tier 2: 21 contextual citations)
  - **herramientas/**: 3 reproducible Python scripts (no external deps):
    - `descargar_dataset.py` → Download 11 CSV files (2015–2025) from MINCETUR PNDA
    - `perfilar_dataset.py` → Reproduce the 3 main dataset findings
    - `verificar_dois.py` → Validate DOI against Crossref

### Laboratorio 2 (Ventas example):
- **Ventas/** — Ready-to-run MapReduce example (85 lines Java, sales CSV data)
  - SalesCountryDriver.java, SalesMapper.java, SalesCountryReducer.java
  - Executable via `./hadoop3/scripts/run-job.sh --source Ventas --main SalesCountry.SalesCountryDriver --input Ventas/SalesJan2009.csv --output ventas`

### Course documentation:
- **F1 SILABO_262_cc531.pdf** (227 KB) — Official syllabus for CC531 Big Data Analysis course
- **docs/hadoop/** — 1031 lines of conceptual guides (fundamentals, HDFS, YARN, MapReduce, operations, use cases)
- **docs/superpowers/specs/** — Design & implementation specifications (453 lines):
  - `2026-09-02-hadoop-docker-environments-design.md` — Architecture decisions
  - `2026-09-22-labca1-ocupabilidad-design.md` — Lab 1 design rationale and data engineering challenges

## Troubleshooting

| Issue | Check |
| --- | --- |
| Port already in use | Deactivate the other Hadoop version: `cd ../hadoopX && ./scripts/stop.sh` |
| Service unhealthy | `docker compose ps` and `docker compose logs --tail=200` |
| Memory pressure | Close other containers; Hadoop needs ~4 GB free |
| HDFS still has stale data | Use `./scripts/reset.sh` (destructive) |

## Student workflow for Lab 1

Students follow this sequence:

1. **Read the assignment**: `labs/labca1/L1-cc531-262.pdf`
2. **Understand the data**: Review `labs/labca1/referencias/02-hallazgos.md` and `04-fuentes-peruanas.md`
3. **Prepare environment**: Follow this CLAUDE.md — start Hadoop, run smoke-test
4. **Download dataset**: Run `cd labs/labca1/referencias && python3 herramientas/descargar_dataset.py`
5. **Develop MapReduce jobs**: Java code in `labs/labca1/` (student creates this; Template.tex shows structure)
6. **Run each query**: Use `./hadoop3/scripts/run-job.sh --source <folder> --main <MainClass> --input <input> --output <name>`
7. **Write report**: Fill in `labs/labca1/Plantilla201latex/Template.tex` with results and analysis
8. **Prepare presentation**: Use `labs/labca1/beamer/` as template; study `GUION-PRESENTACION.md` for structure

### Key student files to modify:

- `labs/labca1/` — Create folders with Java source files for each MapReduce job
- `labs/labca1/Plantilla201latex/Template.tex` — Fill in report sections (keep the bibliography reference to `Bibliog.bib` and `../referencias/referencias.bib`)
- `labs/labca1/beamer/` — Create student's own presentation (beamer.tex + figures)

### Files students should NOT modify:

- Anything in `referencias/` — this is immutable research scaffolding
- Docker files (`compose.yaml`, `scripts/`) — infrastructure is fixed
- `hadoop{2,3}/` — only use via `run-job.sh`

## Common patterns

### Manual HDFS operations
```bash
docker compose exec --user hadoop namenode bash
# Inside the container:
hdfs dfs -ls /
hdfs dfs -mkdir -p /user/hadoop/datos
hdfs dfs -put local-file /user/hadoop/datos/remote-file
hdfs dfs -cat /user/hadoop/datos/remote-file
hdfs dfs -rm /user/hadoop/datos/remote-file
exit
```

### Manual MapReduce execution (without run-job.sh)
```bash
docker compose exec --user hadoop namenode bash
# Inside:
hdfs dfs -mkdir -p /laboratorio/entrada
hdfs dfs -put -f /tmp/numeros.txt /laboratorio/entrada/
EXAMPLES_JAR="$(find /opt/hadoop/share/hadoop/mapreduce -name 'hadoop-mapreduce-examples-*.jar' | head -n 1)"
hadoop jar "$EXAMPLES_JAR" wordcount /laboratorio/entrada /laboratorio/salida
hdfs dfs -cat /laboratorio/salida/part-r-00000
```

### Monitoring jobs
Open http://localhost:8088 (YARN ResourceManager) to see running jobs, or http://localhost:19888 (JobHistory Server) after the job completes.
