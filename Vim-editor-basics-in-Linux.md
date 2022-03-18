Vim needs no presentations: it is probably the most loved text editor by system administrators, also due to the fact that it is a clone and an improvement of the original Vi, which is included by default in practically all Linux and Unix based operating systems. Vim can be quite intimidating at first, and it has a steep learning curve; learning how to use it, however, can really increase our productivity. In this article we will learn the Vim basics.

In this tutorial you will learn:

How to install Vim
Why Vim is a “modal” text editor and what are the Vim modes
How to tweak Vim look and feel using the ~/.vimrc configuration file

![image](https://user-images.githubusercontent.com/43105907/158975426-dbc5d08f-5ce8-421c-afd6-8a6b4488a0c7.png)

Installation
You can rest assured that Vim, if not installed by default, is available in your favorite distribution repositories, therefore, to install it, all you have to do is to use your favorite package manager. On Debian and Debian-based
distributions, among the others, we can use apt-get:

$ sudo apt-get update && sudo apt-get install vim
On Fedora, and more generally on all the Red Hat family of distributions, we can use the dnf package manager to perform the task:

$ sudo dnf install vim
Running on Arch Linux? In that case, since Vim is included in the Extra repository, installing it is just a matter of running the following command:

$ sudo pacman -S vim

![image](https://user-images.githubusercontent.com/43105907/158975539-9edf539c-98ba-4e55-8513-08a99c6b2be5.png)

![image](https://user-images.githubusercontent.com/43105907/158975584-e0988a50-ebd2-487e-8c6a-759be56652c7.png)

![image](https://user-images.githubusercontent.com/43105907/158975644-86016a24-3d24-4b9c-af93-6114f0c35013.png)

The ones above are only a few examples of how we can easily navigate through the document when in normal mode. In the table below we can see a small number of keys we may want to remember and their effect:

![image](https://user-images.githubusercontent.com/43105907/158975741-20fadf32-6af6-49fe-b76f-9326ea930689.png)

![image](https://user-images.githubusercontent.com/43105907/158975769-7610f551-b7dc-4aae-b13d-bce4e5aef035.png)

![image](https://user-images.githubusercontent.com/43105907/158975844-34f183c3-6993-4387-af56-3641c196aee9.png)

![image](https://user-images.githubusercontent.com/43105907/158975918-5777ccc3-44c1-49fe-9887-078f3b375e98.png)

![image](https://user-images.githubusercontent.com/43105907/158975975-1356e8b1-7cb9-4a0e-9621-aabaa5bdfd02.png)

![image](https://user-images.githubusercontent.com/43105907/158976045-23f4488b-6851-4384-897f-a51fba0e2cf0.png)

![image](https://user-images.githubusercontent.com/43105907/158976105-cfddd281-ec92-45c6-98a6-d90ba99289e3.png)

![image](https://user-images.githubusercontent.com/43105907/158976161-6a1218a0-d382-4853-969f-f13285b58f4b.png)

![image](https://user-images.githubusercontent.com/43105907/158976214-64523d8a-783e-4fb1-86da-d981f5c2246c.png)

![image](https://user-images.githubusercontent.com/43105907/158976252-ecdacfab-c974-4307-9f44-a94288e3c4d1.png)

![image](https://user-images.githubusercontent.com/43105907/158976296-6ba17b3c-cecb-4c70-b73c-eb674f1421bf.png)

![image](https://user-images.githubusercontent.com/43105907/158976351-4ac2c76d-d71d-4db6-8c9c-d48be1b4ddee.png)

![image](https://user-images.githubusercontent.com/43105907/158976409-fc65c526-76bd-4914-b4a9-38e2d6b50222.png)

![image](https://user-images.githubusercontent.com/43105907/158976468-6cb79c0c-06ff-49dc-9189-f223cb822756.png)

![image](https://user-images.githubusercontent.com/43105907/158976504-dfbd2970-4dcc-4dd4-81c1-8e8ffeabe41c.png)

Conclusions
In this article we began our first approach with what is probably the most famous and loved text editor on Linux and Unix-based platforms: Vim. We saw how Vim was created as a clone of the original Vi editor, which is installed by default on almost all distributions, we saw why it is called a modal text editor, and what are the modes we can use.

Finally, we saw how to tweak the editor look and feel by writing directives in the ~/.vimrc configuration file. We barely scratch the surface of what we can accomplish by using Vim, since this was meant as a first step guide into the Vim world. We will talk about specific features more in depth in future tutorials. Stay tuned!