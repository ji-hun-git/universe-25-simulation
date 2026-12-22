# Security Policy

## Reporting a vulnerability

If you find a security issue in the Python simulation engine, CLI scripts, or the local viewer server, please report it privately rather than opening a public issue:

- Use GitHub's private vulnerability reporting on this repository, or
- Email **chaejihun@kaist.ac.kr** with a concise description and reproduction steps.

## Scope

- The local viewer (`viewer/`) is intended to be served on `127.0.0.1` only and should not be exposed directly to untrusted networks.
- Simulation configuration files (YAML/JSON) and Parquet outputs are treated as local research artifacts; please report any unsafe deserialization or path-handling bugs you discover.
