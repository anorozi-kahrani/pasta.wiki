Welcome to the pasta wiki!
<!DOCTYPE html>
<!-- saved from url=(0068)file:///Users/kevinbaffour/Desktop/codeDesign%20Portfolio/R2-D2.html -->
<html><head><meta http-equiv="Content-Type" content="text/html; charset=windows-1252"></head><body>
 <canvas id="myCanvas" width="600" height="600" style="border:1px solid #d3d3d3;">
 Your browser does not support the HTML5 canvas tag.</canvas>
 <script>
 var canvas = document.getElementById("myCanvas");
 var ctx = canvas.getContext("2d");

 var y = canvas.width / 2;
 var x = canvas.height / 2;

 //arc(x,y,r,startangle,endangle)
 
 ctx.lineWidth = 2; //thickens the lines//

 function drawCircle(r){
    ctx.beginPath();
    ctx.arc(x,330,r,0,2*Math.PI);
    ctx.stroke();
    ctx.fillStyle = 'red';
	//ctx.fill();  
 };
(function(){
 drawCircle(15);

 //Top torso curve 1//

ctx.moveTo(x-90,120);
ctx.quadraticCurveTo(x+15, 100, 390, 120);
ctx.stroke();

 //Top torso curve 2//

ctx.moveTo(x-90,100);
ctx.quadraticCurveTo(x+15, 80, 390, 100);
ctx.stroke();

 //Top torso curve //

ctx.moveTo(x-90,95);
ctx.quadraticCurveTo(x+10, 75, 390, 95);
ctx.stroke();
 
 //drawCircle(20);
 })();

//Top circle//
ctx.beginPath();
ctx.arc(x,29,15,0,2*Math.PI);
ctx.stroke();
//ctx.fillStyle = 'lightgrey';
//ctx.fill();

//little circles 1 //
ctx.beginPath();
ctx.arc(x+20,y+120,7,0,2*Math.PI);
ctx.stroke();
//ctx.fillStyle = 'grey';
//ctx.fill();

//little circles2//
ctx.beginPath();
ctx.arc(x-20,y+120,7,0,2*Math.PI);
ctx.stroke();
//ctx.fillStyle = 'grey';
//ctx.fill();

//bolt 1//
ctx.beginPath();
ctx.arc(x-26,40,4,0,2*Math.PI);
ctx.stroke();
//ctx.fillStyle = 'grey';
//ctx.fill();

//bolt 2//
ctx.beginPath();
ctx.arc(x+26,40,4,0,2*Math.PI);
ctx.stroke();
//ctx.fillStyle = 'grey';
//ctx.fill();

//head semi circles//
function head (){
 ctx.beginPath();
 ctx.arc(x, y-210, 90, 0, Math.PI, true);
 ctx.strokeStyle = 'black';
 ctx.stroke();
};
head();

//right  line//
ctx.moveTo(x+90,y+40);//straight line for elbow curve..
ctx.lineTo(x+90,y-210);
ctx.stroke();

//leftline//

ctx.moveTo(x-90,y+40);
ctx.lineTo(x-90,y-210);
ctx.stroke();

//right elbow line//

ctx.moveTo(x+120,y+10);
ctx.quadraticCurveTo(x+114, y-29, 420, 240);
ctx.stroke();

//left elbow//
ctx.moveTo(x-120,y-70);
ctx.quadraticCurveTo(x-114, y-35, 180, 310);
ctx.stroke();

//top belly line1//
ctx.moveTo(x-90,y+40);
//ctx.lineTo(x-120,-10);
ctx.quadraticCurveTo(x+15, y+65, 390, 339);
ctx.stroke();

//lower belly line2//
ctx.moveTo(x-80,y+65);
ctx.quadraticCurveTo(x+20, y+84, 377, 366);
ctx.stroke();

//right short line for belly line 2//
ctx.moveTo(x+90, y+40);
ctx.lineTo(x+75, y+68);
ctx.stroke();

//left short line for belly line 2//
ctx.moveTo(x-80, y+65);
ctx.lineTo(x-90, y+40);
ctx.stroke();

//short left line from lower belly//
ctx.moveTo(x-30, y+72);
ctx.lineTo(x-22, y+115);
ctx.stroke();

//short right line from lower belly//
ctx.moveTo(x+30, y+74);
ctx.lineTo(x+22, y+115);
ctx.stroke();

//lowershort right line from lower belly//
ctx.moveTo(x+23, y+125);
ctx.lineTo(x+35, y+165);
ctx.stroke();

//lowershort left line from lower belly//
ctx.moveTo(x-23, y+125);
ctx.lineTo(x-35, y+165);
ctx.stroke();

//lowershort right join//
ctx.moveTo(x+35, y+165);
ctx.lineTo(x+48, y+254);
ctx.stroke();

//lowershort left join//
ctx.moveTo(x-35, y+165);
ctx.lineTo(x-48, y+254);
ctx.stroke();

//straight line//
ctx.moveTo(x+50, y+254);
ctx.lineTo(x-50, y+254);
ctx.stroke();

//left side line//
ctx.moveTo(x-20, y+165);
ctx.lineTo(x-48, y+254);
ctx.stroke();

//right side line//
ctx.moveTo(x+20, y+165);
ctx.lineTo(x+48, y+254);
ctx.stroke();

//lower straight line//
ctx.moveTo(x+22, y+165);
ctx.lineTo(x-22, y+165);
ctx.stroke();

ctx.moveTo(x+50, y+254);
ctx.lineTo(x-50, y+254);
ctx.stroke();

//right fist//
ctx.moveTo(x+100, y+70);
ctx.lineTo(x+118-48, y+160);
ctx.stroke();

ctx.moveTo(x+135, y+70);
ctx.lineTo(x+118+48, y+160);
ctx.stroke();

ctx.moveTo(x+164, y+160);
ctx.lineTo(x+118-50, y+160);
ctx.stroke();

//left fist//
ctx.moveTo(x-135, y+70);
ctx.lineTo(x-118-48, y+160);
ctx.stroke();

//right fistline//
ctx.moveTo(x-118+20, y+70);
ctx.lineTo(x-118+44, y+160);
ctx.stroke();

//bottom line//
ctx.moveTo(x-118+46, y+160);
ctx.lineTo(x-118-50, y+160);
ctx.stroke();

//Right-shadowline//
ctx.moveTo(x+118-45, y+155);
ctx.quadraticCurveTo(370, 475, 340, 372);
ctx.stroke();

//Left-shadowline//
ctx.moveTo(x-75, y+162);
ctx.quadraticCurveTo(240, 450, 258, 372);
ctx.stroke();

//top small line//
ctx.moveTo(x+30, y-290);
ctx.lineTo(x-30, 10);
ctx.stroke();

//bottom small line//
ctx.moveTo(x+35, y-250);
ctx.lineTo(x-35, 50);
ctx.stroke();

//top right curve//
ctx.moveTo(x+30,y-290);
ctx.quadraticCurveTo(x+35, y-275, 335, 50);
ctx.stroke();

//top left curve//
ctx.moveTo(x-30,y-290);
ctx.quadraticCurveTo(x-35, y-275, 265, 50);
ctx.stroke();


//ctx.rect(x-251,y-282,50,50);
//ctx.stroke();
//==============================

//function roundRect(a, b, w, h, radius)
//{
  
  //var r = a + w;
  //var b = b + h;
  //ctx.beginPath();
  //ctx.strokeStyle="black";
  //ctx.lineWidth="2";
  //ctx.moveTo(a+radius, b);
  //ctx.lineTo(r-radius, b);
  //ctx.quadraticCurveTo(r, b, r, b+radius);
  //ctx.lineTo(r, b+h-radius);
  //ctx.quadraticCurveTo(r, b, r-radius, b);
  //ctx.lineTo(x+radius, b);
  //ctx.quadraticCurveTo(a, b, a, b-radius);
  //ctx.lineTo(x, y+radius);
  //ctx.quadraticCurveTo(a, b, a+radius, b);
  //ctx.stroke();
//}
//roundRect(x+150, y+150, 60, 60, 20);

//rounded edge square//right arm(new)
//********************//

function roundRect(x, y, w, h, radius)
{
  
  var r = x + w;
  var b = y + h;
  ctx.beginPath();
  ctx.strokeStyle="black";
  ctx.lineWidth="2";
  ctx.moveTo(x+radius, y);
  ctx.lineTo(r-radius, y);
  ctx.quadraticCurveTo(r, y, r, y+radius);
  ctx.lineTo(r, y+h-radius);
  ctx.quadraticCurveTo(r, b, r-radius, b);
  ctx.lineTo(x+radius, b);
  //ctx.quadraticCurveTo(x, b, x, b-radius);
  //ctx.lineTo(x, y+radius);
  //ctx.quadraticCurveTo(x, y, x+radius, y);
  ctx.stroke();
  ctx.lineWidth = 3;

}
//top right shoulder//
roundRect(x+80, y-170, 60, 108, 10);

//top left shoulder//
roundRect(x-80, 230, -60, -100, -10);

//righthand//
roundRect(x+80, 310, 60, 60, 10);

//lefthand//
roundRect(x-80, y+70, -60, -60, -10);

//middle square//
ctx.strokeStyle = "#FF0000";
ctx.strokeRect(x-25, y-140, 50, 110);



//-----------------------------------------
//var my_gradient = ctx.createLinearGradient(0, 0, 0, 170);
//my_gradient.addColorStop(0, "black");
//my_gradient.addColorStop(1, "white");
//ctx.fillStyle = my_gradient;
//ctx.fillRect(20, 20, 150, 100);
//-----------------------------------------



//--R2-D2---//

ctx.font = "40px Arial";
ctx.fillText("R2-D2", 12, 49);

var my_gradient = ctx.createLinearGradient(50, 0, 0, 170);

//my_gradient.addColorStop(0, "black");
//my_gradient.addColorStop(1, "white");
//ctx.fillStyle = my_gradient;
//ctx.fillRect(10, 20, 150, 100);

//*****************************************//


 </script>

 
 
</body></html>``
