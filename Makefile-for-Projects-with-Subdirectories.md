![image](https://user-images.githubusercontent.com/43105907/158984383-0ff82a97-f9b4-429b-a161-5226cac9351d.png)

![image](https://user-images.githubusercontent.com/43105907/158984434-745a271b-ac61-4885-97d6-cda2214344c9.png)

![image](https://user-images.githubusercontent.com/43105907/158984488-55b61a0d-cadc-4beb-9f12-5f40253901a2.png)

Practice
Practice 1 - Write All Targets Directly
To write a most simple makefile, we can code like:

![image](https://user-images.githubusercontent.com/43105907/158984563-0eb334c1-fc4a-4262-99eb-c64786b9217c.png)

![image](https://user-images.githubusercontent.com/43105907/158984604-2069c9ff-ce15-4423-9b3b-4e6fd16df674.png)

![image](https://user-images.githubusercontent.com/43105907/158984639-7a7b713f-d9ce-4aa6-bd9a-d9955a355fc7.png)

![image](https://user-images.githubusercontent.com/43105907/158984685-220e9e63-0366-45ee-bb0e-ea6c1d2ea42b.png)
![image](https://user-images.githubusercontent.com/43105907/158984719-bd1728e7-bb3b-4be1-9791-7f154ee2e22e.png)

Practice 3 - Complete the makefile
From above actions, we wrote a makefile that can adapt to various of projects. This part just some small modification to make our makefile better to look.

TARGET = kmusb

CC = gcc
CFLAGS = -g

OUTDIR = ./bin
DATADIR = ./data
SUBDIR = semihost stream arg_parser
DIR_OBJ = ./obj

INCS = $(wildcard *.h $(foreach fd, $(SUBDIR), $(fd)/*.h))
SRCS = $(wildcard *.c $(foreach fd, $(SUBDIR), $(fd)/*.c))
NODIR_SRC = $(notdir $(SRCS))
OBJS = $(addprefix $(DIR_OBJ)/, $(SRCS:c=o)) # obj/xxx.o obj/folder/xxx .o
INC_DIRS = -I./ $(addprefix -I, $(SUBDIR))
LIBS = -largp
LIB_DIRS = -L/usr/local/Cellar/argp-standalone/1.3/lib

PHONY := $(TARGET)
$(TARGET): $(OBJS)
    $(CC) -o $(OUTDIR)/$@ $(OBJS) $(LIB_DIRS) $(LIBS)

$(DIR_OBJ)/%.o: %.c $(INCS)
    mkdir -p $(@D)
    $(CC) -o $@ $(CFLAGS) -c $< $(INC_DIRS)

PHONY += clean
clean:
    rm -rf $(OUTDIR)/* $(DATADIR)/* $(DIR_OBJ)/*

PHONY += echoes
echoes:
    @echo "INC files: $(INCS)"
    @echo "SRC files: $(SRCS)"
    @echo "OBJ files: $(OBJS)"
    @echo "LIB files: $(LIBS)"
    @echo "INC DIR: $(INC_DIRS)"
    @echo "LIB DIR: $(LIB_DIRS)"

.PHONY = $(PHONY)

Let’s leave alone the include library I added, since our main goal is to write a makefile to complie projects with subfolders. This makefile is copied from my projects.

You see, I adjust the way to write .PHONY.

This is a trick that I got from busybox. We add contents to the .PHONY wehen we write a new target is easier to maintain the makefile when it grows bigger and bigger.