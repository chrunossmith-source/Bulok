<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Harvey Chiva | Horror Portfolio</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family: 'Courier New', monospace;
}

body{
    background:#000;
    color:#ddd;
    overflow-x:hidden;
}

.hero{
    height:100vh;
    display:flex;
    flex-direction:column;
    justify-content:center;
    align-items:center;
    text-align:center;
}

h1{
    font-size:4rem;
    color:#b30000;
    text-shadow:0 0 20px red;
}

.glitch{
    animation: glitch 0.2s infinite alternate;
}

@keyframes glitch{
    from{transform:translateX(-2px);}
    to{transform:translateX(2px);}
}

section{
    max-width:900px;
    margin:auto;
    padding:60px 20px;
}

.card{
    border:1px solid #500;
    background:#111;
    padding:20px;
    margin:20px 0;
}

#jumpscare{
    position:fixed;
    inset:0;
    background:url('https://images.unsplash.com/photo-1509248961158-e54f6934749c') center/cover;
    display:none;
    z-index:9999;
}

.flash{
    animation: scare 0.3s forwards;
}

@keyframes scare{
    from{opacity:0;}
    to{opacity:1;}
}

button{
    background:#900;
    color:white;
    border:none;
    padding:12px 24px;
    cursor:pointer;
}
</style>
</head>
<body>

<div class="hero">
    <h1 class="glitch">HARVEY CHIVA</h1>
    <p>Welcome to the darkness...</p>
    <br>
    <button onclick="jumpScare()">Enter If You Dare</button>
</div>

<section>
    <div class="card">
        <h2>About Me</h2>
        <p>Designer, creator, and horror enthusiast.</p>
    </div>

    <div class="card">
        <h2>Projects</h2>
        <p>👁 Horror Web Designs</p>
        <p>👁 Dark-Themed Portfolios</p>
        <p>👁 Creative Visual Effects</p>
    </div>
</section>

<div id="jumpscare"></div>

<script>
function jumpScare(){
    const scare = document.getElementById("jumpscare");

    scare.style.display = "block";
    scare.classList.add("flash");

    setTimeout(()=>{
        scare.style.display = "none";
        scare.classList.remove("flash");
    }, 500);
}
</script>

</body>
</html>
