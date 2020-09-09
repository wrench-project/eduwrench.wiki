# HowTo: Editing Figures 

**Note**: To quickly edit any text content, open the svg in a text editor and edit the text directly. In most cases, the resulting svg will look fine. If it doesn't look exactly how you like, then use [Draw.io](https://www.draw.io/) (see below). 

## Importing Figures

SVG figures are created using the free tool, [draw.io](https://www.draw.io/). 

To import and edit one of the SVG figures, follow these steps:

1. Open [draw.io](https://www.draw.io/) in the browser. 
2. Upload the SVG you would like to edit using one of the following methods:
    - if this menu appears when you open [draw.io](https://www.draw.io/), then select `Open Existing Diagram`, and upload the SVG <img width="415" alt="screen shot 2018-10-09 at 10 45 39 am" src="https://user-images.githubusercontent.com/19616012/46697562-9e944580-cbb0-11e8-9a1b-8cc8b45d805a.png">

    - if that menu doesn't appear, upload the SVG by clicking `File -> Import from -> Device` <img width="643" alt="screen shot 2018-10-09 at 10 47 19 am" src="https://user-images.githubusercontent.com/19616012/46697632-c683a900-cbb0-11e8-9b0c-b1a5abbe1554.png">

## Formatting

All figures currently have the following formatting (this could be out of date):

 - Figure text font: Garamond
 - Figure text header size: 20 non bold
 - Figure text header color: black 
 - Figure text description size: 16 non bold
 - Figure text description color: 666666
 - Width should be no more than 960px as that is the width of the content on the jekyll site at the moment

## Exporting With Your Changes

To export the SVG after you have made changes, follow these steps:
1. Select all elements (either by click and drag or `Cmd+a`)
2. Click `File -> Export as -> SVG...` 

<img width="661" alt="screen shot 2018-10-09 at 10 48 35 am" src="https://user-images.githubusercontent.com/19616012/46697717-f5018400-cbb0-11e8-87c0-5f1d31a1eaff.png">

3. Select `Transparent Background`, `Selection Only -> Crop`, `Include a copy of my diagram`, the click `Export`

<img width="413" alt="screen shot 2018-10-09 at 10 48 46 am" src="https://user-images.githubusercontent.com/19616012/46697733-0480cd00-cbb1-11e8-89c5-92400b503b54.png">

4. Usually, the file you exported will be saved to `Downloads`. Replace the original SVG with the new SVG, the commit the changes to master.

## Sourcing Icons

Icons used in the figures can be found on draw.io by typing in the desired object (for example "tower server") into the search bar on the left toolbar and progressing through "More Results". 

## Adding <span> tags for dynamic figures (in eduwrench/web/_includes/simulation_imgs)

Often, we want the Simulation app to change elements of a figure when the user changes simulation input values. This is done "by hand", by adding <span class="xxx"> </span> tags in the .svg file, where "xxx" can then be used in the Javascript to modify the span content on-the-fly.