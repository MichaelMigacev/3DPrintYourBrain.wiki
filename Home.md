Welcome to the 3DPrintYourBrain wiki! \
\
Here I will put the lengthy steps, links and tips, to assist you in a clean setup of this pipeline.

### Installing Docker Desktop

1. [Download Docker Desktop](https://www.docker.com/products/docker-desktop/ "Download Link")
2. Ensure Clean Installation \
If you have never worked with anything similar before you might run into some \
problems of the sort _"Docker Engine could not be started"_. For that I have found this [video](https://www.youtube.com/watch?v=zvnFtNlD1eo "only for windows") to be of great help.
3. Create an Account\
Docker is free to use for such use cases.
4. Do the Tutorial (Optional)\
This one is entirely up to you but it helped me understand the inner working of Docker Containers.\
If you want a basic run through [here](https://www.youtube.com/watch?v=gAkwW2tuIqE "Fireship video"), if you don't \
then I recommend [this](https://www.youtube.com/watch?v=Gjnup-PuquQ "100 secs only") 100 second video on the topic.

### Pulling the Docker Image
After installing Docker you are now ready to pull the image onto your computer. \
For that open Docker Desktop and go to the searchbar. Type in this:

```
michamigacev/printyourbrain
```
and pull the image!

![Image depicting the search in the searchbar](https://github.com/MichaelMigacev/3DPrintYourBrain/blob/main/pictures/pull_image.png "This is how you pull the Image")


### Working With Meshlab

First I recommend you to import your .stl files and check how the process turned out.\
To do that go to "import mesh" and import your files.

![Image depicting the "import mesh" command](https://github.com/MichaelMigacev/3DPrintYourBrain/blob/main/pictures/meshlab_9.png "Here is where to click")

Note that the subcortical files look like cubes, this is intended so don't worry.

![Image depicting the brain in meshlab](https://github.com/MichaelMigacev/3DPrintYourBrain/blob/main/pictures/meshlab_18.png "This is your brain")

Now start by importing one brainhalf and the corresponding subcortical parts.\
They are the ones. That are inside the brain half.

![Image depicting the brainhalf in meshlab](https://github.com/MichaelMigacev/3DPrintYourBrain/blob/main/pictures/meshlab_19.png "This is your brain")

Not the blob outside of it. That is the cerrebellum.\
You can check with files you want to import by importing everything and then making the rest invisible on the right side.
![Image depicting the make invisible command in meshlab](https://github.com/MichaelMigacev/3DPrintYourBrain/blob/main/pictures/meshlab_20.png "This is your brain")

Now that you know which part to smooth let's import that again.\
First we want to see if we have any big bumps






