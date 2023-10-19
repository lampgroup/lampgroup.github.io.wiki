```
SLURM example for Karolina
#!/bin/sh
#SBATCH --account OPEN-28-68
#SBATCH --partition qgpu
#SBATCH --nodes 1
#SBATCH --gpus 8
#SBATCH --time 48:00:00
#SBATCH --job-name sst2 
#SBATCH --array 1-7:2
#SBATCH --output logs/sst2-%A_%a.out

cd $SLURM_SUBMIT_DIR # The path where this script was submitted from

echo $CUDA_VISIBLE_DEVICES # Prints the number of visible GPUs
echo $(date +"%Y-%m-%d %T") # Prints time and date 

source /scratch/project/open-28-68/installs/miniconda3/etc/profile.d/conda.sh # Path to your conda install
conda activate activate /scratch/project/open-28-68/envs/testpixel_env # Path to your conda env 
# Specify version of CUDA and GCC to use with conda env 
ml CUDA/11.7.0 
ml GCC/8.3.0
```

    --account specifies the account on Karolina. Change to your own account
    --partition  sets the queue and must be one that the account has access to
    --nodes  number of nodes needed for the job
    --gpus  number of GPUs needed for the job
    --time  how long the job is allowed to run for before it gets terminated
    --job-name  for you to tell your jobs apart
    --array  in case you want to submit an array of jobs. The value is then accessed with $SLURM_ARRAY_TASK_ID .  Example : export LR=${SLURM_ARRAY_TASK_ID}e-5  but can also be use in a lookup, etc.
    --output  where the output from the job is saved. Adding -%A_%a  adds JOBID (%A) and array ID (%a) to the file name

More info on submitting jobs to Karolina can be found here https://docs.it4i.cz/general/karolina-slurm/