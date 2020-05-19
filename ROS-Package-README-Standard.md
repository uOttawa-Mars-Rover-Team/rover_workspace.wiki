Each ROS package created for the rover software will have a README.md file in its root directory with basic information about the package and what it is used for. The file will be written in markdown and follow the format presented below. Having the file named README.md and written in markdown will allow GitLab to automatically display the formatted contents of the readme when the package directory is opened in the online repo. The goal of the README is to form a standard way of documenting all the packages used in the rover software and to make it easy for teammates to jump between packages when necessary.

# ROS Package: <name of package>

## Info

__Messages:__ <List the messages contained in the package. ex. array.msg>

__Scripts:__ <List the Python or C++ scripts in the package. ex. SortArrayNode.py>

__Maintainers:__ <List the teammates who are working on or have worked on the package. Who are our resident experts?>

__Prerequisites & Hardware Setup:__ <Briefly explain what this package needs to run. Does it require messages from another package? Does it need any hardware? If necessary provide a longer explanation in the Description.> 

__Extra Info:__ <Anything else that's important but hasn't been mentioned?>

## Description

<Provide a description of the package and what it does. Provide enough of a background summary that somebody could open up the package and figure out what is going on based on this README, documentation in the code, and the links provided in the Helpful Resources section. The description doesn't need to be long but it should try to give an overview of everything in the package. This is where people will go to get an understanding of the purpose of the package and each of the files inside of it. It should also explain how the package works. What nodes are run inside it? What do they do? What are their inputs and outputs?>

## Helpful Resources

<This is where you can provide links or references to helpful websites/books/other sources that would aide somebody in understanding/working on this package. For example: Did you write a GitLab Wiki page? Is there a nice website that sums up the concepts used in this package? Are there any websites with datasheets and tutorials for the hardware that is used by this package? Did you base any of the code in the package off of some sample code online?>

<Example link format (Do we want a set format for these links?)>    
A useful page about Markdown formatting: https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet

