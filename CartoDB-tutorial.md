# Getting started
### Create a CartoDB account
1. Go to the CartoDB [academic sign up page](https://cartodb.com/signup?plan=academy)
   
### Create your first map
1. Once logged in, look for the following button:
    <img src="https://raw.githubusercontent.com/uclamapshare/cartodb-workshop/master/images/Screen%20Shot%202016-04-25%20at%2011.42.41%20AM.jpg" width=400>
2. Choose "Data library", then click on the search (magnifying glass)
    <img src="https://raw.githubusercontent.com/uclamapshare/cartodb-workshop/master/images/Screen%20Shot%202016-04-25%20at%2011.43.50%20AM.jpg" width=400>
3. In the search box, enter "earthquake"
4. Find the dataset titled “Realtime Earthquakes” provided by the U.S. Geological Survey. Click on it and press the Create Map button.
    <img width=400 src="https://raw.githubusercontent.com/uclamapshare/cartodb-workshop/master/images/Screen%20Shot%202016-04-25%20at%2011.49.01%20AM.jpg">

### DATA vs MAP
- Notice the DATA VIEW and MAP VIEW toggle
    <img width=400 src="http://sandbox.idre.ucla.edu/sandbox/wp-content/uploads/2016/04/Screen-Shot-2016-04-25-at-4.23.13-PM.jpg">
- Data view:

    <img width=400 src="https://raw.githubusercontent.com/uclamapshare/cartodb-workshop/master/images/Screen%20Shot%202016-04-25%20at%204.25.46%20PM.jpg">
- Map view:

    <img width=400 src="https://raw.githubusercontent.com/uclamapshare/cartodb-workshop/master/images/Screen%20Shot%202016-04-25%20at%204.24.45%20PM.jpg">

### Customize your map
1. Click on the "wizards" icon on the right

    <img width=200 src="https://github.com/uclamapshare/cartodb-workshop/blob/master/images/Screen%20Shot%202016-04-25%20at%2011.53.03%20AM.jpg">
1. Scroll until you find "BUBBLE" as a map option, and select it
1. For column, choose "mag" (magnitude)
1. Experiment with the various options made available to you and note the changes on your map. 

    <img width=400 src="https://raw.githubusercontent.com/uclamapshare/cartodb-workshop/master/images/Screen%20Shot%202016-04-25%20at%2011.55.30%20AM.jpg">
1. Experiment with other options: basemaps, adding elements, etc
 
    <img width=400 src="https://raw.githubusercontent.com/uclamapshare/cartodb-workshop/master/images/changebasemaps.jpg">

2. Finally, export your map and copy and paste it into the workshop <a href="https://goo.gl/Yde3w8" target="_blank">google doc's Map Gallery</a>
    <img width=400 src="https://raw.githubusercontent.com/uclamapshare/cartodb-workshop/master/images/Screen%20Shot%202016-04-25%20at%204.32.24%20PM.jpg">

### Adding your own data
1. Download the class dataset: <a href="http://gis.ucla.edu/geodata/dataset/e92fc5f7-afe5-4455-b7f4-6e4f663e9dd8/resource/b77bff77-fd62-43fe-8df6-b09171c40d7e/download/la-times-photo-archive.csv" target="_blank">LA Times Photo Archive</a>
2. In CartoDB, go back to your dashboard.  If you are in DATA or MAP edit mode, click on the bent arrow at the top left of your window:
    <img width=400 src="https://raw.githubusercontent.com/uclamapshare/cartodb-workshop/master/images/Screen%20Shot%202016-04-25%20at%205.16.07%20PM.jpg">
3. If you are in Maps view, switch to Dataset view
    <img width=400 src="https://raw.githubusercontent.com/uclamapshare/cartodb-workshop/master/images/Screen%20Shot%202016-04-25%20at%205.20.12%20PM.jpg">
4. Click on the new dataset button

    <img width=400 src="https://raw.githubusercontent.com/uclamapshare/cartodb-workshop/master/images/Screen%20Shot%202016-04-25%20at%205.24.20%20PM.jpg">
1. Find and add the class dataset that you downloaded, and click on the "Connect dataset" button
1. Inspect the data in data view (what do you notice?), and then switch to "MAP VIEW"
1. Navigate the map until you are centered in Los Angeles
    <img width=400 src="https://raw.githubusercontent.com/uclamapshare/cartodb-workshop/master/images/latimesmap1.jpg">

***
### Break for visualization exercise
***
### Creating interactivity

We would like a photo to appear when we hover over each marker. Also, if you click on a marker, we would like the popup window to show a larger photo.

1. Click on the infowindow icon
1. Change the width to 400
1. Click on the "change HTML" button

    <img width=400 src="https://raw.githubusercontent.com/uclamapshare/cartodb-workshop/master/images/infowindow_click2.png">
1. Type the following code into the custom HTML window:

	```html
	<div class="cartodb-popup v2">
		<a href="#close" class="cartodb-popup-close-button close">x</a>
		<div class="cartodb-popup-content-wrapper">
			<div class="cartodb-popup-content">
				<p>{{title}}</p>
				<a href="{{imageurl}}" target="_blank">
					<img width=200 src="{{imageurl}}">
				</a>
			</div>
		</div>
		<div class="cartodb-popup-tip-container"></div>
	</div>
	```
1. Switch to the "Hover" tab
1. Click on the "Change HTML"
1. Enter the following code:

	```html
	<div class="cartodb-tooltip-content-wrapper">
		<div class="cartodb-tooltip-content">
			<p><img width=100 src={{imageurl}}></p>
		</div>
	</div>
	```

### Publish your map
1. Find and click the "VISUALIZE" button on the top right hand corner of the page
1. Click the "OK, CREATE MAP" button
1. Click the "Edit metadata..." link

    <img width=400 src="https://raw.githubusercontent.com/uclamapshare/cartodb-workshop/master/images/edit_metadata.png">
1. Add a title (Map Name) and Description and save
1. Go to "Options" and add "Fixed title" and "Fixed description"
   
    <img width=200 src="https://raw.githubusercontent.com/uclamapshare/cartodb-workshop/master/images/latimes-options.jpg">
1. Find and click the "PUBLISH" button on the top right hand corner of the page
1. Notice the different options to publish your map. Share your map by copying and pasting the "get the link" url in the <a href="https://goo.gl/Yde3w8" target="_blank">class notebook</a>


