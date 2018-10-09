[SLURM](https://slurm.schedmd.com/overview.html) is a workload manager that will distribute jobs across a specified cluster environment. It understands how to control an MPI-aware job via `mpirun` and hence also via `mpicasa`. In principle this means that SLURM should be able to schedule and manage a CASA job that is running across a cluster.

Following is a "practical" definition of some SLURM keywords that should help clarify how to best to allocate resources.

__task__ : A "task" by SLURM's definition is what one would usually call a "process" on a regular computer. Similar to a process, a task has it's own memory allocation that it does not share with other tasks. Each task is then operated on independently via MPI. This also means a more _fine-grained_ parallelism can be employed per task, by using multiple threads (_e.g._ via openMP) to work on a single task.

__--cpus-per-task__ : Defines the number of CPUs to dedicate to a single task. If each task can take advantage of multiple threads, setting this value to more than one can speed things up further (_e.g.,_ `tclean` in CASA is parallelised across openMP and MPI)

__--mem-per-cpu__ : The RAM dedicated to each CPU in the node. At the moment, the IDIA cluster is set to 4096MB per CPU. If a job is running out of memory, setting this to a larger value can help. Alternatively, as mentioned above if the task can take advantage of more threads, it may be preferable to set `--cpus-per-task` instead.

__-m/--distribution__ : This controls how the tasks are allocated across the requested nodes. The sbatch `man` page has a very good explanation on the various modes available.



------

# Using SLURM and CASA

Running CASA through SLURM requires calling CASA via `mpicasa`. CASA understands how to use `mpi` on tasks that are optimised for `mpi` (such as `flagdata`, `tclean`, `setjy`, and `applycal`) while operating as per usual on tasks that are not `mpi` aware (like `gaincal`). Ideally, the only change to an existing script would be to add a call to `partition` at the top. Below are some notes on tasks.

__partition__: In order to run across a cluster the `partition` task needs to be called prior to running any other tasks. `partition`  [creates a multi-measurement set](https://casa.nrao.edu/docs/TaskRef/partition-task.html) (MMS) that is a collection of multiple SUBMS's, each of which will be operated upon as a task in SLURM. By default CASA will split the MS along the spectral window (`spw`) axis, and across scans. The number of SUBMSes created can be specified in `partition`, however it seems that specifying a number larger than what CASA would decide leads to some strangeness with the metadata (and a failure of tasks that operate on the MMS). 


__tclean__: In order to run across a cluster, `parallel=True` should be specified in `tclean`. However, if `savemodel='modelcolumn'` is also specified, it triggers some kind of a race condition between the different nodes where they are competing for write access, and the task crashes. So setting `savemodel='virtual'` or `savemodel='none'` are the only options that work. Both the `makePSF` step and the minor cycles of deconvolution are openMP aware, and can exploit additional resources specified via `--cpus-per-task` in the SLURM `sbatch` file.