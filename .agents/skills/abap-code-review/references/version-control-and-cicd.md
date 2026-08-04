# Version Control & CI/CD (abapGit)

## abapGit Serialization Hygiene
- **`.abapgit.xml`**: Verify `MASTER_LANGUAGE`, `STARTING_FOLDER`, `FOLDER_LOGIC`, `IGNORE`, and `REQUIREMENTS` at the repository root before endorsing an abapGit-managed package.
- **FOLDER_LOGIC**: `PREFIX` strips the package prefix (`Z_PKG_SUB` under `Z_PKG` → `sub/`); `FULL` maps full package names to folders. Flag mismatches that scatter objects across folders.
- **Object-type support**: Serialization/deserialization requires abapGit support for each object type. Flag custom or unsupported object types that break clone or push.

## Transport vs Git Workflows
- **Hybrid (recommended)**: Develop in DEV, commit to Git with abapGit, then move to QAS/PRD via transport requests. Git is the source of truth and backup.
- Flag code where the deployment path contradicts the stated strategy, especially unversioned production objects (changes never committed to Git).

## Branching
- **Trunk-based**: Keep `main` stable and deployable. Create short-lived feature and bugfix branches; merge via pull requests with code review. One SAP system per branch for development.

## CI/CD Quality Gates
- **abaplint**: Run in the pipeline (e.g., `niclas-timm/abaplint-action`). Configure `abaplint.json` with `"errorNamespace": "^(Z|Y|LCL_|LIF_)"` so customer code is linted and SAP namespace errors are filtered.
- **ATC**: Add ABAP Test Cockpit cloud-readiness and functional checks as pipeline gates alongside abaplint.
- Recommend a lint/ATC gate in the review whenever a repository lacks CI coverage.

## References
- abapGit Documentation: https://docs.abapgit.org/
- abapGit GitHub: https://github.com/abapGit/abapGit
- abaplint: https://abaplint.org/
