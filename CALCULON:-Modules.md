In order to use specific programs in your job (e.g. R, Python, PLINK, SNPTEST, etc.) you need to load modules inside your script before your commands.

First, check if the program you need to use is already installed in the UTM HPC Cluster by typing on the main node: `module avail`

This will output a list of all the programs already installed. If your program is not there, you can open a UTM IT ticket to ask to be installed. You should not install any programs yourself.

If the program is in the list, then you can already load it and use it in your job, by typing: `module load python/version3.0` for example.
After loading the module, you can use the command to run this program as you would normally do it.

**Important:**

Remember to never load modules in the main node and only within your scripts!