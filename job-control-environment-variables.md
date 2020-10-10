The file is /srv/sirepo_job_supervisor/env and I modified it as follows:
You can set Nd (N days), S, M:S, H:M:S
1. Analysis is the max time to post process a report

`export 'SIREPO_JOB_SUPERVISOR_MAX_SECS_ANALYSIS=10:0'`

2. Parallel is how long a "Start Simulation" jobs can run for

`export 'SIREPO_JOB_SUPERVISOR_MAX_SECS_PARALLEL=3d'`

3. Sequential is length of an implicitly started simulation

`export 'SIREPO_JOB_SUPERVISOR_MAX_SECS_SEQUENTIAL=1d'`
