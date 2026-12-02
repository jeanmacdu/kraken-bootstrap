# Lab 3b

1. Commit `deploy …` dans `deployments` : `c8dafa5d05c6d0d4d0ec3311e3f7897a52731998` (premier DAG poussé par kraken-bot après la fusion du manifeste)
2. Run Airflow `success` : `manual__2026-12-01T14:59:22.360141+00:00` (DAG `kraken-bootstrap`, logs : `Écrit : output/stations.parquet`)
3. Commit de rollback dans `kraken-bootstrap` : `f8549752be68100af8b6786405d4804a1360eb63` (`git revert` du changement de schedule, fusionné par la PR #7)
