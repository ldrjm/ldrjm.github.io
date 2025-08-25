# ldrjm.github.io
<!DOCTYPE html>
<html lang="pt-br">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link href='https://unpkg.com/boxicons@2.1.4/css/boxicons.min.css' rel='stylesheet'>
    <link rel="stylesheet" href="style.css">    
    <title>Teste</title>
</head>

<body>
    <main class="container">
        <form>
            <h1>Teste Login</h1>
            <div class="input-box">
                <input placeholder="Usuário" type="email">
                <i class="bx bxs-user"></i>
            </div>
            
            <div class=" input-box">
                <input placeholder="Senha" type="password">
                <i class="bx bxs-lock-alt"></i>
            </div>

            <div class="remember-forgot">
                <label>
                    <input type="checkbox">
                    Lembrar senha
                </label>
                <a href="#" id="esqueci-senha-link">Esqueci a senha</a>
            </div>
            <div id="gif-container" style="display:none; margin-top:10px;">
                <div class="tenor-gif-embed" data-postid="27357271" data-share-method="host" data-aspect-ratio="1"
                    data-width="100%">
                    <a href="https://tenor.com/view/fodase-gif-27357271">Fodase Meme</a>from
                    <a href="https://tenor.com/search/fodase-memes">Fodase Memes</a>
                </div>
            </div>
            <script type="text/javascript" async src="https://tenor.com/embed.js"></script>
            <script>
                document.getElementById('esqueci-senha-link').addEventListener('click', function (e) {
                    e.preventDefault();
                    document.getElementById('gif-container').style.display = 'block';
                });
            </script>
            <button type="submit" class="login"> Entrar </button>

            <div class="register-link">
                <p>Não tem uma conta? <a href="#">Registre-se</a></p>
            </div>

        </form>




    </main>

</body>

</html>
