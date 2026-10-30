
## Genome Annotation - November 5, 2026

***

Next up, we'll be looking at predicting functional elements of the genome! 

***

<details><summary> Containers: An Alternative to Conda </summary>

### Containers: An Alternative to Conda

<img width="718" height="520" alt="image" src="https://github.com/user-attachments/assets/2a51b73e-8757-474e-bf14-ff92649bd45f" />
********

1. Some software isn't hosted (or maintained) as a conda environment. Oftentimes, these tools will be maintained as either a docker container. However, to actually use Docker, you must have `sudo` access, which we do not have on ISAAC-NG.

2. To circumvent this issue, we'll be using `apptainer` (formerly known as `singularity`). Singularity still exists, but they are now two different pieces of software. 

3. So, let's install an `apptainer` environment with `conda`. 
```
conda create -n apptainer apptainer

# Now activate your apptainer environment.
conda activate apptainer
```

4. Great, now let's download a software "image" (which 

</p>
</details>

***

