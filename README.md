<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Message</title>

<style>
body{
    margin:0;
    height:100vh;
    background:black;
    color:white;
    font-family:Courier New, monospace;
    display:flex;
    justify-content:center;
    align-items:center;
    text-align:center;
    overflow:hidden;
}

.page{
    max-width:700px;
    padding:30px;
    position:relative;
    z-index:2;
}

button{
    margin-top:30px;
    padding:12px 25px;
    font-size:16px;
    border:none;
    background:pink;
    color:black;
    cursor:pointer;
}

#page2{
    display:none;
    line-height:1.8;
    font-size:20px;
}

/* floating items */
.float{
    position:absolute;
    bottom:-50px;
    animation:floatUp 8s linear infinite;
}

@keyframes floatUp{
    from{
        transform:translateY(0);
        opacity:1;
    }
    to{
        transform:translateY(-120vh);
        opacity:0;
    }
}
</style>
</head>

<body>

<div class="page">

<div id="page1">
<h2>Click to read</h2>
<button onclick="nextPage()">open</button>
</div>

<div id="page2">

<p>
I don't even know if you'll ever read this.<br><br>

But if you do... I just want you to know,<br>
I still think about you sometimes.<br><br>

We both tried. We both cared.<br>
But the universe just never gave us enough space to become "us".<br><br>

I just wonder... if we had met at a different point in life,<br>
would the ending have been different?<br><br>

Anyway, I hope you're doing okay<br>
even though we're not in each other's lives anymore.
</p>

</div>

</div>

<script>
function nextPage(){
    document.getElementById("page1").style.display="none";
    document.getElementById("page2").style.display="block";
}

/* floating hearts and sunflowers */
setInterval(()=>{
    const item=document.createElement("div");
    item.className="float";

    const icons=["🌻","💗"];
    item.innerHTML=icons[Math.floor(Math.random()*icons.length)];

    item.style.left=Math.random()*100+"vw";
    item.style.fontSize=(Math.random()*25+20)+"px";

    document.body.appendChild(item);

    setTimeout(()=>{
        item.remove();
    },8000);

},500);
</script>

</body>
</html>
