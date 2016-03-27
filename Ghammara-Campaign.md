This is a rough draft of the documentation for the House Ghammara campaign.

## Summary

House Ghammara bears the Mark of Hospitality, and they license inns and restaurants throughout Caeros. They also operate a series of enclaves which are politically neutral and can offer sanctuary to refugees. In this campaign, they wish to escape the invading aberrants by bodily escaping to the dream world of Kal Dorn. To figure out how to do this, they create magical probes which hitch a ride with guests in Ghammara inns, traveling to Kal Dorn nightly and sending their images back. Students use the scikit-image library in Python to learn basic techniques of computer vision in order to analyze these images.

## Team Makeup

Ghammara is especially sympathetic to Khalashi, and much of their campaign involves plotting. Exception for a possible application in making their decision function stochastic, random number generation is probably not needed. Therefore, Ghammara will consist of 2 Khalashi, 1 human, and 1 forgeling.

## Main Quest

We begin with an image of the capitol. The flavor text explains that elder speech can be used to capture and manipulate images, like paintings, and that this has typically been the focus of other houses such as Kjaldar (for guarding) and Larenthil (for weather applications). There is an exercise involving simple manipulations of the capitol image, and students understand how to convert between array and PIL.Image representations. 

There is a story-related interlude about Kal Dorn, the dream realm. The original Kalashi were humans who offered refuge to the Kaluus, and House Ghammara likewise offers sanctuary to those who need it. But the aberrants are invading, and Ghammara does not believe they can be repelled. Thus they have secretly turned to a crazy plan: escape to Kal Dorn, fleeing our world as the Kaluus fled theirs thousands of years ago.

Interject with some dream artwork, perhaps to motivate extraction of color or comparison with the earlier one. Or maybe give them an image of the invading aberrants.

Now explain: to do this, Ghammara has designed magical probes that can follow people to Kal Dorn while they sleep. The probes transmit images back to our world, but we cannot send them instructions; they naturally return when the sleeper wakes. We wish to use them to explore that world and learn whether there is a way for us to travel there permanently.

Since the probes cannot be commanded from here, we must tell them in advance what to do. Somehow, we need them to seek out interesting sights in Kal Dorn to help us learn the realm's secrets. But how can the probes know what is "interesting"?

Now some programming begins. Explain that the probes have access to the images they capture, of which we've seen examples. They can perform manipulations on them as we have. Next there is a brainstorming task: ask students to list as many features of an image as they can, while being intentionally vague what "features" are. Afterwards, give our definition

> Features are things you are looking for in the picture. They can be blobs, corners, lines, etc. These features are something that is measurable, and something that makes images unique. Features are something like when comparing things like fruit. In this case our features could be the shape and the color, among others.

We show, step-by-step, how to extract several features:
1. Brightness, via pixel intensities
2. Color statistics, via RGB values
3. Edges, via canny edge detection
4. Blobs, via blob detection
5. Faces, if possible with scikit-image

This will be fairly time-consuming, since each of these has a bit of background to build before going into the API. There are exercises and encounters testing each of these.

With these tools, we give an open-ended group encounter: design a function which takes in an image and returns a number that tells you how "interesting" it is. Motivate by giving a fantastical dream image with bright colors versus a drab, real-world image, and explaining that the former should have a higher score. This function can be built out of the five features above, or other ones.

(This is somewhat challenging. If the group struggles to define the function, a game master can ask them to explain it in words, and score them via the parley rubric.)

The students see the result of their function applied to many images. By now, we have been slowly updating them on plot developments to reveal that they've found a lot of useful information about Kal Dorn, and they have had a few other tasks (ultimatums and parleys) unrelated to this quest.

Finally, we ask them to design a streaming function which takes in a series of their "interestingness" measurements and decides whether to move position. The idea is that the probe should not sit still in an uninteresting location for a long time, but it should also not move around too often since interesting events only occur infrequently. They design this function and are scored.

This triggers the main quest end, which gives them the ultimatum of entering Kal Dorn or not. They become passive inhabitants inside Kaluus, if so.

## Side Quest

TODO