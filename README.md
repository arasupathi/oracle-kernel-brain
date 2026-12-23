# Oracle Kernel Brain — Interactive Architecture & Internals Visualizer (19c / 26ai)

**Live Interactive Explorer:** https://arasupathi.github.io/oracle-kernel-brain/

An independent, single-file, zero-dependency interactive visualizer mapping **64 Oracle Database components across 11 architectural domains wired by 125 directed causal relationships** — built for Oracle DBAs, architects, and performance engineers.

## Interactive Modes

1. **Connected 3D Kernel Brain:** Orbit all 11 domains (Linux OS/SAN/Network, Grid Infrastructure/ASM, RAC Cache Fusion, SGA/PGA Memory, Concurrency/ASH, Storage/Redo/Undo, Multitenant CDB/PDB & 26ai, SQL/CBO, Data Guard/ADG, Exadata Smart Storage/RDMA, and RMAN/Flashback/GoldenGate) with 8 animated execution and failure pathways.
2. **Focus Circuit View:** Isolate any single component in a clean 3-column wiring diagram (**Incoming Triggers → Selected Component → Outgoing Effects**) with exact relationship labels printed directly on every wire.
3. **A → B Causal Path Finder:** Pick any two Oracle components (for example, *Linux HugePages → SMON Crash Recovery* or *SAN Redo LUN → RAC LMSn*) and trace the shortest causal chain connecting them.
4. **2D Architectural Lobes:** Non-overlapping 11-domain swimlane layout with focused on-wire labels.
5. **Live Fault-Propagation Simulator (19c vs. 26ai):** Toggle Linux HugePages off, spike SAN Redo `w_await`, inject Data Guard `SYNC` WAN latency, or simulate literal SQL storms — and watch `PageTables` RAM, `log file sync`, `TX` enqueues, and Global Cache latency cascade in real time.
6. **8 KB Data Block Byte-Level X-Ray:** Step through `Clean → UPDATE (ITL + 1-byte Row Lock) → Fast COMMIT → Pure SELECT (Delayed Block Cleanout 4.1) → Torn Write (ORA-01578 Tail Check mismatch)`.

## Run Locally (100% Offline)

Clone or download `index.html` and open it directly in any modern browser — no build step, no server, and no external CDN dependencies required.

---

*Disclaimer: Independent personal educational project built for Oracle DBA architecture and internals learning using synthetic simulations only. Not affiliated with or endorsed by Oracle Corporation. Oracle®, Exadata, and Data Guard are registered trademarks of Oracle Corporation.*
