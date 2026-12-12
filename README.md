# Ex07 Smiley Drawing using HTML5 Canvas
## Date:12.12.2026
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM
```
<html>
    <head>
        <title>BE HAPPY</title>
    </head>
<body bgcolor="lavender">
<center>
    <canvas id="circle" height="700" width="800" 
        style="border:20px">
    </canvas>
</center>

    <script>
        var c=document.getElementById("circle");
        var ctx=c.getContext("2d");

        ctx.beginPath();
        ctx.arc(260, 230, 170, 0,  2*Math.PI);
        ctx.fillStyle="lightblue";
        ctx.fill();
        ctx.strokeStyle="red";
        ctx.lineWidth = 2;
        ctx.stroke();

        ctx.beginPath();
        ctx.arc(200, 185, 20, 0, 2*Math.PI);
        ctx.fillStyle="red";
        ctx.fill();
        ctx.strokeStyle="steelblue";
        ctx.stroke();

        ctx.beginPath();
        ctx.arc(300, 185, 20, 0, 2*Math.PI);
        ctx.fill();
        ctx.stroke();

        ctx.beginPath();
        ctx.arc(250, 260, 80, 0, Math.PI);
        ctx.stroke();
        ctx.font="40px Arial";
        ctx.fillStyle = "skyblue";
        ctx.fillText("Jayasri A(26014582)",60,490);  
    </script>
</body>
</html>
```


## OUTPUT

![alt text](image.png)

## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
