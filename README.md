<!DOCTYPE html>
<html lang="hu">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Pinguán Pénzváltó</title>
<style>
:root {
    --bg: #f3f5f8;
    --panel: #ffffff;
    --text: #202735;
    --muted: #687386;
    --border: #dce2eb;
    --accent: #315da8;
    --accent-hover: #244b8d;
    --soft: #eaf0fa;
    --success: #167447;
    --shadow: 0 5px 20px rgba(30, 45, 70, .07);
}
* { box-sizing: border-box; }
body {
    margin: 0;
    background: var(--bg);
    color: var(--text);
    font-family: Arial, Helvetica, sans-serif;
}
a { color: var(--accent); }
header {
    min-height: 66px;
    background: var(--panel);
    border-bottom: 1px solid var(--border);
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 12px 5%;
    gap: 16px;
}
.brand {
    font-size: 21px;
    font-weight: 800;
    color: var(--text);
    text-decoration: none;
}
.header-link {
    color: var(--muted);
    text-decoration: none;
    font-size: 14px;
}
.header-link:hover { color: var(--accent); }
main {
    width: min(1050px, 92%);
    margin: 30px auto 55px;
}
.menu-area {
    display: grid;
    grid-template-columns: 1fr auto;
    align-items: center;
    gap: 14px;
    margin-bottom: 22px;
}
.menu-left {
    display: flex;
    align-items: center;
    gap: 10px;
    position: relative;
}
.menu-button {
    border: 1px solid var(--border);
    background: var(--panel);
    color: var(--text);
    border-radius: 9px;
    padding: 11px 15px;
    cursor: pointer;
    font-size: 17px;
    box-shadow: var(--shadow);
}
.menu-button:hover { background: var(--soft); }
.entry-count {
    color: var(--muted);
    font-size: 13px;
    white-space: nowrap;
}
.dropdown {
    display: none;
    position: absolute;
    top: 48px;
    left: 0;
    z-index: 20;
    width: min(330px, 88vw);
    max-height: 65vh;
    overflow-y: auto;
    background: var(--panel);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 14px;
    box-shadow: var(--shadow);
}
.dropdown.open { display: block; }
.dropdown-title {
    font-weight: 800;
    padding: 8px 9px;
    border-bottom: 1px solid var(--border);
    margin-bottom: 6px;
}
.currency-menu-item {
    padding: 9px;
    border-radius: 7px;
    color: var(--text);
    font-size: 14px;
}
.currency-menu-item:hover { background: var(--soft); }
.page-title {
    margin: 0 0 7px;
    font-size: clamp(25px, 4vw, 34px);
}
.page-subtitle {
    color: var(--muted);
    margin: 0 0 24px;
    line-height: 1.5;
}
.panel {
    background: var(--panel);
    border: 1px solid var(--border);
    border-radius: 15px;
    padding: 24px;
    box-shadow: var(--shadow);
}
.panel-heading {
    font-size: 18px;
    font-weight: 800;
    margin: 0 0 20px;
}
.converter-grid {
    display: grid;
    grid-template-columns: minmax(0, 1fr) 54px minmax(0, 1fr);
    gap: 14px;
    align-items: end;
}
.field { min-width: 0; }
label {
    display: block;
    font-size: 13px;
    color: var(--muted);
    font-weight: 700;
    margin-bottom: 8px;
}
input, select {
    width: 100%;
    min-height: 48px;
    padding: 11px 13px;
    border: 1px solid var(--border);
    border-radius: 9px;
    background: #fff;
    color: var(--text);
    font-size: 16px;
    outline: none;
}
input:focus, select:focus {
    border-color: var(--accent);
    box-shadow: 0 0 0 3px rgba(49, 93, 168, .12);
}
.amount-field { margin-bottom: 20px; }
.swap-wrap {
    display: flex;
    justify-content: center;
    align-items: center;
    padding-bottom: 2px;
}
.swap-button {
    width: 43px;
    height: 43px;
    border: 1px solid var(--border);
    border-radius: 50%;
    background: var(--soft);
    color: var(--accent);
    font-size: 21px;
    cursor: pointer;
}
.swap-button:hover { background: #dce7f8; }
.result-panel {
    margin-top: 23px;
    padding: 20px;
    background: var(--soft);
    border: 1px solid #d6e1f3;
    border-radius: 12px;
}
.result-label {
    color: var(--muted);
    font-size: 13px;
    margin-bottom: 8px;
}
.result-value {
    font-size: clamp(27px, 5vw, 38px);
    font-weight: 800;
    color: var(--success);
    overflow-wrap: anywhere;
}
.result-currency {
    font-size: 15px;
    color: var(--muted);
    margin-top: 5px;
}
.rate-info {
    color: var(--muted);
    font-size: 13px;
    margin-top: 14px;
    line-height: 1.6;
}
.error {
    color: #b42318;
    font-size: 13px;
    margin-top: 9px;
    min-height: 18px;
}
.section { margin-top: 25px; }
.section-title {
    font-size: 21px;
    margin: 0 0 14px;
}
.currency-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(155px, 1fr));
    gap: 12px;
}
.currency-card {
    border: 1px solid var(--border);
    border-radius: 11px;
    padding: 15px;
    background: var(--panel);
}
.currency-card strong {
    display: block;
    margin-bottom: 7px;
}
.currency-card span {
    color: var(--muted);
    font-size: 13px;
    line-height: 1.5;
}
.banknote-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(190px, 1fr));
    gap: 15px;
}
.banknote-card {
    background: var(--panel);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 13px;
}
.banknote-card img {
    width: 100%;
    height: 150px;
    object-fit: contain;
    display: block;
    margin-bottom: 10px;
}
.banknote-card a {
    font-size: 14px;
    font-weight: 700;
    text-decoration: none;
}
.banknote-card a:hover { text-decoration: underline; }
.loading, .notice {
    padding: 15px;
    border-radius: 10px;
    background: var(--soft);
    color: var(--muted);
    font-size: 14px;
}
footer {
    border-top: 1px solid var(--border);
    background: var(--panel);
    padding: 22px 5%;
    color: var(--muted);
    text-align: center;
    font-size: 13px;
}
footer a { margin: 0 7px; text-decoration: none; }
@media (max-width: 620px) {
    header { padding: 12px 4%; }
    .brand { font-size: 18px; }
    main { width: 94%; margin-top: 20px; }
    .panel { padding: 17px; }
    .converter-grid {
        grid-template-columns: 1fr;
        gap: 12px;
    }
    .swap-wrap { padding: 0; }
    .swap-button { transform: rotate(90deg); }
    .menu-area { grid-template-columns: 1fr auto; }
}
</style>
</head>
<body>
<header>
    <a class="brand" href="./">Pinguán Pénzváltó</a>
    <a class="header-link" href="https://pinguana.fandom.com/hu/wiki/Main_Page" target="_blank" rel="noopener">Pinguána-wiki ↗</a>
</header>

<main>
    <div class="menu-area">
        <div class="menu-left">
            <button class="menu-button" id="menuToggle" aria-label="Pénznemek menü" aria-expanded="false">☰</button>
            <div class="dropdown" id="currencyMenu">
                <div class="dropdown-title">Pénznemek az adatbázisban</div>
                <div id="currencyMenuItems" class="loading">Adatok betöltése...</div>
            </div>
        </div>
        <div class="entry-count" id="currencyCount">Betöltés...</div>
    </div>

    <h1 class="page-title">Pénzváltó</h1>
    <p class="page-subtitle">Váltsd át a Pinguán Unio pénznemeit egyszerűen, az adatbázisban tárolt értékek alapján.</p>

    <section class="panel">
        <h2 class="panel-heading">Pénznem átváltása</h2>

        <div class="field amount-field">
            <label for="amount">Átváltandó összeg</label>
            <input id="amount" type="number" step="any" min="0" placeholder="Írj be egy összeget" value="1">
        </div>

        <div class="converter-grid">
            <div class="field">
                <label for="fromCurrency">Kiinduló pénznem</label>
                <select id="fromCurrency">
                    <option value="PNG">Pinguán</option>
                </select>
            </div>

            <div class="swap-wrap">
                <button class="swap-button" id="swapButton" title="Pénznemek felcserélése" aria-label="Pénznemek felcserélése">⇄</button>
            </div>

            <div class="field">
                <label for="toCurrency">Eredmény pénzneme</label>
                <select id="toCurrency">
                    <option value="PNC">Pinguáncent</option>
                </select>
            </div>
        </div>

        <div class="result-panel" aria-live="polite">
            <div class="result-label">Átváltott összeg</div>
            <div class="result-value" id="result">100</div>
            <div class="result-currency" id="resultCurrency">Pinguáncent</div>
        </div>

        <div class="rate-info" id="rateInfo">Az árfolyam betöltése...</div>
        <div class="error" id="errorMessage"></div>
    </section>

    <section class="section">
        <h2 class="section-title">Pénznemek és alapértékeik</h2>
        <div class="currency-grid" id="currencyCards">
            <div class="loading">Pénznemek betöltése...</div>
        </div>
    </section>

    <section class="section" id="banknotesSection">
        <h2 class="section-title">Pinguán címletek</h2>
        <div class="banknote-grid" id="banknoteCards">
            <div class="loading">Címletek betöltése...</div>
        </div>
    </section>
</main>

<footer>
    <div>Pinguán Pénzváltó</div>
    <p>
        <a href="https://pinguana.fandom.com/hu/wiki/Main_Page" target="_blank" rel="noopener">Pinguána-wiki</a>
        <a href="https://pinguana.fandom.com/hu/wiki/Pénzváltó_API" target="_blank" rel="noopener">Pénzváltó adatbázis</a>
        <a href="https://github.com/ETEA922/penzvalto" target="_blank" rel="noopener">Program forráskódja</a>
    </p>
</footer>

<script>
const API = "https://pinguana.fandom.com/hu/api.php";
const API_PAGE = "Pénzváltó_API";

let database = null;
let currencyByCode = {};

const amountInput = document.getElementById("amount");
const fromSelect = document.getElementById("fromCurrency");
const toSelect = document.getElementById("toCurrency");
const resultElement = document.getElementById("result");
const resultCurrencyElement = document.getElementById("resultCurrency");
const rateInfoElement = document.getElementById("rateInfo");
const errorElement = document.getElementById("errorMessage");

async function loadDatabase() {
    const params = new URLSearchParams({
        action: "parse",
        page: API_PAGE,
        prop: "text",
        format: "json",
        formatversion: "2",
        origin: "*"
    });

    const response = await fetch(API + "?" + params.toString());
    if (!response.ok) throw new Error("A wiki API nem érhető el.");

    const data = await response.json();
    if (data.error) throw new Error(data.error.info || "Wiki API hiba.");

    const html = data.parse && data.parse.text;
    if (!html) throw new Error("Az API oldal nem adott vissza adatot.");

    const parsedDocument = new DOMParser().parseFromString(html, "text/html");
    const jsonText = parsedDocument.body.textContent.trim();

    const parsedDatabase = JSON.parse(jsonText);
    if (!Array.isArray(parsedDatabase.penznemek)) {
        throw new Error("A pénznem-adatbázis formátuma hibás.");
    }

    return parsedDatabase;
}

function formatNumber(number) {
    if (!Number.isFinite(number)) return "—";
    return new Intl.NumberFormat("hu-HU", {
        maximumFractionDigits: 10
    }).format(number);
}

function fillCurrencySelects() {
    fromSelect.replaceChildren();
    toSelect.replaceChildren();

    for (const currency of database.penznemek) {
        const optionFrom = document.createElement("option");
        optionFrom.value = currency.kod;
        optionFrom.textContent = currency.nev;
        fromSelect.appendChild(optionFrom);

        const optionTo = document.createElement("option");
        optionTo.value = currency.kod;
        optionTo.textContent = currency.nev;
        toSelect.appendChild(optionTo);

        currencyByCode[currency.kod] = currency;
    }

    fromSelect.value = database.alapPenznem || "PNG";
    toSelect.value = database.alapEredmenyPenznem || "PNC";
}

function displayCurrencyMenu() {
    const container = document.getElementById("currencyMenuItems");
    container.replaceChildren();

    for (const currency of database.penznemek) {
        const item = document.createElement("div");
        item.className = "currency-menu-item";
        item.textContent = currency.nev;
        container.appendChild(item);
    }
}

function displayCurrencyCards() {
    const container = document.getElementById("currencyCards");
    container.replaceChildren();

    for (const currency of database.penznemek) {
        const card = document.createElement("div");
        card.className = "currency-card";

        const name = document.createElement("strong");
        name.textContent = currency.nev;

        const value = document.createElement("span");
        value.textContent = "1 " + currency.nev + " = " +
            formatNumber(currency.alapErtek) + " " + database.alapEgyseg;

        card.append(name, value);
        container.appendChild(card);
    }
}

function displayBanknotes() {
    const container = document.getElementById("banknoteCards");
    const banknotes = database.cimletek || [];
    container.replaceChildren();

    if (banknotes.length === 0) {
        document.getElementById("banknotesSection").hidden = true;
        return;
    }

    document.getElementById("banknotesSection").hidden = false;

    for (const banknote of banknotes) {
        const card = document.createElement("div");
        card.className = "banknote-card";

        const image = document.createElement("img");
        image.src = banknote.kep;
        image.alt = banknote.nev;
        image.loading = "lazy";

        const link = document.createElement("a");
        link.href = banknote.oldal;
        link.target = "_blank";
        link.rel = "noopener";
        link.textContent = banknote.nev;

        card.append(image, link);
        container.appendChild(card);
    }
}

function updateEntryCount() {
    document.getElementById("currencyCount").textContent =
        database.penznemek.length + " pénznem";
}

function calculate() {
    errorElement.textContent = "";

    const amountText = amountInput.value.trim();
    const amount = Number(amountText);

    if (amountText === "" || !Number.isFinite(amount) || amount < 0) {
        resultElement.textContent = "—";
        resultCurrencyElement.textContent = "";
        rateInfoElement.textContent = "Adj meg egy érvényes, nem negatív összeget.";
        errorElement.textContent = "Az összeg nem megfelelő.";
        return;
    }

    const fromCurrency = currencyByCode[fromSelect.value];
    const toCurrency = currencyByCode[toSelect.value];

    if (!fromCurrency || !toCurrency) {
        resultElement.textContent = "—";
        rateInfoElement.textContent = "Nem található a kiválasztott pénznem.";
        return;
    }

    const baseAmount = amount * fromCurrency.alapErtek;
    const convertedAmount = baseAmount / toCurrency.alapErtek;

    resultElement.textContent = formatNumber(convertedAmount);
    resultCurrencyElement.textContent = toCurrency.nev;

    const oneUnit = fromCurrency.alapErtek / toCurrency.alapErtek;
    rateInfoElement.textContent =
        "1 " + fromCurrency.nev + " = " +
        formatNumber(oneUnit) + " " + toCurrency.nev +
        " · Az átváltás alapja: " + database.alapEgyseg + ".";
}

function swapCurrencies() {
    const previousFrom = fromSelect.value;
    fromSelect.value = toSelect.value;
    toSelect.value = previousFrom;
    calculate();
}

async function start() {
    try {
        database = await loadDatabase();

        fillCurrencySelects();
        displayCurrencyMenu();
        displayCurrencyCards();
        displayBanknotes();
        updateEntryCount();
        calculate();
    } catch (error) {
        console.error("Pénzváltó betöltési hiba:", error);

        document.getElementById("currencyCards").textContent =
            "Nem sikerült betölteni a pénznemeket.";
        document.getElementById("currencyMenuItems").textContent =
            "Nem sikerült betölteni az adatbázist.";
        document.getElementById("currencyCount").textContent =
            "Adatbázis-hiba";
        resultElement.textContent = "—";
        rateInfoElement.textContent =
            "Ellenőrizd a Pinguána-wiki API oldalát és az adatbázismodult.";
        errorElement.textContent = error.message;
    }
}

document.getElementById("menuToggle").addEventListener("click", () => {
    const menu = document.getElementById("currencyMenu");
    const isOpen = menu.classList.toggle("open");
    document.getElementById("menuToggle").setAttribute("aria-expanded", String(isOpen));
});

document.addEventListener("click", event => {
    const menu = document.getElementById("currencyMenu");
    const button = document.getElementById("menuToggle");

    if (!menu.contains(event.target) && !button.contains(event.target)) {
        menu.classList.remove("open");
        button.setAttribute("aria-expanded", "false");
    }
});

document.addEventListener("keydown", event => {
    if (event.key === "Escape") {
        document.getElementById("currencyMenu").classList.remove("open");
        document.getElementById("menuToggle").setAttribute("aria-expanded", "false");
    }
});

amountInput.addEventListener("input", calculate);
fromSelect.addEventListener("change", calculate);
toSelect.addEventListener("change", calculate);
document.getElementById("swapButton").addEventListener("click", swapCurrencies);

start();
</script>
</body>
</html>
