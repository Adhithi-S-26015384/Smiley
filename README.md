# Ex07 Smiley Drawing using HTML5 Canvas
## Date:22.12.2026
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




    const canvas = document.getElementById('board');
    const ctx = canvas.getContext('2d');
    let tool = 'line';
    let start = null;
    let snapshot;
    
    // Choose a tool
    document.querySelectorAll('.tool').forEach(button => {
      button.addEventListener('click', () => {
        document.querySelector('.tool.active').classList.remove('active');
        button.classList.add('active');
        tool = button.dataset.tool;
      });
    });
    
    // Mouse position on the canvas
    function position(e) {
      const box = canvas.getBoundingClientRect();
      return {
        x: (e.clientX - box.left) * canvas.width / box.width,
        y: (e.clientY - box.top) * canvas.height / box.height
      };
    }
    
    function draw(end) {
      ctx.beginPath();
      if (tool === 'line' || tool === 'eraser') {
        ctx.moveTo(start.x, start.y);
        ctx.lineTo(end.x, end.y);
      } else if (tool === 'rectangle') {
        ctx.rect(start.x, start.y, end.x - start.x, end.y - start.y);
      } else if (tool === 'circle') {
        const radius = Math.hypot(end.x - start.x, end.y - start.y);
        ctx.arc(start.x, start.y, radius, 0, 2 * Math.PI);
      }
      ctx.stroke();
    }
    
    canvas.addEventListener('pointerdown', e => {
      canvas.setPointerCapture(e.pointerId);
      start = position(e);
      snapshot = ctx.getImageData(0, 0, canvas.width, canvas.height);
      ctx.strokeStyle = tool === 'eraser' ? 'white' : document.getElementById('color').value;
      ctx.lineWidth = document.getElementById('width').value;
      ctx.lineCap = 'round';
    });
    
    canvas.addEventListener('pointermove', e => {
      if (!start) return;
      const now = position(e);
      if (tool === 'eraser') {
        draw(now);
        start = now;
      } else {
        ctx.putImageData(snapshot, 0, 0); // remove the old preview
        draw(now);
      }
    });
    
    canvas.addEventListener('pointerup', () => start = null);
    canvas.addEventListener('pointercancel', () => start = null);
    
    document.getElementById('clear').addEventListener('click', () => {
      ctx.clearRect(0, 0, canvas.width, canvas.height);
    });

## OUTPUT

<img width="953" height="562" alt="image" src="https://github.com/user-attachments/assets/038b9f7a-571b-43ff-be4a-abe7859550ca" />


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
