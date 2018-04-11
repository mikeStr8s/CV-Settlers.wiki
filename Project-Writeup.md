## Project Overview
This project is a computer vision solution for detecting the game state of a physical Settlers of Catan game board. It was developed for CIS 365: Artificial Intelligence at Grand Valley State University during the Winter 2018 semester. The goal for this project was to use computer vision to correctly classify the tiles, roads, cities, and settlements on a Settlers of Catan board. This writeup will focus primarily on the process used to reach the final implementation of the project.

### Hardware and Software Resources
#### Hardware
* Camera - 1080p Logitech webcam mounted on an AmazonBasics tripod
* Game - Settlers of Catan board game
* Background - black felt
#### Software
* Language - Python 3.6
* Libraries - OpenCV, NumPy

## Development Process
### Setup
At the start of this project, we knew that standardizing a setup would be crucial in order to replicate results. We tinkered with the setup throughout the project until we came to one that we felt was helpful and possible to set up repeatedly with little variation. Our setup began as an old webcam attached to a ruler with rubber hair ties and "mounted" above the Catan board by stacking up a pile of books and holding the ruler down by stacking more books on top of it. As scientific as that was, we decided this setup could be improved. We were fortunate to get a webcam on a tripod partway through the project, which allowed us to repeat the setup with much more precision.

During the project, we realized the need for standardized lighting. Because we didn't have access to nice lighting to set up on tripods near the board, we decided our best method would be to block light as much as possible. We spent much of our time on this project working in the Arch lab at GVSU and found that setting up the board and camera beneath the tables in the lab provided us with a well-lit board, no glare, and a consistent amount of lighting that allowed us to repeat the setup from one work session to another. We also decided to set the board up on a large piece of black felt to give a consistent, smooth background that contrasted with board the board tiles and the settlements, cities, and roads.

The final notable part of our set up was the board itself. We found that edge detection did not quite work when the tiles were set up normally within the standard borders. They were just slightly too close and, since each tile has the same color, OpenCV's edge detection was unable to find the edges of the tiles. To work around this, we simply set up the board without the border and added a small amount of space between each tile so the algorithm can easily detect the edges.

![Setup](https://github.com/mikeStr8s/CV-Settlers/blob/master/writeup_images/catan_setup.JPG?raw=true)

### Canny Edge Detection
This was our first dive into OpenCV and trying various computer vision techniques. We used this as a launching pad to get a start on the project and to explore initial ideas. While this was a great place to start because it got us to start thinking about our project more deeply, we quickly realized that this technique wasn't suitable for our project. The edge detection was often unpredictable with the video feed (especially since we were working through growing pains with our setup at this point) so after some playing around, we decided this wasn't a good option and moved on to some other ideas that we had. 

### Hough Circles
After we had exhausted ideas for this initial attempt at canny edge detection, we decided to take a different tactic. During our edge detection experiments, we noticed that the numbered tiles sitting in the center of the resource tiles were very well-defined, as seen in the figure below. 

![Canny edge detection on numbered tiles](https://github.com/mikeStr8s/CV-Settlers/blob/master/writeup_images/circle_canny_edge.png?raw=true)

We decided there might be a way to exploit this. Our idea was that if we could find the center of the circle, we would know where the center of the hexagonal tiles was. We would then use these centers as the centroids to run a k-means clustering algorithm to cluster together the colors, which we would then classify as certain resources based on their colors. We got the idea to use k-means from [a similar project](https://www.ece.cmu.edu/~ece549/spring16/team08/website/) done by a capstone group at Carnegie Mellon University.

We decided to use OpenCV's `HoughCircles()` method, which implements a Hough Gradient Algorithm to detect circles. We found that we were a bit _too_ successful at detecting circles initially.

![Extra circle detection](https://github.com/mikeStr8s/CV-Settlers/blob/master/writeup_images/those_arent_circles.png?raw=true)

We spent quite a bit of time tweaking the parameters for the `HoughCircles()` methods, especially the `min_radius`, `max_radius`, and `min_dist` parameters. We were able to use these parameters to fairly successfully filter out the noise in our video stream, but as we continued tweaking parameters, we were never able to get circle detection showing us consistent results. We ended up finding circles that didn't exist, and for some reason we were never quite able to detect the circle on the sheep resource tile in the image below.

![Inaccurate edge detection](https://github.com/mikeStr8s/CV-Settlers/blob/master/writeup_images/inaccurate_circles.jpg?raw=true)

### Markerless Tracking
After our failed attempt at using Hough circles, we decided to give markerless tracking a try. This was something that Michael had looked into during initial research for the project, so we had kept it in the back of our mind even while working on other ideas first. Our hope here was that we could give the algorithm images of each type of resource and that it would find similarities between those images (for example, it would find the sheep on the example tile and then find sheep on the board that it was reading) which would allow us to determine which tiles are which. We ended up abandoning this strategy fairly quickly because we found that markerless tracking picked up very fine details, so it ended up finding "matching" areas on noise in the images, like finding sheep in the mountains in the image below. We attempted to force the markerless tracking algorithm to recognize larger details, but we didn't find any tutorials or documentation suggesting this was possible, so we decided to keep looking into other options, rather than sinking more time into this with no direction.

![Sheep in mountains](https://github.com/mikeStr8s/CV-Settlers/blob/master/writeup_images/sheepinmountain.png?raw=true)

### Contour Detection
With several failed attempts in the books, we decide to move on to our next possible solution. Next up on our list was to use OpenCV's `findContours()` method. This method is used to find "a curve joining all the continuous points (along the boundary)" according to OpenCV's documentation. While we weren't necessarily looking for curves, we found that we were able to find contours on straight lines using a simple test square, shown below.

![Contours](https://github.com/mikeStr8s/CV-Settlers/blob/master/writeup_images/contour.png?raw=true)

With a proof of concept on contour detection working successfully, we decided to move forward with this method and try it out on the actual Catan board.

## Final Implementation
Our final implementation assumes that the board is laid out as described in the _Setup_ section above. This setup will look like the image below in the camera's field of view. 

![Picture of Board Without Settlements](https://raw.githubusercontent.com/mikeStr8s/CV-Settlers/master/Board_no_settlements.jpg)

The program starts by identifying the resource tiles based on their high contrast to the background. The video stream is converted to grayscale, then a binary threshold is created from that grayscale video. This is done using OpenCV’s `cvtColor`, `threshold`, and `findContours` functions. Once the contours have been found the program finds the mean RGB values from the areas inside the tile contours. For each averaged color found, we compare that color to a list of known colors, which are associated with resources. We use Euclidian distance to measure the distance between the colors to classify our averaged color with a known color and, in turn, classify the averaged color to its resource.

When the game tiles have been found and associated with a resource, the players may now place the settlements on the board. The settlements have been placed on small, distinctly shaped marker tiles, in order to allow us to find them more easily. The new settlement tokens can ben seen in the picture below. 

![Picture of Settlement](https://raw.githubusercontent.com/mikeStr8s/CV-Settlers/master/Settlement.jpg)


Once the settlements are placed at the intersection of three resource tiles the board state will appear as below. The program then uses the same contour detection algorithm we used to find the resource tiles only with a threshold made from a identifying a range of blue in the HSV colorspace. To find the color of the settlements we use the same process we did on the resource tiles (find the average coloring, calculating Euclidean distance, associating known colors with these calculated values) and associate each settlement token with a player color.

![Picture of Board Without Settlements](https://raw.githubusercontent.com/mikeStr8s/CV-Settlers/master/Board_with_settlements.jpg)

## Conclusion
Over the course of this project, we learned a significant amount about computer vision, OpenCV, and video manipulation. We had hoped at the outset of this project that we would be able to count points on the board during gameplay, but this ended up being outside of our scope with the amount of time we had for the project. Even without being able to implement this, we felt that we learned a great amount from this project and that the project was still a huge success based on the amount of work we put into it and the reliability of our resource detection by the end of the project.