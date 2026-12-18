# Ex08 Event Registration Web Application
## Date:11.12.26

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
```
Page 1
    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-medium" ><div class="text-wrapper" >Saveetha Engineering College</div>
<img class="rectangle" src="img/rectangle-1.svg" />
<div class="div" >Log In</div>
<img class="whatsapp-image" src="img/whatsapp-image-2026-12-11-at-1-47-42-PM-1.png" /></div>
</body>
</html>

globals.css
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Regular";
  src: local("Inter-Regular");
}
style.css

.android-medium {
  background-color: #ffffff;
  width: 100%;
  min-width: 700px;
  min-height: 840px;
  position: relative;
}

.android-medium .text-wrapper {
  position: absolute;
  top: 34px;
  left: 128px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #3f119b;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .rectangle {
  position: absolute;
  top: 343px;
  left: 275px;
  width: 150px;
  height: 64px;
}

.android-medium .div {
  position: absolute;
  top: 356px;
  left: 321px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.android-medium .whatsapp-image {
  position: absolute;
  top: 124px;
  left: 275px;
  width: 159px;
  height: 153px;
  aspect-ratio: 1.04;
  object-fit: cover;
}
Page 2

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-medium" ><div class="text-wrapper" >EVENT HUB:</div>
<p class="coding-competition" ><span class="span" >Coding competition <br/> </span>
<span class="text-wrapper-2" >→12.12.26<br/> →1pm to 3 pm <br/> → Auditorium</span></p>
<p class="singing-competition" ><span class="span" >Singing competition <br/></span>
<span class="text-wrapper-3" >&nbsp;</span>
<span class="text-wrapper-4" >→13.12.26<br/> →10am to 12:30pm<br/> →Latice hall</span></p>
<p class="dancing-competition" ><span class="span" >Dancing competition <br/></span>
<span class="text-wrapper-5" > →13.12.26<br/> →8am to 10am<br/> →Majestorium</span></p></div>
</body>
</html>

globals.css

@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Regular";
  src: local("Inter-Regular");
}
style.css
.android-medium {
  background-color: #ffffff;
  width: 100%;
  min-width: 700px;
  min-height: 840px;
  display: flex;
  flex-direction: column;
}

.android-medium .text-wrapper {
  margin-left: 66px;
  width: 309px;
  height: 73px;
  margin-top: 50px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #5a1b7a;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .coding-competition {
  margin-left: 70px;
  width: 407px;
  height: 149px;
  margin-top: 53px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: transparent;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .span {
  color: #000000;
}

.android-medium .text-wrapper-2 {
  color: #25649b;
  font-size: 24px;
}

.android-medium .singing-competition {
  margin-left: 72px;
  width: 347px;
  height: 157px;
  margin-top: 31px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: transparent;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .text-wrapper-3 {
  color: #4148aa;
}

.android-medium .text-wrapper-4 {
  color: #4148aa;
  font-size: 24px;
}

.android-medium .dancing-competition {
  margin-left: 68px;
  width: 409px;
  height: 168px;
  margin-top: 42px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: transparent;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .text-wrapper-5 {
  color: #3438ac;
  font-size: 24px;
}

Page 3


    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-medium" ><p class="EVENT-REGISTRATION" ><span class="text-wrapper" >EVENT REGISTRATION<br/></span>
<span class="span" >Register for your favourite event!</span></p>
<div class="div" >Name:</div>
<img class="rectangle" src="img/rectangle-2.svg" />
<div class="text-wrapper-2" >enter your name</div>
<div class="text-wrapper-3" >Phone No:</div>
<div class="rectangle-2" ></div>
<div class="text-wrapper-4" >enter your mobile no.</div>
<div class="text-wrapper-5" >Email ID:</div>
<div class="rectangle-3" ></div>
<div class="text-wrapper-6" >enter your mail id</div>
<div class="text-wrapper-7" >Event:</div>
<div class="rectangle-4" ></div>
<div class="text-wrapper-8" >select an event</div>
<div class="rectangle-5" ></div>
<div class="text-wrapper-9" >SUBMIT</div></div>
</body>
</html>

globals.css

@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");

* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}

html,
body {
  margin: 0px;
  min-height: 100%;
}

/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}

a {
  text-decoration: none;
}

/* @FONTWARNING[{"type":"restricted","family":"Inter-Bold","weight":"400","style":"normal","allowsCrossOrigin":false}] */
@font-face {
  font-family: "Inter-Bold";
  src: local("Inter-Bold");
}

/* @FONTWARNING[{"type":"restricted","family":"Inter-Regular","weight":"400","style":"normal","allowsCrossOrigin":false}] */
@font-face {
  font-family: "Inter-Regular";
  src: local("Inter-Regular");
}

style.css

.android-medium {
  background-color: #ffffff;
  width: 100%;
  min-width: 700px;
  min-height: 840px;
  position: relative;
}

.android-medium .EVENT-REGISTRATION {
  position: absolute;
  top: 47px;
  left: 25px;
  width: 605px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 400;
  color: transparent;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .text-wrapper {
  font-weight: 700;
  color: #000000;
}

.android-medium .span {
  font-family: "Inter-Regular", Helvetica;
  color: #79318f;
}

.android-medium .div {
  position: absolute;
  top: 203px;
  left: 38px;
  width: 169px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .rectangle {
  position: absolute;
  top: 186px;
  left: 140px;
  width: 272px;
  height: 60px;
}

.android-medium .text-wrapper-2 {
  position: absolute;
  top: 203px;
  left: 164px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .text-wrapper-3 {
  position: absolute;
  top: 295px;
  left: 34px;
  width: 130px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .rectangle-2 {
  position: absolute;
  top: 290px;
  left: 164px;
  width: 274px;
  height: 52px;
  background-color: #d9d9d9;
}

.android-medium .text-wrapper-4 {
  position: absolute;
  top: 301px;
  left: 180px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .text-wrapper-5 {
  position: absolute;
  top: 392px;
  left: 34px;
  width: 106px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.android-medium .rectangle-3 {
  position: absolute;
  top: 376px;
  left: 158px;
  width: 286px;
  height: 59px;
  background-color: #d9d9d9;
}

.android-medium .text-wrapper-6 {
  position: absolute;
  top: 392px;
  left: 207px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .text-wrapper-7 {
  position: absolute;
  top: 469px;

## OUTPUT:
page 1 
<img width="1920" height="1080" alt="Screenshot (105)" src="https://github.com/user-attachments/assets/00d38473-6211-418f-82d2-8d7e6970a2da" />
page 2
<img width="1920" height="1080" alt="Screenshot (106)" src="https://github.com/user-attachments/assets/1d21b2df-70e1-40c1-b502-49ed7008ea0b" />
page 3
<img width="1920" height="1080" alt="Screenshot (107)" src="https://github.com/user-attachments/assets/60d925d0-7582-489e-aa28-6f9391b64e8f" />


## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
