# meu-dinheiro
Organizador financeiro pessoal para controle de gastos, economias e metas
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: #f5f0fc;
    color: #333;
    padding: 20px;
}

header {
    text-align: center;
    padding: 25px;
    color: #7652a8;
}

main {
    max-width: 600px;
    margin: auto;
}

.saldo {
    background: #8056b5;
    color: white;
    padding: 25px;
    border-radius: 15px;
    text-align: center;
    margin-bottom: 20px;
}

.formulario {
    background: white;
    padding: 20px;
    border-radius: 15px;
    margin-bottom: 20px;
}

input, select, button {
    width: 100%;
    padding: 13px;
    margin-top: 12px;
    border-radius: 8px;
    border: 1px solid #ddd;
}

button {
    background: #8056b5;
    color: white;
    border: none;
    cursor: pointer;
}

button:hover {
    background: #62408f;
}

section:not(.saldo) {
    margin-bottom: 20px;
}

#historico {
    background: white;
    padding: 20px;
    border-radius: 12px;
    list-style: none;
}

#historico li {
    padding: 10px;
    border-bottom: 1px solid #eee;
}
