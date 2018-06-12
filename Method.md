The goal of the DICE Cards project was to create a webpage that the U.S. Navy's communication team can use ashore and at sea to introduce them to the concepts and applications of the DICE Model.  

## **USER RESEARCH**

Project stakeholders are the Navy’s communication leadership team and the team responsible for developing training. Constituents are the Navy’s Mass Communication Specialists.

### Constituent persona

<img src="https://jemcmillan.github.io/dicecards/images/persona.png" width="600">

### Assumed Constraints

The project is intended to be used by Sailors at ashore and at sea. Sailors ashore will have internet access at work and at home and will have mobile device access at almost all times. However, Sailors at sea, will have access to a computers and mobile devices but will only be able to connect to the internet intermittently. 

To meet the needs of both Sailors ashore and at sea, the site needs:

* To be designed for mobile first, but responsive for all devices
* To be able to serve as a stand-alone web package that can be run on a device not connected to the internet
* To have a very small file size
* To make sense as printed product

## **STORYBOARD**

The first major step for the project was to determine the scope of the DICE Cards site. DICE Cards support a 600-plus page Navy training manual and the intent was to build a site that introduced major concepts of the DICE Model but didn’t overwhelm users with information.

To determine an appropriate scope, a storyboard was developed that highlighted the most important ideas for each stage of the DICE Model.

### Introduction to DICE
<img src="https://jemcmillan.github.io/dicecards/images/intro.png" width="500">

### Define the Problem
<img src="https://jemcmillan.github.io/dicecards/images/define.png" width="500">

### Ideate Solutions
<img src="https://jemcmillan.github.io/dicecards/images/ideate.png" width="500">

### Evaluate Effects
<img src="https://jemcmillan.github.io/dicecards/images/evaluate.png" width="500">

## **DICE CARD ELEMENTS & WIREFRAME**  
<img src="https://jemcmillan.github.io/dicecards/images/wireframe.png" width="250">

DICE Cards typically have the following elements:  
* Card number in the upper left corner
* Card title that describes the DICE Card type:
    1. Introduction card
    1. Define card
    1. Ideate card
    1. Create card
    1. Evaluate card
    1. Tool card
* DICE graphic that supports to the card title.
* Topic Sub-title that describe what the card is specifically about.
* Sub-topic header adds additional information to the sub-title.
* Graphic that supports the DICE Card.
* Content headers 
* Content
* Navigation buttons that take you forward and backwards through the DICE Cards.

### **BRANDING INDICATORS**
<img src="https://jemcmillan.github.io/dicecards/images/palette.png" width="250">

There are two main branding indicators for the project:  the DICE graphic and the color palette. The DICE graphic is a modeled after the British Design Council’s Double Diamond process model. The color palette is based on ocean and desert colors.

Colors for each section are:
1. Intro /  #5d5061
1. Define / #557a95
1. Ideate / #379683
1. Create / #7395ae
1. Evaluate / #b1a296

### **SITE ORGANIZATION**

The site is organized as a set of information cards that can be viewed sequentially. If users are only interested in a specific DICE Card, that card can be accessed directly by using the menu page. 

There are six distinct groups of DICE Cards:

1. Introduction cards: These cards introduce the user the DICE Model, design thinking, human-centered design and the British Design Council’s Diamond Model. The final card in this set presents the full DICE Model and links to each stage of the model.
1. Define the Problem cards: These cards explain the Define stage of the model and link to six DICE Tool cards.
1. Ideate Solutions cards: These cards explain the Ideation stage of the model and link to five DICE Tool cards.
1. Create Content and Experiences cards: These cards explain the Create stage of the model and link to four DICE Tool cards.
1. Evaluate Effects cards: These cards explain the Evaluate stage of the model and link to two DICE Tool cards.
1. DICE Tool cards: These cards explain supporting concepts that are used in the DICE Model.

### Site Map
<img src="https://jemcmillan.github.io/dicecards/images/site-map.png" width="100%">

### **SITE BUILD**

The site was hand-coded in Atom and is hosted on the author’s Github site: https://github.com/jemcmillan/dicecards/tree/master

A basic page template using a six-column CSS grid layout was coded to recreate the wireframe document.

### Header

Standardized metadata was placed in the header for each page. The metadata helps with discoverability and, by using open-graph protocol, with social sharing.

### Body structure

The body of each page follows a standard structure using the six-column CSS grid. Six grid variations were used to design the cards with each grid layout having up to nine items:

Item 1 is the card number, page title and link back to the menu page.
Item 2 is the DICE graphic
Item 3 is the card title
Item 4 is a support graphic
Items 5 – 8 are text or graphic content blocks
Item 9 is the footer with navigation buttons

### Working Site

The working site can be viewed at: https://jemcmillan.github.io/dicecards/index.html
