const STORAGE_KEYS = {
  USER: "apex_capstone_user",
  PRODUCTS: "apex_capstone_products",
};

const DEFAULT_PRODUCTS = [
  { id: 1, name: "Wireless Mechanical Keyboard", category: "Electronics", price: 89.99, stock: 14 },
  { id: 2, name: "USB-C Multiport Hub", category: "Accessories", price: 34.50, stock: 28 },
  { id: 3, name: "Ergonomic Desk Lamp", category: "Office", price: 45.00, stock: 9 },
];

let currentUser = JSON.parse(localStorage.getItem(STORAGE_KEYS.USER)) || null;
let products = JSON.parse(localStorage.getItem(STORAGE_KEYS.PRODUCTS)) || DEFAULT_PRODUCTS;

// DOM Elements
const authView = document.getElementById("auth-view");
const appView = document.getElementById("app-view");
const loginForm = document.getElementById("login-form");
const logoutBtn = document.getElementById("logout-btn");
const userBadge = document.getElementById("user-badge");

const productForm = document.getElementById("product-form");
const formTitle = document.getElementById("form-title");
const editIdInput = document.getElementById("edit-id");
const nameInput = document.getElementById("prod-name");
const categoryInput = document.getElementById("prod-category");
const priceInput = document.getElementById("prod-price");
const stockInput = document.getElementById("prod-stock");
const saveBtn = document.getElementById("save-btn");
const cancelEditBtn = document.getElementById("cancel-edit-btn");

const searchInput = document.getElementById("search-input");
const filterCategory = document.getElementById("filter-category");
const catalogGrid = document.getElementById("catalog-grid");
const statTotal = document.getElementById("stat-total");
const statValue = document.getElementById("stat-value");

// Save state to localStorage
function persistProducts() {
  localStorage.setItem(STORAGE_KEYS.PRODUCTS, JSON.stringify(products));
}

// Authentication Simulation
function syncAuthUI() {
  if (currentUser) {
    authView.classList.add("hidden");
    appView.classList.remove("hidden");
    userBadge.textContent = `${currentUser.username} (${currentUser.role})`;
    renderCatalog();
  } else {
    authView.classList.remove("hidden");
    appView.classList.add("hidden");
  }
}

loginForm.addEventListener("submit", (e) => {
  e.preventDefault();
  const username = document.getElementById("username").value.trim();
  const role = document.getElementById("role").value;
  if (!username) return;

  currentUser = { username, role, loggedInAt: new Date().toISOString() };
  localStorage.setItem(STORAGE_KEYS.USER, JSON.stringify(currentUser));
  loginForm.reset();
  syncAuthUI();
});

logoutBtn.addEventListener("click", () => {
  currentUser = null;
  localStorage.removeItem(STORAGE_KEYS.USER);
  syncAuthUI();
});

// CRUD: Create & Update
productForm.addEventListener("submit", (e) => {
  e.preventDefault();
  const editId = editIdInput.value;
  const itemData = {
    name: nameInput.value.trim(),
    category: categoryInput.value,
    price: parseFloat(priceInput.value),
    stock: parseInt(stockInput.value, 10),
  };

  if (editId) {
    products = products.map((p) => (p.id === Number(editId) ? { ...p, ...itemData } : p));
  } else {
    products.unshift({ id: Date.now(), ...itemData });
  }

  persistProducts();
  resetForm();
  renderCatalog();
});

function startEdit(id) {
  const item = products.find((p) => p.id === id);
  if (!item) return;

  editIdInput.value = item.id;
  nameInput.value = item.name;
  categoryInput.value = item.category;
  priceInput.value = item.price;
  stockInput.value = item.stock;

  formTitle.textContent = "Edit Product (Update)";
  saveBtn.textContent = "Update Item";
  cancelEditBtn.classList.remove("hidden");
  window.scrollTo({ top: 0, behavior: "smooth" });
}

function deleteProduct(id) {
  products = products.filter((p) => p.id !== id);
  persistProducts();
  if (Number(editIdInput.value) === id) resetForm();
  renderCatalog();
}

function resetForm() {
  productForm.reset();
  editIdInput.value = "";
  formTitle.textContent = "Add New Product (Create)";
  saveBtn.textContent = "Save Item";
  cancelEditBtn.classList.add("hidden");
}

cancelEditBtn.addEventListener("click", resetForm);
searchInput.addEventListener("input", renderCatalog);
filterCategory.addEventListener("change", renderCatalog);

// CRUD: Read + Interactive Catalog Filter
function renderCatalog() {
  const query = searchInput.value.trim().toLowerCase();
  const category = filterCategory.value;

  const filtered = products.filter((item) => {
    const matchesSearch = item.name.toLowerCase().includes(query);
    const matchesCat = category === "All" || item.category === category;
    return matchesSearch && matchesCat;
  });

  // Update Summary Stats
  statTotal.textContent = products.length;
  const totalVal = products.reduce((sum, item) => sum + item.price * item.stock, 0);
  statValue.textContent = `$${totalVal.toFixed(2)}`;

  if (filtered.length === 0) {
    catalogGrid.innerHTML = `<p>No matching products in catalog.</p>`;
    return;
  }

  catalogGrid.innerHTML = filtered
    .map(
      (item) => `
      <article class="card">
        <span class="badge">${item.category}</span>
        <h3>${item.name}</h3>
        <div class="card-meta">
          <span>$${item.price.toFixed(2)}</span>
          <span>Stock: ${item.stock}</span>
        </div>
        <div class="card-actions">
          <button type="button" class="btn-edit" data-edit="${item.id}">Edit</button>
          <button type="button" class="btn-danger" data-delete="${item.id}">Delete</button>
        </div>
      </article>
    `
    )
    .join("");

  catalogGrid.querySelectorAll("[data-edit]").forEach((btn) => {
    btn.addEventListener("click", () => startEdit(Number(btn.dataset.edit)));
  });

  catalogGrid.querySelectorAll("[data-delete]").forEach((btn) => {
    btn.addEventListener("click", () => deleteProduct(Number(btn.dataset.delete)));
  });
}

syncAuthUI();
