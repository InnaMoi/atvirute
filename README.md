<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Atvirutė</title>
</head>
<body>
    <h1>Su mokytojų diena! 🌸</h1>
    <p>Ačiū, kad mus mokinate! 🥰</p>
    <img id="gėlė" src="https://images.unsplash.com/photo-1490750967868-88aa4486c946?q=80&w=870&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D" alt="">
    
        <button onclick="keisti()">Spalvų magija 🌈</button>

        <script>
            const spalvos = ['lightyellow', 'lightblue', 'lightpink', 'lightpurple','levander'];
            const paveikslėliai = [
                'https://media.istockphoto.com/id/2189951469/photo/dahlias.jpg?s=1024x1024&w=is&k=20&c=BqIEx1sO37qgwAXwXmbh65amSzgR0rwXutsw0VVmcSE=',
                'https://media.istockphoto.com/id/1426650931/photo/flower-arrangement.jpg?s=1024x1024&w=is&k=20&c=qBSlPJaVhV4fp5N-PTcL2TRfofEcoOnQM0N9FvGhUxE=',
                'https://images.unsplash.com/photo-1471696035578-3d8c78d99684?q=80&w=870&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D'
            ];

            function keisti(){
    document.body.style.backgroundColor = spalvos[Math.floor(Math.random()*spalvos.length)];
    document.getElementById('gėlė').src = paveikslėliai[Math.floor(Math.random()*paveikslėliai.length)];
}

        </script>
    
    <style>
        body {
            background-color: aqua;
            text-align: center;
            font-family: Arial, Helvetica, sans-serif;
        }
        h1 {
            color: blue;
            font-size: 45px;
        }
        p {
            color: blueviolet;
            font-size: 25px;
        }
        img {
            max-width: 300px;
            border-radius: 15px;
            display: block;  /* svarbu, kad img būtų kaip blokas */
            margin: 0 auto;  /* centras horizontaliai */
            box-shadow: 10px 10px 20px rgb(0, 0, 0, 0.8);
        }
       button {
    background-color: rgb(229, 255, 0); 
    color: rgb(19, 2, 255);
    border-radius: 12px;
    margin-top: 30px;
    padding: 10px 20px;
    border: none;
    cursor: pointer;
    font-size: 18px;

    /* neoninis efektas */
    box-shadow: 0 0 5px rgb(255, 217, 2),
                0 0 10px rgb(255, 217, 2),
                0 0 20px rgb(255, 217, 2),
                0 0 40px rgb(43, 10, 230);
    text-shadow: 0 0 5px rgb(255, 217, 2),
                 0 0 10px rgb(255, 217, 2),
                 0 0 20px rgb(255, 217, 2);
    
    transition: 0.3s;
}

button:hover {
    transform: scale(1.1); /* truputį padidėja */
    box-shadow: 0 0 10px rgb(255, 217, 2),
                0 0 20px rgb(255, 217, 2),
                0 0 30px rgb(255, 217, 2),
                0 0 60px rgb(43, 10, 230);
}

    </style>
</body>

</html>

# atvirute