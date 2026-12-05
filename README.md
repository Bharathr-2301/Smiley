# Ex07 Smiley Drawing using HTML5 Canvas
## Date:5/12/2026
## Reference num: 26018941
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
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
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>JavaScript Drawing App</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f0f4f8;
            text-align: center;
            margin: 0;
            padding: 20px;
        }

        h1 {
            color: #333;
        }

        .toolbar {
            background-color: #ffffff;
            padding: 15px;
            margin: 15px auto;
            max-width: 800px;
            border: 1px solid #ccc;
            border-radius: 8px;
        }

        button {
            padding: 8px 14px;
            margin: 4px;
            font-size: 14px;
            cursor: pointer;
            background-color: #4CAF50;
            color: white;
            border: none;
            border-radius: 5px;
        }

        button:hover {
            background-color: #45a049;
        }

        .clear-btn {
            background-color: #e74c3c;
        }

        .clear-btn:hover {
            background-color: #c0392b;
        }

        label {
            margin-left: 10px;
            font-size: 14px;
            color: #333;
        }

        canvas {
            background-color: white;
            border: 2px solid #333;
            border-radius: 5px;
            cursor: crosshair;
            touch-action: none; /* Prevents scrolling while drawing on touchscreens */
        }
    </style>
</head>
<body>

    <h1>Drawing Application</h1>

    <div class="toolbar">
        <button onclick="setTool('brush')">Brush</button>
        <button onclick="setTool('line')">Line</button>
        <button onclick="setTool('rectangle')">Rectangle</button>
        <button onclick="setTool('circle')">Circle</button>
        <button onclick="setTool('eraser')">Eraser</button>
        <button class="clear-btn" onclick="clearCanvas()">Clear Canvas</button>

        <br><br>

        <label>Color:
            <input type="color" id="colorPicker" value="#000000">
        </label>

        <label>Line Width:
            <input type="range" id="lineWidth" min="1" max="20" value="3">
        </label>

        <label>Selected Tool: <b id="toolName">brush</b></label>
    </div>

    <canvas id="myCanvas" width="800" height="450"></canvas>

    <script>
        let canvas = document.getElementById("myCanvas");
        let ctx = canvas.getContext("2d");

        let tool = "brush";
        let isDrawing = false;
        let startX = 0;
        let startY = 0;

        function setTool(selectedTool) {
            tool = selectedTool;
            document.getElementById("toolName").innerText = selectedTool;
        }

        function getPosition(e) {
            let rect = canvas.getBoundingClientRect();
            return {
                x: (e.clientX - rect.left) * (canvas.width / rect.width),
                y: (e.clientY - rect.top) * (canvas.height / rect.height)
            };
        }

        canvas.addEventListener("pointerdown", function(e) {
            isDrawing = true;
            let pos = getPosition(e);
            startX = pos.x;
            startY = pos.y;

            if (tool === "brush" || tool === "eraser") {
                ctx.beginPath();
                ctx.moveTo(startX, startY);
            }
        });

        canvas.addEventListener("pointermove", function(e) {
            if (!isDrawing) return;

            let pos = getPosition(e);
            let color = document.getElementById("colorPicker").value;
            let width = document.getElementById("lineWidth").value;

            ctx.lineWidth = width;
            ctx.lineCap = "round";

            if (tool === "brush") {
                ctx.strokeStyle = color;
                ctx.lineTo(pos.x, pos.y);
                ctx.stroke();
            } else if (tool === "eraser") {
                ctx.strokeStyle = "white";
                ctx.lineTo(pos.x, pos.y);
                ctx.stroke();
            }
        });

        canvas.addEventListener("pointerup", function(e) {
            if (!isDrawing) return;
            isDrawing = false;

            let pos = getPosition(e);
            let endX = pos.x;
            let endY = pos.y;
            let color = document.getElementById("colorPicker").value;
            let width = document.getElementById("lineWidth").value;

            ctx.strokeStyle = color;
            ctx.lineWidth = width;

            if (tool === "line") {
                ctx.beginPath();
                ctx.moveTo(startX, startY);
                ctx.lineTo(endX, endY);
                ctx.stroke();
            } else if (tool === "rectangle") {
                ctx.strokeRect(startX, startY, endX - startX, endY - startY);
            } else if (tool === "circle") {
                let dx = endX - startX;
                let dy = endY - startY;
                let radius = Math.sqrt(dx * dx + dy * dy);
                ctx.beginPath();
                ctx.arc(startX, startY, radius, 0, 2 * Math.PI);
                ctx.stroke();
            }
        });

        function clearCanvas() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
        }
    </script>

</body>
</html>

```



## OUTPUT

![alt text](../image.png)


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
