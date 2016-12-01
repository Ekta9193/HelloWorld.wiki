``Welcome to the HelloWorld wiki!

# Temp
`<!DOCTYPE html>
<html>
<head>
<style>
#myDIV {
    width: 100px;
    height: 100px;
    background-color: coral;
    color: green;
    position: absolute;
    -webkit-animation: mymove 5s infinite; /* Chrome, Safari, Opera */
    animation: mymove 5s infinite;
    clip: rect(0,100px,100px,0);
}

/* Chrome, Safari, Opera */
@-webkit-keyframes mymove {
    50% {clip: rect(0,50px,50px,0);
	
	}
}

/* Standard syntax */
@keyframes mymove {
    50% {clip: rect(0,50px,50px,0);}
}
</style>
</head>
<body>

<p>The clip property is <em>animatable</em> in CSS, but the animation does not work as expected.</p>
<p><b>Note:</b> CSS Animations do not work in Internet Explorer 9 and earlier versions.</p>

<div id="myDIV">
  <h1>myDIV</h1>
</div>

</body>
</html>`


