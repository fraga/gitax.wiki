This guide will help you install git v.1.9.0 in order to develop it for AX.

1. Download git version 1.9.0 and run the setup
2. When prompted to adjusting your PATH environment, select "Use Git Bash only"
3. When prompted with "Configuring the line ending conversions" select "checkout windows-style commit unix-style line endings"
4. Follow the instructions until the end

## Configuring Git

1. Open the Bash
2. Type in the following command to make sure you have Git version 1.9.0

`$ git --version`

3. Configure your username and email. This will identify your commits

`$ git config --global user.name yourname user.email your@email.com`

4. Check if the value has been set

username
`$ git config --get-all user.name`

email
`$ git config --get-all user.email`

## Cloning the Gitax repository

1. Open windows services (start --> Run --> services.msc)
2. Check which service user Dynamics AX 2012 AOS is running as
3. Fork this repo by clicking in the fork action, refer to your repository http path
4. Open a new bash window and clone the repo

`$ git clone https://github.com/youruserthatforked/gitax`

5. When you cloned git created the set of directories, go to the top level 'gitax' folder
6. Let's add the upstream remote

`$ git remote add upstream https://github.com/fraga/gitax`

7. Now let's fetch the upstream repo

`$ git fetch upstream`

Your basic Git setup is now done

## Additional tools

### GitExtensions

A great tool to be used along git is GitExtensions. It can be downloaded [here](https://code.google.com/p/gitextensions/) and it's open source.