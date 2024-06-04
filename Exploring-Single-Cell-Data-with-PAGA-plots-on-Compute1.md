

I am writing a quick tutorial of how I generated PAGA plots for DLBCL atlas project. I was hoping to give a very detailed tutorial on how I might use compute1 for 

### Outline

1. Introduction
2. Log into the computing cluster
    - Familiarize yourself with the Space
    - Setting up your working environment
3. Using a Docker
    - Using a docker in an interactive session
    - Submitting a job on Compute1
4. Running a jupyter notebook on compute1
    - Creating a TMUX session
    - Using the python jupyter notebook docker
5. Danger Zone Commands (deleting files

### Notes

- I used AI to generate some definitions for these things, I have marked those kinda high level definitions in *italics,* don’t worry about them too much if they don’t make sense right now, that will come with time
- I have marked “important terms” in pink (i don’t know to make finding things easier?)

## Log into the computing cluster

1. Open your terminal
2. Login to the computing cluster
`ssh USERNAME@compute1-client-1.ris.wustl.edu`
type your password and then you are in storage1 (compute1, storage1, and cluster are all terms that can be used for this thing that we log into). 

This is like you are opening a door and going into a completely new room. Nothing from the old room (your computer) will be accessible from this 'new room'.

### Familiarize yourself with the Space

Execute some commands to get a feel for bash (a programming language) and how you'll navigate compute1 file structure. Continuing with our room analogy, its like you are in a HUGE room with a bunch of file cabinets. You know that if you open a file cabinet there will be tons of folders with information in them. A computer stores files like Russian nesting dolls where there can be basically an infinite number of files within files. If you were to draw out file structures they would look like a tree with more and more branches as you go further into a file system. We will call these files directories.

1. print your current working directory which should be your home directory using the command:
`pwd`

this is how mine looks:

```
[evelyn@compute1-client-1:~]$ pwd
/home/evelyn
```

1. print or LIST the contents of your working directory:
`ls`
You might have a few files here or nothing at all!
2. Now lets try my favorite ways the view files:
`ls -l`

the dash l is an option that just enhances the function of the `ls` command

1.  to see all the crazy ways you can enhance the ls command try
`ls --help`
Its a little overwhelming to see all the options and honestly you don't have to worry about it right now (on a day to day basis I only use `ls -l`)
However, its helpful to know that almost every command that you will execute on the command line will have the ability to add the `--help` option and see the manual for the command.

So these command might be pretty boring if you are working with an empty directory. `ls` returns (or prints to terminal) nothing if the directory is empty and `ls -l` prints an only slightly more helpful `total 0`. So lets start setting up our work place and give ourselves something to work with.

1. Setting up your working environment
Make a directory to store and organize all your work for this exercise.
`mkdir paga_plots`
And change directories or enter this newly created folder.
`cd paga_plots`

If we execute the `ls -l` command we should see our very boring total 0

Lets make a file. More specifically lets make a notes file. So documentation is kinda a big problem with bioinformatics. A lot of tools and processes do not have well written and informational documentation. You might be thinking: Im pretty sure no one is going to look at what I am doing right now so it probably doesn't matter. My friend, you will forget everything you tried and what worked and what didn't in a matter of hours if you don't write it down. MAKE A NOTES FILE

1. Make a notes file (do it or you'll regret)
to create a file, you simply have to 'touch' it (you are the god of this world)
`touch notes.txt`
see if its there
`ls -l`
yep its there but how to we edit it? We are going to use a text editor which is like a bare bones word document and by bare bones I mean its is basically only for typing. We are going to use the editor called Vim (there are other editors like emacs, TextEdit (on mac), or sublime text). Vim is widely used and very good (and if you use it no one will make fun of you for using emacs not like that has ever happened to me)
`vim notes.txt`
So now we are a blank page. Click `i` to insert text. I would add the date and maybe a title or description of what you are doing.

```
09 Jan 2024
Creating PAGA Plots

```

Okay now to save we do something kinda complicated. You click escape then the two characters `:w`. You should see at the bottom something like `"notes.txt" 2L, 32C written` . You might be like damn this is just too complicated but I promise you'll get use to it. Okay and now to leave your notes.txt file you click `escape` and then `:q`. If you want to both save and quit at the same time you can do `escape` `:wq`.

So great now we have our notes.txt and if we `ls -l` we can see that our notes file now has things in it
`-rw-r--r--. 1 evelyn domain users 32 Jan  9 09:51 notes.txt`
That number right before the date and time is how many bytes are in the file, one byte for every character. The other thing I'll point out here is that weird `-rw-r--r--.` which is perplexing to say the least. This series of characters are the file permission r for read, w for write, and x for executable. There are 9 permissions that can be set, the first group of three (`-rw`) are the permissions that YOU have. So for this notes file I can read it and write it but not execute it because its not a file that contains code.

## Mounting compute1 to your own computer.

A helpful tool that you should take care not to lean to heavily on is mounting or accessing your files on compute1 from your personal computer. You must be connected to WUSTL VPN or wifi for this to work. Here is the RIS tutorial for [windows](https://docs.ris.wustl.edu/doc/storage/windows/index.html). And follow this tutorial for [mac](https://docs.ris.wustl.edu/doc/storage/macos/index.html). 

Mounting is useful for visualizing file structure and it might be helpful to open your notes file with a text editor on your computer to add comments as you try stuff on the command line. 

I would also go to (on mac) view → show path bar to see the file path and use it to copy file paths and paste them into the terminal 

for example I copy

`/Volumes/tfehnige/Active/mdaccwashu/DLBCL_scAtlas/malignant_B_cells/malignant_vs_non_malignant/analyze_b_cells_0108.ipynb`

Into the terminal making sure to change `Volumes` to `storage1/fs1/`

`cd /storage1/fs1/tfehnige/Active/mdaccwashu/DLBCL_scAtlas/malignant_B_cells/malignant_vs_non_malignant/`

And removing the final file since you change cd to a file 

This is the directory that contains all of Kartik’s work so far on this project so be careful to only look. Lets go back to the safety of our own home directory by simply typing the command `cd` and check that we are home by `pwd` . 

Ah, home sweet home.

## Using a Docker

So you are in these hypothetical ‘room’ where you are ready to do things (specifically bioinformatic-y things). But you will quickly discover that you do not have ANY tools to do anything with (ugh what is the point of compute1??). Compute1/storage1 are your power and your space to do things but you have to get the tools. You are in a room with a lot of files/data but have no tools to anything with this data. This is why we use dockers.

*Docker is an open-source platform that automates the deployment, scaling, and management of applications. It uses containerization technology to wrap up an application with all of its dependencies into a standardized unit for software development. Docker containers ensure that applications work seamlessly in any environment, be it development, testing, or production. This eliminates the "it works on my machine" problem, streamlining development and deployment processes.*

Using a docker is like you are trying to follow a hip-cool recipe you found online for making caramel. You start following the recipe in your kitchen but you realize you are missing an important tool for this process: a candy thermometer. You think, “well I’ll be fine I can just use my meat thermometer and that should be the same”. You quickly realize it is not the same… you burn your caramel.  Utilizing a Docker Container is as if you get to remain in your own kitchen, but it is filled with all the tools of the person who wrote the recipe. So you have access to the exact tools that they have (and the temperature/humidity of the kitchen). 

### Using a docker in an interactive session

So the first way to use a docker is interactively. This means that you are using the tools one by one and can see the results of executing commands right away. This may seem like the way to do everything but later you’ll see why maybe a non-interactive docker might be more efficient!

Lets produce some plots in an interactive docker session. First load the docker:

```bash
LSF_DOCKER_VOLUMES='/storage1/fs1/tfehnige/Active:/storage1/fs1/tfehnige/Active' bsub -Is -G compute/ -q general-interactive -n 1 -M 64GB -R 'rusage[mem=64GB] span[hosts=1]' -a 'docker('evelyns2000/foltz_tools')' /bin/bash
```

We will use a docker I built but there are a TON of dockers that have a lot of other tools — basically there is a docker for every typical bioinformatics process. This docker might take a bit to load, dockers with fewer tools may be faster. As you can see from the docker command there is way to specify cores and memory allocated — this is important when you are running computationally heavy jobs but for now these numbers are plenty. 

*Cores and memory are two fundamental components of a computer system, but they serve different functions.*

1. *Cores: A core is part of a computer's CPU (Central Processing Unit), which is often referred to as the "brain" of the computer. Each core can process one task at a time, so a CPU with multiple cores can handle multiple tasks simultaneously.* 
2. *Memory: Also known as RAM (Random Access Memory), memory is the temporary storage space that a computer uses to hold data that is being processed.* 

*Here is a breakdown of the bsub command:*

- `*bsub`: this is the command to submit a job to the batch system.*
- `*Is`: this option submits an interactive shell job.*
- `*G compute/`: specifies the user group for the job.*
- `*q general-interactive`: submits the job to the general-interactive queue.*
- `*n 1`: requests 1 core for the job.*
- `*M 16GB`: sets the per-process soft limit for the job to 16GB.*
- `*R 'rusage[mem=16GB] span[hosts=1]'`: sets the required resources for the job. Here, it requests 16GB of memory and specifies that all the processes of the job should run on the same host.*
- `*a 'docker('evelyns2000/foltz_tools')'`: specifies the Docker image to use for the job.*
- `*/bin/bash`: specifies the command to be run in the Docker container (in this case, a bash shell). — this is pretty much the same for every interactive job you rin*

Once the docker is downloaded (finally!!) you’ll notice that your terminal will go from looking something like `[evelyn@compute1-client-1:paga_plot_test]$` to `[evelyn@compute1-exec-130:paga_plot_test]$` It wont be exactly the same but it usually goes from client1 to compute1

Okay now finally lets execute some commands. I’m not going to explain the commands in detail but just follow along! Say we want to test some python commands to see how they work. First enter a python3 terminal. Type the command:

```bash
python3
```

Now you are in a python shell, where you can execute command written in python (instead of our previous command written in bash)

Lets load some packages. Copy and paste these:

```python
import scanpy as sc
import matplotlib
import matplotlib.pyplot as plt
```

```python
adata_B = sc.read_h5ad('/storage1/fs1/tfehnige/Active/mdaccwashu/DLBCL_scAtlas/malignant_B_cells/malignant_vs_non_malignant/Bcells_anndata_240108.h5ad')
```

```python
sc.set_figure_params(figsize=(20, 20), format = 'png') # The format your plot will be saved in
sc.pl.umap(adata_B, color = ['sample_id'], show=True, legend_loc='on data', title='Clusters', size=10, palette=list(matplotlib.colors.CSS4_COLORS.values())) # A command for generating a UMAP
plt.savefig("sample_umap", bbox_inches='tight') # Saving the UMAP
plt.close() # Closing the figure -- erasing the settings for this specific figure
```

```python
sc.tl.paga(adata_B,groups='leiden_res1')
sc.set_figure_params(figsize=(20, 20), format = 'png')
sc.pl.paga(adata_B, threshold=0.5, node_size_scale=10, edge_width_scale=2)
plt.savefig("paga_plot", bbox_inches='tight')
plt.close()

# Ctrl D to exit python
```

```bash
ls -l
exit # leave Docker
```

Okay great so we did things... But we are in this stupid terminal and so we can’t even see the plots we made!! If you followed the instructions on how to mount storage1 to your local computer you can find the files we just made and open them and see the pretty UMAPs. If not here is the way to download the image from storage1 to your local computer.

```bash
pwd # print your working directory to be used in the copy command
exit # leave Compute1
cd # go to your home directory

# use secure copy to download a file
scp evelyn@compute1-client-1.ris.wustl.edu:/home/evelyn/paga_plots .
# you will be prompted to enter your password and the file will be downloaded
```

Okay cool, so hopefully you can see that file but that was ALOT of work to see a file and what if we didn’t know exactly how to create that plot?? seems like it would take a long time to test and then look at plots, if only there was an easier way… 

We will get there shortly

### Submitting a job on Compute1

The real power of compute1 is that you can tell it to do tasks in the background while you are free the move around your files and not have to worry about keeping an interactive job open. It was easy enough to copy those few lines of code but imagine that you wanted to generate hundreds of graphs or that generating a graph took a few hours (i don’t know what kinda graph that would be but just imagine). For task like this you would want to submit a job.

The first part of getting your job ready to submit is to creating a script. A script is some code or a series of commands that you want compute1 to execute while you are chilling and doing something else. We can make a script from the command we executed above. Log back into compute and go to your directory that we were messing around in and lets create a script.

```bash
ssh USERNAME@compute1-client-1.ris.wustl.edu
cd paga_plots/
vim paga_plot_script.py # open a python file with vim, if the file doesn't exsist vim will create it for you

# remember to press i to insert and begin to copy and paste the lines of code from above
# press escape then :wq to save your script and quit vim

cat paga_plot_script.py # use this command to view your file and check to make sure everything got copy correctly
```

```bash
[evelyn@compute1-client-1:paga_plots]$ cat paga_plot_script.py
import scanpy as sc
import matplotlib
import matplotlib.pyplot as plt

adata_B = sc.read_h5ad('/storage1/fs1/tfehnige/Active/mdaccwashu/DLBCL_scAtlas/malignant_B_cells/malignant_vs_non_malignant/Bcells_anndata_240108.h5ad')

sc.set_figure_params(figsize=(20, 20), format = 'png') # The format your plot will be saved in
sc.pl.umap(adata_B, color = ['sample_id'], show=True, legend_loc='on data', title='Clusters', size=10, palette=list(matplotlib.colors.CSS4_COLORS.values())) # A command for generating a UMAP
plt.savefig("sample_umap", bbox_inches='tight') # Saving the UMAP
plt.close() # Closing the figure -- erasing the settings for this specific figure

sc.tl.paga(adata_B,groups='leiden_res1')
sc.set_figure_params(figsize=(20, 20), format = 'png')
sc.pl.paga(adata_B, threshold=0.5, node_size_scale=10, edge_width_scale=2)
plt.savefig("paga_plot", bbox_inches='tight')
plt.close()
```

So now we have a script and we want to tell compute1 to execute it. Here is how:

```bash
LSF_DOCKER_VOLUMES='/storage1/fs1/tfehnige/Active:/storage1/fs1/tfehnige/Active bsub -G compute/' -q general-interactive -oo out.log -eo err.log -n 1 -M 64GB -R 'rusage[mem=64GB] span[hosts=1]' -a 'docker('evelyns2000/foltz_tools')' python3 paga_plot_script.py
```

Our bsub command looks very similar to when we tried an interactive job. The things that are different are that there is no `-Is` flag, there are two new flags `-oo out.log -eo err.log` which denote files where output goes to and the status of the job is kept track of (this is where you will go to look if something goes wrong), and finally the command ends with the `python3 paga_plot_script.py` which executes our script.

So now somewhere compute1 is executing your script. To see information about the job you can use these commands

```bash
bjobs # to see what jobs you are running
ls -l # to see when your log files (err.log and out.log) have been created
cat err.log # to see any warning or errors that your script generates
cat out.log # to see when your job is successfully completed
```

You should have the same exact plots after doing it this way. Usually when I am developing a workflow or trying a new tool I start by playing around in an interactive session and then write a script to be used as a job. It is important to take note of what you try in an interactive session (what works AND what doesn’t work). Remember, A script is instructions that should be both machine and human readable. 

So this might seem like a silly way to create graphs, its very hard to play around with what they look like because opening them is kind of a pain. HOWEVER, with many other processes this same series of steps is applicable. 

We will go over one more way to use compute1 to more easily perform graphical analysis on big data.

## Running a jupyter notebook on compute1

So making visual representations of data requires a lot of tweaking parameters and involves executing a slightly changed command several times to see our data in different ways. Coding languages such as R and Python have created environments that make executing slightly changed commands much easier to work with and understand. We will use what is called a python jupyter notebook to create our PAGA graph and to further explore how we can visualize our data. 

To do this we have to:

1. Create a TMUX environment to preserve an interactive Docker session
2. start a interactive docker session that supports jupyter notebooks
3. Use our browser to edit the notebook
4. produce our really cool PAGA graphs

Its kinda a lot but we will get there.

### Creating a TMUX session

So when you start an interactive docker on compute1 you are kinda stuck watching it until it completes, if you close your terminal or loose wifi your interactive session will be terminated. Which isn’t so bad if you are just playing around and doing quick task but would really SUCK if you were executing a process that took a long time. To solve this issue we use `tmux` sessions 

*TMUX sessions are terminal multiplexer sessions that allow multiple terminal sessions inside a single window. They are useful for running long-term commands or processes, as they continue to run even if your connection is interrupted or you close your terminal. You can detach from a TMUX session and reattach to it later, checking on the progress of your commands or processes.*

We will use a tmux session to start a docker to run a jupyter notebook. Try out these commands to get a feel for tmux. 

```bash
tmux new -s paga # the name can be whatever you want

# Ctrl B d # detach from tmux, press those keys in that order

tmux ls # list all sessions, you should see our paga

tmux attach -t paga # to reattach 

tmux kill-session -t paga # to remove session when you are done
```

### Using the python jupyter notebook docker

Make sure you are in the dir that you want to save and access your notebooks in

```bash
tmux new -s paga

LSF_DOCKER_VOLUMES='/storage1/fs1/tfehnige/Active:/storage1/fs1/tfehnige/Active' NB_USER=$USER XDG_CACHE_HOME=some/place/for/cache/jupyter/.cache JUPYTER_ENABLE_LAB=True LSF_DOCKER_PORTS='8888:8888' PATH="/opt/conda/bin:$PATH" bsub -G compute-oncology -Is -q general-interactive -M 128G -R 'select[port8888=1 && mem>128G] rusage[mem=128G]' -a 'docker(rnakato/shortcake:2.0.0)' jupyter-lab --ip=0.0.0.0 --NotebookApp.allow_origin=*
```

Copy and paste into your browser the link given after this Docker has been downloaded (it will take around a half an hour to an hour)

You should enter an environment set up to run jupyter notebook, there will be your files on the left hand side. Create a new notebook by going to File → New → Notebook and select the Python 3 (ipykernel). 

Now A new notebook has been created and you are ready to go. You’ll see cells where you can put code in an execute. You can copy and paste the code from above into the notebook. Separating each step into a separate cell for both visual and functional distinction between the steps

Run the cells by either clicking the play button at the top and or `cmd Enter`

Here is what my page looks like. As you can see I have already made a small adjustment that changes the size of the image from 20x20 to 10x10 this makes it fit on my screen better but the clusters are jammed together. This is just one of the things you can play around with now that you are executing this code more visually.

![screenshot-jupyter-notebook](https://github.com/evelyn-schmidt/evelyn-wiki/blob/main/images/compute1-docker-tutorial/jupyter.png)

![paga-threshold-point5](https://github.com/evelyn-schmidt/evelyn-wiki/blob/main/images/compute1-docker-tutorial/paga-5.png)

Another thing you can experiment with is the threshold for the paga plot connectivity. here i changed it from 0.5 to 0.3

![paga-threshold-point3](https://github.com/evelyn-schmidt/evelyn-wiki/blob/main/images/compute1-docker-tutorial/paga-3.png)=

It now shows more connections between nodes. 

Now its your turn to play around with the plots, delete things, change things, and read the documentation!! You now know everything about coding and are an expert (well maybe not but confidence is key — don’t be afraid to try things and mess up)

## Removing Files — Danger Zone

Once upon a time there were a lot of important FASTQ files. FASTQ files are a file format in bioinformatics. They are a text-based file used for storing both biological sequences and information about the quality of sequence. They are huge files that take a long time to just open much less do significant work with. 

One day a lowly intern thought that she should clean up her folders and remove unneeded files that were taking up space and just generally creating clutter. So she thought she’d execute a simple command: `rm *`. Now `rm` (remove) deletes files. To delete an individual file she would have to type `rm some_file.txt` for every file she wanted to remove so instead she thought “I know all the files that are in this directory and I can use the powerful `rm *` which using the * to match every file in her current working directory. You would have never known that she was in a directory full of very large files because the `rm *` command executed in an instant. All the important fastq files were gone.

Now this story is OBVIOUSLY an antidote and definitely never has happened to anyone I know but it wouldn’t be unlikely if it did happen (it happened to me… twice). The command line gives the user quick and powerful resources for managing file (even if you don’t feel like thats true now, when you get use to it is true). However, with great power come great responsibility. With the same ease that you can create several hundred files, you can also ruin several hundred files. 

This is not to paralyze you, this is just to inform you. Compute1 has a backup system that preserves files for about a week, so if you really mess something up, let someone know so that recovery can happen quickly!

That being said lets get a little bit more comfortable with these scary commands:

```bash
# Log into compute1

cd # go to yout home dir
mkdir scary_test
cd scary_test

# Copy and paste this code. It creates 100 text files in your current directory
# It happens instantly
for i in {1..100}; do
    echo "Hello World" > "hello_world_$i.txt"
done

ls -l
# Side note: congradulations you executed your first bash for-loop
# Imagine how useful this would be if you had alot of data files you wanted to do one thing to...

cat hello_world_99.txt # explore the contents of the file, wow that's exciting
# I wish I hadn't made all these files

rm *
ls -l
# They are all gone instantly

# lets make 10
for i in {1..10}; do
    echo "Hello World" > "hello_world_$i.txt"
done

# Now lets make a very important file that contains our name
echo "Evelyn Schmidt" > name.txt
ls -l  # Awww there it is, i love that file, hopefully i'll never delete it
# But I HATE those hello world files and i want to get rid of them

rm hello* # this command means remove everything that starts with hello and is followed by any number of characters
ls -l # nice, that worked, easy peasy

# Now back to editing my important file
echo "is Cool" >> name.txt
cat name.txt # its poetry

# But I kinda miss those hello world files
mkdir hello_worlds
cd hello_worlds
for i in {1..10}; do
    echo "Hello World" > "hello_world_$i.txt"
done
ls -l 
cd ../ # go back up one directory
ls -l # now my hello worlds are safely stored in another folder

# But I miss them, maybe I want just one
cp hello_worlds/hello_world_10.txt . # copy one of them to the directory you are working in, that is what the period means
ls -l

echo "Hello Evelyn" > hello_name.txt # make another file
# And I'm kinda wanting all my files to start with hello so lets rename 
mv name.txt hello_name.txt
ls -l

# WAIT ONE OF MY FILES IS GONE
# My command that was suppose to rename name.txt to hello_name.txt, 
# actaully MOVED name.txt untop of hello_name.txt ERASING its contents
# That's tricky
cat hello_name.txt

# Lets just add "Hello World" after "is cool" that will complete the poem
echo "Hello World" > hello_name.txt
cat hello_name.txt

# WAIT what happened to is cool??
# AH, instead of two >> to append I used only one > which overwrote
# Very tricky

# Lets preform a very powerful command, rm a directory
rm -r hello_worlds # the -r means recursive which is used when working with directories

# Its gone... that easily

# Lets remove this silly test folder
cd ../
ls -l
rm -r scary_test
```

As you can see its very easily to REALLY mess something up, so just think twice and if you are tired REST!!!