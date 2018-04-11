## Project Overview
This project is a computer vision solution for detecting the game state of a physical Settlers of Catan game board. It was developed for CIS 365: Artificial Intelligence at Grand Valley State University during the Winter 2018 semester. The goal for this project was to use computer vision to correctly classify the tiles, roads, cities, and settlements on a Settlers of Catan board. This writeup will focus primarily on the process used to reach the final implementation of the project.

### Hardware and Software Resources
#### Hardware
* Camera - 1080p Logitech webcam mounted on an AmazonBasics tripod
* Game - Settlers of Catan board game
* Background - black felt
#### Software
* Language - Python 3.4
* Library - OpenCV

## Development Process
### Setup
At the start of this project, we knew that standardizing a setup would be crucial in order to replicate results. We tinkered with the setup throughout the project until we came to one that we felt was helpful and possible to set up repeatedly with little variation. Our setup began as an old webcam attached to a ruler with rubber hair ties and "mounted" above the Catan board by stacking up a pile of books and holding the ruler down by stacking more books on top of it. As scientific as that was, we decided this setup could be improved. We were fortunate to get a webcam on a tripod partway through the project, which allowed us to repeat the setup with much more precision.

During the project, we realized the need for standardized lighting. Because we didn't have access to nice lighting to set up on tripods near the board, we decided our best method would be to block light as much as possible. We spent much of our time on this project working in the Arch lab at GVSU and found that setting up the board and camera beneath the tables in the lab provided us with a well-lit board, no glare, and a consistent amount of lighting that allowed us to repeat the setup from one work session to another. We also decided to set the board up on a large piece of black felt to give a consistent, smooth background that contrasted with board the board tiles and the settlements, cities, and roads.

The final notable part of our set up was the board itself. We found that edge detection did not quite work when the tiles were set up normally within the standard borders. They were just slightly too close and, since each tile has the same color, OpenCV's edge detection was unable to find the edges of the tiles. To work around this, we simply set up the board without the border and added a small amount of space between each tile so the algorithm can easily detect the edges.

![SetUp](https://github.com/mikeStr8s/CV-Settlers/blob/master/writeup_images/catan_setup.JPG?raw=true)

### 

## Final Implementation
### Functional


### Technical
