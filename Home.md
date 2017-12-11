Welcome to the Poppy-Pharo wiki!

Work with Pharo 7 alpha. Download from [http://get.pharo.org/](http://get.pharo.org/). 

If you fork this project, you will need to register your public key in github. Follow [this tutorial](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/) to generate the key. 

Follow the instructions of [iceberg](https://github.com/pharo-vcs/iceberg) to setup your image.

Now you can load without problems the repository. If the status is not 'Up to date', you have to change the tab General, below of the Repositories panel, to the Packages Tab. Then use Load Package (Ctrl + L). If all is ok, you will see the Poppy package in the System Browser. 

The last step is download NeoJSON, copy and do-it the following code:
```
Gofer it
   smalltalkhubUser: 'SvenVanCaekenberghe' project: 'Neo';
   configurationOf: 'NeoJSON';
   loadStable.
```
