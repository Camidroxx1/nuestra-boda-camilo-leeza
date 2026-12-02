# nuestra-boda-camilo-leeza

<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Nuestra boda | Camilo & Leeza</title>
<style>
:root {
  --pink: #d98eae;
  --deep: #a95f82;
  --pale: #fff2f7;
  --soft: #f9dce8;
  --ink: #654858;
}
* { box-sizing: border-box; }
body {
  margin: 0;
  background: #fffafc;
  color: var(--ink);
  font-family: Georgia, serif;
}
header {
  text-align: center;
  padding: 32px 16px 20px;
  background: linear-gradient(145deg,#fff,#fff0f6);
  position: relative;
  overflow: hidden;
}
.butterfly {
  position: absolute;
  color: #d98eae;
  font-size: 27px;
  opacity: .65;
}
.b1 { top: 22px; left: 8%; }
.b2 { top: 80px; right: 9%; }
.b3 { bottom: 10px; left: 17%; }
.eyebrow {
  letter-spacing: 3px;
  font: 11px Arial,sans-serif;
  color: var(--deep);
}
h1 {
  font-size: 37px;
  font-weight: normal;
  margin: 12px 0 5px;
}
.date {
  color: var(--deep);
  font: 13px Arial,sans-serif;
  letter-spacing: 3px;
}
main {
  width: min(100% - 28px, 760px);
  margin: 20px auto 50px;
}
.panel {
  background: white;
  border: 1px solid #f3dce6;
  border-radius: 18px;
  padding: 20px;
  margin-bottom: 18px;
  box-shadow: 0 5px 20px #9e6b8010;
}
.center { text-align: center; }
h2 {
  font-size: 21px;
  font-weight: normal;
  margin: 0 0 12px;
}
.subtitle {
  font: 12px Arial,sans-serif;
  color: #a47c90;
}
.countdown {
  font: 28px Georgia,serif;
  color: var(--deep);
  margin: 8px 0;
}
.couple {
  height: 78px;
  position: relative;
  margin: 12px 0 5px;
}
.couple svg {
  height: 74px;
  width: 110px;
}
.progress-track {
  height: 13px;
  border-radius: 30px;
  background: #f5e4eb;
  position: relative;
  margin: 8px 0;
}
.progress-fill {
  height: 100%;
  width: 0%;
  background: linear-gradient(90deg,#edb4ca,#cb729a);
  border-radius: 30px;
  transition: width .5s;
}
.progress-number {
  color: var(--deep);
  font: bold 26px Arial,sans-serif;
}
.category {
  border: 1px solid #f1dce5;
  background: white;
  border-radius: 14px;
  margin: 12px 0;
  overflow: hidden;
}
.category-head {
  padding: 15px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  background: #fff7fa;
}
.category-title { font-size: 16px; }
.count {
  font: 11px Arial,sans-serif;
  color: #a47c90;
}
.task-list { padding: 0 14px; }
.task {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 12px 0;
  border-bottom: 1px solid #f5eaf0;
  font: 14px Arial,sans-serif;
}
.task:last-child { border-bottom: 0; }
.task input {
  accent-color: #cc7c9e;
  width: 18px;
  height: 18px;
}
.task.done span {
  text-decoration: line-through;
  color: #b9a5af;
}
.task span { flex: 1; }
.delete {
  border: 0;
  color: #bc849d;
  background: transparent;
  font-size: 18px;
  padding: 4px 8px;
}
button {
  border: 0;
  border-radius: 22px;
  background: var(--pink);
  color: white;
  padding: 10px 15px;
  font: 13px Arial,sans-serif;
  cursor: pointer;
}
button.secondary {
  background: white;
  border: 1px solid #e8c7d6;
  color: var(--deep);
}
.actions {
  display: flex;
  gap: 7px;
  flex-wrap: wrap;
}
.empty {
  padding: 13px 0;
  font: 12px Arial,sans-serif;
  color: #b39aa6;
}
footer {
  text-align: center;
  padding: 20px;
  color: #b17d96;
  font-size: 13px;
}
</style>
</head>
<body>

<header>
  <span class="butterfly b1">🦋</span>
  <span class="butterfly b2">🦋</span>
  <span class="butterfly b3">✿</span>
  <div class="eyebrow">NUESTRO CAMINO AL GRAN DÍA</div>
  <h1>Camilo & Leeza</h1>
  <div class="date">13 · MARZO · 2027</div>
  <p class="subtitle">Una promesa, una vida juntos.</p>
</header>

<main>
  <section class="panel center">
    <h2>Nuestra cuenta regresiva</h2>
    <div class="countdown" id="countdown">Calculando...</div>
    <div class="subtitle">Días para nuestro gran día</div>
  </section>

  <section class="panel center">
    <h2>Nuestro progreso</h2>
    <div class="couple">
      <svg viewBox="0 0 110 74" aria-label="Siluetas de los novios">
        <g fill="#62404f">
          <circle cx="39" cy="15" r="10"/>
          <path d="M29 25 Q17 35 22 68 L55 68 Q59 39 49 25Z"/>
          <path d="M28 8 Q39 -3 49 8 L48 17 Q39 8 30 18Z"/>
          <circle cx="70" cy="15" r="10"/>
          <path d="M60 26 Q53 39 55 68 L91 68 Q91 37 80 26Z"/>
          <path d="M60 12 Q64 -3 77 5 Q84 8 80 20 Q75 8 62 20Z"/>
        </g>
        <path d="M49 38 Q55 29 61 38" fill="none" stroke="#d98eae" stroke-width="3"/>
      </svg>
    </div>
    <div class="progress-number" id="percent">0%</div>
    <div class="progress-track">
      <div class="progress-fill" id="progress"></div>
    </div>
    <p class="subtitle" id="progressText">Cada tarea nos acerca al sí, acepto.</p>
  </section>

  <section class="panel">
    <h2>♡ Nuestra lista de pendientes</h2>
    <p class="subtitle">Diez categorías para organizar nuestro futuro.</p>
    <div class="actions">
      <button onclick="addCategory()">+ Nueva categoría</button>
    </div>
    <div id="categories"></div>
  </section>
  <footer>
    🦋 Hecho con amor para nuestro gran día 🦋
  </footer>
</main>

<script>
const initialNames = [
"Documentación y trámites",
"Presupuesto y finanzas",
"Ceremonia",
"Recepción y salón",
"Vestuario de los novios",
"Invitados",
"Fotografía y video",
"Música y entretenimiento",
"Decoración",
"Luna de miel"
];

let categories = JSON.parse(
  localStorage.getItem("boda-categories") || "null"
);

if (!Array.isArray(categories)) {
  categories = initialNames.map((name,id) => ({
    id: id + 1, name, tasks: []
  }));
}

function save() {
  localStorage.setItem("boda-categories",
    JSON.stringify(categories));
  render();
}

function safe(text) {
  return String(text).replace(/[&<>"']/g, c => ({
    "&":"&amp;", "<":"&lt;", ">":"&gt;",
    '"':"&quot;", "'":"&#39;"
  })[c]);
}

function addTask(id) {
  const name = prompt("¿Qué tarea debemos añadir?");
  if (!name || !name.trim()) return;
  const category = categories.find(c => c.id === id);
  category.tasks.push({
    id: Date.now(), name: name.trim(), done: false
  });
  save();
}

function toggleTask(catId, taskId) {
  const cat = categories.find(c => c.id === catId);
  const task = cat.tasks.find(t => t.id === taskId);
  task.done = !task.done;
  save();
}

function deleteTask(catId, taskId) {
  if (!confirm("¿Eliminar esta tarea?")) return;
  const cat = categories.find(c => c.id === catId);
  cat.tasks = cat.tasks.filter(t => t.id !== taskId);
  save();
}

function renameTask(catId, taskId) {
  const cat = categories.find(c => c.id === catId);
  const task = cat.tasks.find(t => t.id === taskId);
  const name = prompt("Editar tarea:", task.name);
  if (name && name.trim()) {
    task.name = name.trim();
    save();
  }
}

function addCategory() {
  const name = prompt("Nombre de la nueva categoría:");
  if (!name || !name.trim()) return;
  categories.push({
    id: Date.now(), name: name.trim(), tasks: []
  });
  save();
}

function renameCategory(id) {
  const cat = categories.find(c => c.id === id);
  const name = prompt("Nuevo nombre:", cat.name);
  if (name && name.trim()) {
    cat.name = name.trim();
    save();
  }
}

function deleteCategory(id) {
  if (!confirm("¿Eliminar esta categoría y sus tareas?")) return;
  categories = categories.filter(c => c.id !== id);
  save();
}

function render() {
  const total = categories.reduce(
    (sum,c) => sum + c.tasks.length, 0
  );
  const done = categories.reduce(
    (sum,c) => sum + c.tasks.filter(t => t.done).length, 0
  );
  const pct = total ? Math.round(done / total * 100) : 0;

  document.getElementById("percent").textContent = pct + "%";
  document.getElementById("progress").style.width = pct + "%";
  document.getElementById("progressText").textContent =
    total ? done + " de " + total + " tareas completadas" :
    "Añadamos nuestras primeras tareas.";

  document.getElementById("categories").innerHTML =
    categories.map(cat => `
      <div class="category">
        <div class="category-head">
          <div>
            <div class="category-title">${safe(cat.name)}</div>
            <div class="count">${cat.tasks.filter(t=>t.done).length}
              / ${cat.tasks.length} completadas</div>
          </div>
          <div class="actions">
            <button class="secondary" onclick="addTask(${cat.id})">+ Tarea</button>
            <button class="secondary" onclick="renameCategory(${cat.id})">✎</button>
            <button class="secondary" onclick="deleteCategory(${cat.id})">×</button>
          </div>
        </div>
        <div class="task-list">
          ${cat.tasks.length ? cat.tasks.map(task => `
            <div class="task ${task.done ? "done" : ""}">
              <input type="checkbox" ${task.done ? "checked" : ""}
                onchange="toggleTask(${cat.id},${task.id})">
              <span>${safe(task.name)}</span>
              <button class="delete"
                onclick="renameTask(${cat.id},${task.id})">✎</button>
              <button class="delete"
                onclick="deleteTask(${cat.id},${task.id})">×</button>
            </div>
          `).join("") : '<div class="empty">Aún no hay tareas.</div>'}
        </div>
      </div>
    `).join("");
}

function countdown() {
  const target = new Date(2027, 2, 13);
  const today = new Date();
  today.setHours(0,0,0,0);
  const days = Math.ceil((target - today) / 86400000);
  document.getElementById("countdown").textContent =
    days > 0 ? days + " días" :
    days === 0 ? "¡Es hoy!" : "¡Llegó nuestro gran día!";
}

countdown();
render();
</script>
</body>
</html>
