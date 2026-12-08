# Ex09 Event Registration Web Application
# Date:06/12/2026
# AIM:
To design, develop and deploy a web application for event registration.

# DESIGN STEPS:
## Step 1:
Create a new frame.

## Step 2:
Select any one preset size of your choice.

## Step 3:
Select the shapes you need.

## Step 4:
Import images as needed.

## Step 5:
Create pages based on your need and link them.

## Step 6:
Validate the HTML and CSS code.

## Step 6:
Publish the website in the given URL.

# DESIGN TOOL:
Figma

# CODE:
## index.html
```

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone-plus" ><img class="image" src="img/image-1.png" />
<img class="saveethalogo" src="img/saveethalogo-1.png" />
<img class="img" src="img/saveethalogo2-1.png" />
<div class="frame" ></div>
<div class="div" ></div>
<div class="text-wrapper" >Login</div>
<div class="text-wrapper-2" >Register</div>
<div class="text-wrapper-3" >born to win</div></div>
</body>
</html>
```
## Globals.css
```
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
/* @FONTWARNING[{"type": "restricted", "family": "Dhurjati-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Dhurjati-Regular";
  src: local("Dhurjati-Regular");
}
/* @FONTWARNING[{"type": "restricted", "family": "Didact Gothic-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Didact Gothic-Regular";
  src: local("Didact Gothic-Regular");
}
```
style.css
```
.iphone-plus {
  background-color: #ffffff;
  width: 100%;
  min-width: 430px;
  min-height: 932px;
  position: relative;
}

.iphone-plus .image {
  position: absolute;
  top: 0;
  left: 0;
  width: 430px;
  height: 932px;
  aspect-ratio: 0.56;
}

.iphone-plus .saveethalogo {
  position: absolute;
  top: 132px;
  left: 113px;
  width: 199px;
  height: 199px;
  aspect-ratio: 1;
  object-fit: cover;
}

.iphone-plus .img {
  position: absolute;
  top: 28px;
  left: 32px;
  width: 381px;
  height: 77px;
  aspect-ratio: 4.97;
  object-fit: cover;
}

.iphone-plus .frame {
  top: 417px;
  position: absolute;
  left: 128px;
  width: 169px;
  height: 57px;
  background-color: #c01919;
}

.iphone-plus .div {
  top: 515px;
  position: absolute;
  left: 128px;
  width: 169px;
  height: 57px;
  background-color: #c01919;
}

.iphone-plus .text-wrapper {
  position: absolute;
  top: 404px;
  left: 174px;
  font-family: "Dhurjati-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-plus .text-wrapper-2 {
  position: absolute;
  top: 498px;
  left: 158px;
  width: 163px;
  font-family: "Dhurjati-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-plus .text-wrapper-3 {
  position: absolute;
  top: 780px;
  left: 158px;
  width: 186px;
  font-family: "Didact Gothic-Regular", Helvetica;
  font-weight: 400;
  color: #ab5656;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}
```
## index.html
```

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone-plus" ><img class="breaking-the-finish" src="img/breaking-the-finish-line-1.png" />
<div class="text-wrapper" >200 MTS</div>
<div class="div" >100 MTS</div>
<div class="star-filled" ><img class="icon" src="img/icon-6.svg" /></div>
<div class="icon-wrapper" ><img class="icon" src="img/icon-2.svg" /></div>
<img class="sports-day-event" src="img/sports-day-event.png" />
<div class="img-wrapper" ><img class="icon" src="img/image.svg" /></div>
<div class="star-filled-2" ><img class="icon" src="img/icon-5.svg" /></div>
<div class="star-filled-3" ><img class="icon" src="img/icon.svg" /></div>
<div class="star-filled-4" ><img class="img" src="img/icon-3.svg" /></div>
<div class="text-wrapper-2" >CRICKET</div>
<div class="text-wrapper-3" >BADMINTON</div>
<div class="text-wrapper-4" >VALLEY BALL</div>
<div class="text-wrapper-5" >400 MTS</div>
<div class="text-wrapper-6" >4-1000 RELAY</div>
<div class="star-filled-5" ><img class="icon-2" src="img/icon-4.svg" /></div></div>
</body>
</html>
```
## globals.css
```

@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");

* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}

html,
body {
  margin: 0;
  min-height: 100%;
}

/* Blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}

a {
  text-decoration: none;
}

/* Custom Font */
@font-face {
  font-family: "Dhurjati-Regular";
  src: local("Dhurjati-Regular");
  font-weight: normal;
  font-style: normal;
}
```
style.css
```

.iphone-plus {
  background-color: #ffffff;
  width: 100%;
  min-width: 453px;
  min-height: 932px;
  position: relative;
}

.iphone-plus .breaking-the-finish {
  position: absolute;
  top: 0;
  left: 0;
  width: 453px;
  height: 932px;
  aspect-ratio: 0.67;
  object-fit: cover;
}

.iphone-plus .text-wrapper {
  position: absolute;
  top: 381px;
  left: 103px;
  font-family: "Dhurjati-Regular", Helvetica;
  font-weight: 400;
  color: #58969f;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-plus .div {
  top: 322px;
  left: 96px;
  position: absolute;
  font-family: "Dhurjati-Regular", Helvetica;
  font-weight: 400;
  color: #58969f;
}

.iphone-plus .star-filled {
  position: absolute;
  top: 280px;
  left: 74px;
  width: 24px;
  height: 42px;
  display: flex;
}

.iphone-plus .icon {
  flex: 1;
  width: 20px;
}

.iphone-plus .icon-wrapper {
  position: absolute;
  top: 233px;
  left: 72px;
  width: 24px;
  height: 42px;
  display: flex;
}

.iphone-plus .sports-day-event {
  position: absolute;
  top: 103px;
  left: 104px;
  width: 245px;
  height: 24px;
}

.iphone-plus .img-wrapper {
  position: absolute;
  top: 339px;
  left: 72px;
  width: 24px;
  height: 42px;
  display: flex;
}

.iphone-plus .star-filled-2 {
  position: absolute;
  top: 390px;
  left: 72px;
  width: 24px;
  height: 42px;
  display: flex;
}

.iphone-plus .star-filled-3 {
  position: absolute;
  top: 440px;
  left: 74px;
  width: 24px;
  height: 42px;
  display: flex;
}

.iphone-plus .star-filled-4 {
  position: absolute;
  top: 488px;
  left: 74px;
  width: 27px;
  height: 42px;
  display: flex;
}

.iphone-plus .img {
  flex: 1;
  width: 22.5px;
}

.iphone-plus .text-wrapper-2 {
  position: absolute;
  top: 174px;
  left: 103px;
  font-family: "Dhurjati-Regular", Helvetica;
  font-weight: 400;
  color: #57959f;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-plus .text-wrapper-4 {
  position: absolute;
  top: 267px;
  left: 103px;
  font-family: "Dhurjati-Regular", Helvetica;
  font-weight: 400;
  color: #58969f;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-plus .text-wrapper-5 {
  position: absolute;
  top: 427px;
  left: 103px;
  font-family: "Dhurjati-Regular", Helvetica;
  font-weight: 400;
  color: #58969f;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-plus .text-wrapper-6 {
  position: absolute;
  top: 477px;
  left: 103px;
  font-family: "Dhurjati-Regular", Helvetica;
  font-weight: 400;
  color: #58969f;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-plus .star-filled-5 {
  position: absolute;
  top: 189px;
  left: 71px;
  width: 28px;
  height: 44px;
  display: flex;
}

.iphone-plus .icon-2 {
  flex: 1;
  width: 23.33px;
}
```
# OUTPUT:
<img width="1535" height="863" alt="EXP9" src="https://github.com/user-attachments/assets/f3928f77-e96a-4def-9cd1-ecabe2df6d0b" />

# RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
