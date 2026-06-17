<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Question Game</title>

<style>
body{
    background:#1e3a8a;
    font-family:Arial,sans-serif;
    text-align:center;
    color:white;
}

.box{
    margin-top:50px;
}

button{
    padding:12px 25px;
    margin:8px;
    border:none;
    border-radius:10px;
    font-size:18px;
    cursor:pointer;
}

.start{
    background:green;
    color:white;
}

.operator{
    background:orange;
    color:white;
}

.back{
    background:red;
    color:white;
}

input{
    padding:10px;
    width:250px;
    border-radius:8px;
    border:none;
    margin:5px;
}

#panel{
    display:none;
}

#operatorPanel{
    display:none;
}

#result{
    margin-top:20px;
    font-size:20px;
    color:yellow;
}
</style>
</head>

<body>

<div id="home" class="box">
<h1 style="color:yellow;">QUESTION GAME</h1>

<button class="start" onclick="showStart()">
START
</button>

<br>

<button class="operator" onclick="showOperator()">
OPRATER
</button>
</div>

<div id="panel" class="box">

<h2>Enter your username</h2>

<input type="text" id="username">

<h2>Enter your code</h2>

<input type="text" id="code">

<br><br>

<button class="start" onclick="submitData()">
SUBMIT
</button>

<button class="back" onclick="goHome()">
BACK
</button>

<div id="result"></div>

</div>

<div id="operatorPanel" class="box">

<h2>ENTER THE CODE</h2>

<input type="text" id="opCode">

<br><br>

<button class="start" onclick="checkOperator()">
LOGIN
</button>

<button class="back" onclick="goHome()">
BACK
</button>

<div id="operatorData"></div>

</div>

<script>

let users = [];

function showStart(){
    home.style.display="none";
    panel.style.display="block";
}

function showOperator(){
    home.style.display="none";
    operatorPanel.style.display="block";
}

function goHome(){
    panel.style.display="none";
    operatorPanel.style.display="none";
    home.style.display="block";
}

function submitData(){

    let user =
    document.getElementById("username").value;

    let code =
    document.getElementById("code").value;

    if(code==="SSK661" || code==="AKSS9"){

        users.push({
            username:user,
            code:code
        });

        result.innerHTML =
        "Thanks for your introduction 😁";

    }else{

        result.innerHTML =
        "Invalid Code ❌";

    }
}

function checkOperator(){

    let code =
    document.getElementById("opCode").value;

    if(code==="MR PAPA"){

        let html="<h2>Saved Data</h2>";

        if(users.length===0){
            html+="No Data Found";
        }

        users.forEach(u=>{
            html+=`
            <p>
            Username: ${u.username}
            <br>
            Code: ${u.code}
            </p>
            `;
        });

        operatorData.innerHTML=html;

    }else{

        operatorData.innerHTML=
        "Invalid Code ❌";

    }
}

</script>

</body>
</html>
