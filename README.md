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
} <!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Meu Dinheiro — Controle Financeiro</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <header>
    <h1>Meu Dinheiro</h1>
    <p>Organizador financeiro pessoal para controle de gastos, economias e metas</p>
  </header>

  <main>
    <!-- Card de saldo atual -->
    <section class="saldo" aria-label="Saldo atual">
      <span>Saldo disponível</span>
      <strong id="saldo-valor">R$ 0,00</strong>
    </section>

    <!-- Resumo rápido de entradas, gastos e metas -->
    <section class="resumo" aria-label="Resumo financeiro">
      <div class="card-resumo">
        <span>Entradas</span>
        <strong id="total-entradas">R$ 0,00</strong>
      </div>
      <div class="card-resumo">
        <span>Gastos</span>
        <strong id="total-gastos">R$ 0,00</strong>
      </div>
      <div class="card-resumo">
        <span>Meta mensal</span>
        <strong id="meta-valor">R$ 1.500,00</strong>
      </div>
    </section>

    <!-- Formulário de lançamento -->
    <section class="formulário" aria-label="Novo lançamento">
      <h2>Novo lançamento</h2>
      <form id="form-lancamento">
        <label for="descricao">Descrição</label>
        <input
          type="text"
          id="descricao"
          class="entrada"
          placeholder="Ex.: Salário, Mercado, Energia..."
          required
        />

        <label for="valor">Valor (R$)</label>
        <input
          type="number"
          id="valor"
          class="entrada"
          step="0.01"
          min="0.01"
          placeholder="0,00"
          required
        />

        <label for="tipo">Tipo</label>
        <select id="tipo" class="selecionar">
          <option value="entrada">Entrada (Receita)</option>
          <option value="saida">Saída (Gasto)</option>
        </select>

        <label for="categoria">Categoria</label>
        <select id="categoria" class="selecionar">
          <option value="Salário">Salário</option>
          <option value="Moradia">Moradia</option>
          <option value="Alimentação">Alimentação</option>
          <option value="Transporte">Transporte</option>
          <option value="Lazer">Lazer</option>
          <option value="Meta / Reserva">Meta / Reserva</option>
        </select>

        <button type="submit" class="botão">Adicionar lançamento</button>
      </form>
    </section>

    <!-- Histórico de lançamentos -->
    <section aria-label="Histórico de lançamentos">
      <h2>Histórico de lançamentos</h2>
      <ul id="histórico">
        <li class="vazio">Nenhum lançamento registrado ainda.</li>
      </ul>
    </section>
  </main>

  <script>
    const form = document.getElementById("form-lancamento");
    const descricaoInput = document.getElementById("descricao");
    const valorInput = document.getElementById("valor");
    const tipoSelect = document.getElementById("tipo");
    const categoriaSelect = document.getElementById("categoria");
    const saldoEl = document.getElementById("saldo-valor");
    const entradasEl = document.getElementById("total-entradas");
    const gastosEl = document.getElementById("total-gastos");
    const historicoEl = document.getElementById("histórico");

    let lancamentos = [];

    function formatarMoeda(valor) {
      return valor.toLocaleString("pt-BR", {
        style: "currency",
        currency: "BRL",
      });
    }

    function atualizarTela() {
      let entradas = 0;
      let gastos = 0;

      historicoEl.innerHTML = "";

      if (lancamentos.length === 0) {
        historicoEl.innerHTML =
          '<li class="vazio">Nenhum lançamento registrado ainda.</li>';
      } else {
        lancamentos.forEach((item) => {
          if (item.tipo === "entrada") {
            entradas += item.valor;
          } else {
            gastos += item.valor;
          }

          const li = document.createElement("li");
          const sinal = item.tipo === "entrada" ? "+" : "-";
          li.innerHTML = `
            <div>
              <strong>${item.descricao}</strong>
              <small> — ${item.categoria}</small>
            </div>
            <span>${sinal} ${formatarMoeda(item.valor)}</span>
          `;
          historicoEl.appendChild(li);
        });
      }

      const saldo = entradas - gastos;
      saldoEl.textContent = formatarMoeda(saldo);
      entradasEl.textContent = formatarMoeda(entradas);
      gastosEl.textContent = formatarMoeda(gastos);
    }

    form.addEventListener("submit", function (event) {
      event.preventDefault();

      const descricao = descricaoInput.value.trim();
      const valor = parseFloat(valorInput.value);
      const tipo = tipoSelect.value;
      const categoria = categoriaSelect.value;

      if (!descricao || isNaN(valor) || valor <= 0) return;

      lancamentos.unshift({ descricao, valor, tipo, categoria });
      atualizarTela();
      form.reset();
      descricaoInput.focus();
    });

    atualizarTela();
  </script>
</body>
</html> 
:root {
  --preto-principal: #141413;
  --preto-suave: #242320;
  --branco-puro: #ffffff;
  --bege-fundo: #f4efe6;
  --bege-card: #faf7f2;
  --bege-borda: #e3dacb;
  --texto-secundario: #666158;
  --destaque-suave: #e9e1d3;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: "Inter", -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  background-color: var(--bege-fundo);
  color: var(--preto-principal);
  line-height: 1.5;
  padding: 32px 18px;
}

header {
  max-width: 640px;
  margin: 0 auto 28px auto;
  text-align: center;
}

header h1 {
  font-size: 2rem;
  font-weight: 700;
  letter-spacing: -0.03em;
  color: var(--preto-principal);
  margin-bottom: 6px;
}

header p {
  font-size: 0.95rem;
  color: var(--texto-secundario);
}

main {
  max-width: 640px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  gap: 20px;
}

/* Card principal de saldo em preto elegante */
.saldo {
  background: linear-gradient(145deg, var(--preto-principal) 0%, var(--preto-suave) 100%);
  color: var(--branco-puro);
  padding: 28px 24px;
  border-radius: 20px;
  text-align: center;
  border: 1px solid rgba(255, 255, 255, 0.08);
  box-shadow: 0 14px 30px rgba(20, 20, 19, 0.12);
}

.saldo span {
  display: block;
  font-size: 0.85rem;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: var(--bege-borda);
  margin-bottom: 8px;
}

.saldo strong {
  font-size: 2.25rem;
  font-weight: 700;
  letter-spacing: -0.03em;
}

/* Resumo de entradas, gastos e meta */
.resumo {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 12px;
}

.card-resumo {
  background-color: var(--bege-card);
  border: 1px solid var(--bege-borda);
  border-radius: 16px;
  padding: 16px;
  text-align: left;
  box-shadow: 0 4px 14px rgba(20, 20, 19, 0.04);
}

.card-resumo span {
  display: block;
  font-size: 0.8rem;
  color: var(--texto-secundario);
  margin-bottom: 6px;
}

.card-resumo strong {
  font-size: 1.05rem;
  font-weight: 700;
  color: var(--preto-principal);
}

/* Formulário em superfície bege clara / branco */
.formulário {
  background-color: var(--branco-puro);
  border: 1px solid var(--bege-borda);
  padding: 24px;
  border-radius: 20px;
  box-shadow: 0 8px 24px rgba(20, 20, 19, 0.05);
}

.formulário h2,
section h2 {
  font-size: 1.1rem;
  font-weight: 600;
  color: var(--preto-principal);
  margin-bottom: 14px;
  letter-spacing: -0.01em;
}

.formulário label {
  display: block;
  font-size: 0.85rem;
  font-weight: 500;
  color: var(--preto-suave);
  margin-top: 12px;
}

.formulário label:first-of-type {
  margin-top: 0;
}

input,
select,
button,
.entrada,
.selecionar,
.botão {
  width: 100%;
  padding: 13px 15px;
  margin-top: 6px;
  border-radius: 12px;
  font-family: inherit;
  font-size: 0.95rem;
  transition: all 0.2s ease;
}

input,
select,
.entrada,
.selecionar {
  background-color: var(--bege-card);
  color: var(--preto-principal);
  border: 1px solid var(--bege-borda);
  outline: none;
}

input::placeholder,
.entrada::placeholder {
  color: #968f82;
}

input:focus,
select:focus,
.entrada:focus,
.selecionar:focus {
  background-color: var(--branco-puro);
  border-color: var(--preto-principal);
  box-shadow: 0 0 0 3px rgba(20, 20, 19, 0.08);
}

button,
.botão {
  margin-top: 18px;
  background-color: var(--preto-principal);
  color: var(--branco-puro);
  border: none;
  font-weight: 600;
  cursor: pointer;
}

button:hover,
.botão:hover {
  background-color: var(--preto-suave);
  transform: translateY(-1px);
  box-shadow: 0 8px 18px rgba(20, 20, 19, 0.16);
}

button:active,
.botão:active {
  transform: translateY(0);
}

/* Histórico de lançamentos */
#histórico {
  background-color: var(--branco-puro);
  border: 1px solid var(--bege-borda);
  padding: 10px 18px;
  border-radius: 20px;
  list-style: none;
  box-shadow: 0 8px 24px rgba(20, 20, 19, 0.05);
}

#histórico li {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 12px;
  padding: 14px 4px;
  border-bottom: 1px solid var(--destaque-suave);
  font-size: 0.95rem;
}

#histórico li:last-child {
  border-bottom: none;
}

#histórico li small {
  color: var(--texto-secundario);
  font-size: 0.82rem;
}

#histórico li span {
  font-weight: 700;
  white-space: nowrap;
}

#histórico li.vazio {
  justify-content: center;
  color: var(--texto-secundario);
  font-style: italic;
  padding: 20px 8px;
}

/* Responsividade para telas menores */
@media (max-width: 520px) {
  body {
    padding: 20px 14px;
  }

  .resumo {
    grid-template-columns: 1fr;
  }

  .saldo strong {
    font-size: 1.85rem;
  }
}let saldo = 0;

function adicionar() {

    const descricao = document.getElementById("descricao").value;
    const valor = Number(document.getElementById("valor").value);
    const tipo = document.getElementById("tipo").value;

    if (!descricao || !Number.isFinite(valor) || valor <= 0) {
        alert("Preencha os campos corretamente!");
        return;
    }

    if (tipo === "entrada") {
        saldo += valor;
    } else {
        saldo -= valor;
    }

    document.getElementById("saldo").innerText =
        saldo.toLocaleString("pt-BR", {
            style: "currency",
            currency: "BRL"
        });

    const item = document.createElement("li");

    item.innerText =
        descricao + " - " +
        valor.toLocaleString("pt-BR", {
            style: "currency",
            currency: "BRL"
        }) + " (" + tipo + ")";

    document.getElementById("historico").appendChild(item);

    document.getElementById("descricao").value = "";
    document.getElementById("valor").value = "";
}
