# my-business-filesimport React, { useState, useEffect, useContext, createContext } from "react";
import {
  LayoutGrid, Users, FileText, Package, Briefcase, ClipboardList, Settings as SettingsIcon,
  Search, Bell, Plus, X, Pencil, Trash2, ChevronLeft, ChevronRight, ArrowRight, ArrowLeft,
  DollarSign, TrendingUp, AlertTriangle, CheckCircle2, Building2, Mail,
  Circle, Clock, Check, Loader2, Tag, ShoppingBag, ShoppingCart, Languages, Printer, LogOut,
} from "lucide-react";
import { BarChart, Bar, XAxis, YAxis, CartesianGrid, Tooltip, ResponsiveContainer } from "recharts";

/* =====================================================================
   ODS — Operations Suite / نظام إدارة العمليات
   Bilingual (EN/AR, full RTL) business suite: CRM, Invoicing, Inventory,
   Employees, Projects, Point of Sale. Data persists via window.storage.
   ===================================================================== */

const BRAND = { paper: "#EAECE6", brass: "#B5852B" };

const KEYS = {
  contacts: "ods:contacts", invoices: "ods:invoices", products: "ods:products",
  employees: "ods:employees", projects: "ods:projects", company: "ods:company",
  lang: "ods:lang", posOrders: "ods:posOrders", auth: "ods:auth", session: "ods:session",
};

/* ---------- domain constants (stable English keys; labels are translated) ---------- */
const STAGES = ["New", "Qualified", "Proposal", "Won", "Lost"];
const STAGE_STYLES = {
  New: "bg-sky-50 text-sky-700 border-sky-200",
  Qualified: "bg-amber-50 text-amber-700 border-amber-200",
  Proposal: "bg-violet-50 text-violet-700 border-violet-200",
  Won: "bg-emerald-50 text-emerald-700 border-emerald-200",
  Lost: "bg-stone-100 text-stone-500 border-stone-200",
};
const STAGE_LABEL_KEY = { New: "stageNew", Qualified: "stageQualified", Proposal: "stageProposal", Won: "stageWon", Lost: "stageLost" };

const INVOICE_STATUSES = ["Draft", "Sent", "Paid", "Overdue"];
const STATUS_STYLES = {
  Draft: "bg-stone-100 text-stone-600 border-stone-200",
  Sent: "bg-sky-50 text-sky-700 border-sky-200",
  Paid: "bg-emerald-50 text-emerald-700 border-emerald-200",
  Overdue: "bg-rose-50 text-rose-700 border-rose-200",
};
const STATUS_LABEL_KEY = { Draft: "statusDraft", Sent: "statusSent", Paid: "statusPaid", Overdue: "statusOverdue" };

const TASK_COLUMNS = [
  { id: "todo", labelKey: "taskTodo" },
  { id: "inprogress", labelKey: "taskInProgress" },
  { id: "done", labelKey: "taskDone" },
];

const CURRENCIES = ["ر.س", "د.إ", "د.ب", "د.ك", "ر.ق", "ر.ع", "$"];

const APPS = [
  { id: "crm", icon: Users, tab: "bg-sky-500" },
  { id: "sales", icon: FileText, tab: "bg-emerald-500" },
  { id: "inventory", icon: Package, tab: "bg-amber-500" },
  { id: "hr", icon: Briefcase, tab: "bg-violet-500" },
  { id: "projects", icon: ClipboardList, tab: "bg-rose-500" },
  { id: "pos", icon: ShoppingBag, tab: "bg-teal-500" },
  { id: "settings", icon: SettingsIcon, tab: "bg-stone-400" },
];

/* ---------- seed-data translation lookups (chrome/labels only — real user data is never auto-translated) ---------- */
const CATEGORY_AR = { Electronics: "إلكترونيات", Furniture: "أثاث", Stationery: "قرطاسية", Pantry: "بوفيه المكتب" };
const SEED_NAME_AR = {
  p1: "فأرة لاسلكية", p2: "لوحة مفاتيح ميكانيكية", p3: "كرسي مكتب مريح", p4: "مكتب وقوف",
  p5: "دفتر ملاحظات A5", p6: "موزع USB-C", p7: "ملاحظات لاصقة (عبوة 3)", p8: "أقلام حبر جاف (علبة 12)",
  p9: "كبسولات قهوة (علبة 24)", p10: "مياه معبأة (كرتون 24)",
};

function categoryName(cat, lang) {
  if (!cat) return lang === "ar" ? "غير مصنف" : "Other";
  return lang === "ar" ? (CATEGORY_AR[cat] || cat) : cat;
}
function productName(p, lang) {
  return lang === "ar" ? (SEED_NAME_AR[p.id] || p.name) : p.name;
}

/* ---------- i18n ---------- */
const LangContext = createContext(null);
function useLang() { return useContext(LangContext); }

const STRINGS = {
  tagline: { en: "Operations Suite", ar: "نظام إدارة العمليات" },
  allApps: { en: "All apps", ar: "كل التطبيقات" },
  search: { en: "Search", ar: "بحث" },
  notifications: { en: "Notifications", ar: "الإشعارات" },

  app_crm_label: { en: "CRM", ar: "العملاء" },
  app_crm_desc: { en: "Track leads and customers", ar: "تابع العملاء المحتملين والحاليين" },
  app_sales_label: { en: "Invoicing", ar: "الفواتير" },
  app_sales_desc: { en: "Quotes, orders and invoices", ar: "عروض الأسعار والطلبات والفواتير" },
  app_inventory_label: { en: "Inventory", ar: "المخزون" },
  app_inventory_desc: { en: "Products and stock levels", ar: "المنتجات ومستويات المخزون" },
  app_hr_label: { en: "Employees", ar: "الموظفون" },
  app_hr_desc: { en: "Team directory", ar: "دليل فريق العمل" },
  app_projects_label: { en: "Projects", ar: "المشاريع" },
  app_projects_desc: { en: "Plan and track work", ar: "تخطيط الأعمال ومتابعتها" },
  app_pos_label: { en: "POS", ar: "نقطة البيع" },
  app_pos_desc: { en: "Ring up sales at checkout", ar: "بيع المنتجات في المتجر" },
  app_settings_label: { en: "Settings", ar: "الإعدادات" },
  app_settings_desc: { en: "Company preferences", ar: "إعدادات الشركة" },

  welcomeBack: { en: "Welcome back", ar: "أهلاً بعودتك" },
  kpiRevenue: { en: "Revenue", ar: "الإيرادات" },
  kpiPipeline: { en: "Pipeline", ar: "الفرص" },
  kpiLowStock: { en: "Low stock", ar: "مخزون منخفض" },
  kpiOpenTasks: { en: "Open tasks", ar: "مهام مفتوحة" },
  revenueByStatus: { en: "Revenue by invoice status", ar: "الإيرادات حسب حالة الفاتورة" },
  appsHeading: { en: "Apps", ar: "التطبيقات" },

  loading: { en: "Loading ODS…", ar: "جارِ تحميل ODS..." },
  close: { en: "Close", ar: "إغلاق" },
  cancel: { en: "Cancel", ar: "إلغاء" },
  delete: { en: "Delete", ar: "حذف" },
  edit: { en: "Edit", ar: "تعديل" },
  save: { en: "Save changes", ar: "حفظ التغييرات" },
  saved: { en: "Saved", ar: "تم الحفظ" },
  confirmTitle: { en: "Please confirm", ar: "يرجى التأكيد" },
  total: { en: "Total", ar: "الإجمالي" },
  low: { en: "Low", ar: "منخفض" },

  name: { en: "Name", ar: "الاسم" },
  fullName: { en: "Full name", ar: "الاسم الكامل" },
  company: { en: "Company", ar: "الشركة" },
  email: { en: "Email", ar: "البريد الإلكتروني" },
  phone: { en: "Phone", ar: "الهاتف" },

  crmTitle: { en: "CRM", ar: "العملاء" },
  crmSubtitle: { en: (p) => `${p.n} contacts · ${p.total} total pipeline value`, ar: (p) => `${p.n} جهة اتصال · إجمالي قيمة الفرص ${p.total}` },
  newLead: { en: "New lead", ar: "عميل جديد" },
  editLeadTitle: { en: "Edit lead", ar: "تعديل العميل" },
  newLeadTitle: { en: "New lead", ar: "عميل جديد" },
  noLeadsTitle: { en: "No leads yet", ar: "لا يوجد عملاء محتملون بعد" },
  noLeadsHint: { en: "Add your first lead to start tracking your pipeline.", ar: "أضف أول عميل محتمل لتبدأ بمتابعة فرص البيع." },
  noLeadsInColumn: { en: "No leads", ar: "لا يوجد عملاء" },
  dealValue: { en: "Deal value", ar: "قيمة الصفقة" },
  stage: { en: "Stage", ar: "المرحلة" },
  deleteLead: { en: "Delete lead", ar: "حذف العميل" },
  addLead: { en: "Add lead", ar: "إضافة العميل" },
  confirmDeleteLead: { en: (p) => `Delete ${p.name}? This can't be undone.`, ar: (p) => `هل تريد حذف "${p.name}"؟ لا يمكن التراجع عن هذا الإجراء.` },
  stageNew: { en: "New", ar: "جديد" },
  stageQualified: { en: "Qualified", ar: "مؤهل" },
  stageProposal: { en: "Proposal", ar: "عرض سعر" },
  stageWon: { en: "Won", ar: "فوز" },
  stageLost: { en: "Lost", ar: "خسارة" },

  salesTitle: { en: "Invoicing", ar: "الفواتير" },
  salesSubtitle: { en: (p) => `${p.n} invoices · ${p.total} outstanding`, ar: (p) => `${p.n} فاتورة · ${p.total} مستحقة` },
  newInvoice: { en: "New invoice", ar: "فاتورة جديدة" },
  editInvoiceTitle: { en: "Edit invoice", ar: "تعديل الفاتورة" },
  newInvoiceTitle: { en: "New invoice", ar: "فاتورة جديدة" },
  noInvoicesTitle: { en: "No invoices yet", ar: "لا توجد فواتير بعد" },
  noInvoicesHint: { en: "Create your first invoice to start billing customers.", ar: "أنشئ أول فاتورة لتبدأ بفوترة عملائك." },
  colInvoice: { en: "Invoice", ar: "الفاتورة" },
  colCustomer: { en: "Customer", ar: "العميل" },
  colDate: { en: "Date", ar: "التاريخ" },
  colDue: { en: "Due", ar: "الاستحقاق" },
  colTotal: { en: "Total", ar: "الإجمالي" },
  colStatus: { en: "Status", ar: "الحالة" },
  markPaid: { en: "Mark paid", ar: "تحديد كمدفوعة" },
  invoiceNumber: { en: "Invoice number", ar: "رقم الفاتورة" },
  status: { en: "Status", ar: "الحالة" },
  customer: { en: "Customer", ar: "العميل" },
  customerPlaceholder: { en: "Customer or company name", ar: "اسم العميل أو الشركة" },
  dueDate: { en: "Due date", ar: "تاريخ الاستحقاق" },
  lineItems: { en: "Line items", ar: "بنود الفاتورة" },
  itemNamePlaceholder: { en: "Item name", ar: "اسم الصنف" },
  qty: { en: "Qty", ar: "الكمية" },
  price: { en: "Price", ar: "السعر" },
  addLine: { en: "Add line", ar: "إضافة بند" },
  deleteInvoice: { en: "Delete invoice", ar: "حذف الفاتورة" },
  createInvoice: { en: "Create invoice", ar: "إنشاء الفاتورة" },
  confirmDeleteInvoice: { en: (p) => `Delete invoice ${p.number}? This can't be undone.`, ar: (p) => `هل تريد حذف الفاتورة ${p.number}؟ لا يمكن التراجع عن هذا الإجراء.` },
  statusDraft: { en: "Draft", ar: "مسودة" },
  statusSent: { en: "Sent", ar: "مرسلة" },
  statusPaid: { en: "Paid", ar: "مدفوعة" },
  statusOverdue: { en: "Overdue", ar: "متأخرة" },

  inventoryTitle: { en: "Inventory", ar: "المخزون" },
  inventorySubtitle: { en: (p) => `${p.n} products${p.low ? ` · ${p.low} below reorder level` : ""}`, ar: (p) => `${p.n} منتج${p.low ? ` · ${p.low} أقل من حد إعادة الطلب` : ""}` },
  newProduct: { en: "New product", ar: "منتج جديد" },
  editProductTitle: { en: "Edit product", ar: "تعديل المنتج" },
  newProductTitle: { en: "New product", ar: "منتج جديد" },
  noProductsTitle: { en: "No products yet", ar: "لا توجد منتجات بعد" },
  noProductsHint: { en: "Add a product to start tracking stock.", ar: "أضف منتجًا لتبدأ بمتابعة المخزون." },
  colProduct: { en: "Product", ar: "المنتج" },
  colSku: { en: "SKU", ar: "الرمز" },
  colCategory: { en: "Category", ar: "الفئة" },
  colStock: { en: "Stock", ar: "المخزون" },
  productName: { en: "Product name", ar: "اسم المنتج" },
  sku: { en: "SKU", ar: "رمز الصنف" },
  category: { en: "Category", ar: "الفئة" },
  stock: { en: "Stock", ar: "المخزون" },
  reorderAt: { en: "Reorder at", ar: "حد إعادة الطلب" },
  deleteProduct: { en: "Delete product", ar: "حذف المنتج" },
  addProduct: { en: "Add product", ar: "إضافة المنتج" },
  confirmDeleteProduct: { en: (p) => `Delete ${p.name}? This can't be undone.`, ar: (p) => `هل تريد حذف "${p.name}"؟ لا يمكن التراجع عن هذا الإجراء.` },

  hrTitle: { en: "Employees", ar: "الموظفون" },
  hrSubtitle: { en: (p) => `${p.n} people`, ar: (p) => `${p.n} موظف` },
  newEmployee: { en: "New employee", ar: "موظف جديد" },
  editEmployeeTitle: { en: "Edit employee", ar: "تعديل الموظف" },
  newEmployeeTitle: { en: "New employee", ar: "موظف جديد" },
  noEmployeesTitle: { en: "No employees yet", ar: "لا يوجد موظفون بعد" },
  noEmployeesHint: { en: "Add your first team member.", ar: "أضف أول عضو في فريقك." },
  jobTitle: { en: "Job title", ar: "المسمى الوظيفي" },
  department: { en: "Department", ar: "القسم" },
  removeEmployee: { en: "Remove employee", ar: "إزالة الموظف" },
  addEmployee: { en: "Add employee", ar: "إضافة الموظف" },
  confirmRemoveEmployee: { en: (p) => `Remove ${p.name}? This can't be undone.`, ar: (p) => `هل تريد إزالة "${p.name}"؟ لا يمكن التراجع عن هذا الإجراء.` },

  projectsTitle: { en: "Projects", ar: "المشاريع" },
  projectsSubtitle: { en: (p) => `${p.n} active`, ar: (p) => `${p.n} مشروع نشط` },
  newProject: { en: "New project", ar: "مشروع جديد" },
  editProjectTitle: { en: "Edit project", ar: "تعديل المشروع" },
  newProjectTitle: { en: "New project", ar: "مشروع جديد" },
  noProjectsTitle: { en: "No projects yet", ar: "لا توجد مشاريع بعد" },
  noProjectsHint: { en: "Start a project to plan and track work.", ar: "ابدأ مشروعًا لتخطيط الأعمال ومتابعتها." },
  tasksDoneLine: { en: (p) => `${p.done} of ${p.n} tasks done`, ar: (p) => `${p.done} من ${p.n} مهام مكتملة` },
  allProjects: { en: "All projects", ar: "كل المشاريع" },
  addTaskPlaceholder: { en: "Add a task…", ar: "أضف مهمة..." },
  add: { en: "Add", ar: "إضافة" },
  noTasks: { en: "No tasks", ar: "لا توجد مهام" },
  projectName: { en: "Project name", ar: "اسم المشروع" },
  client: { en: "Client", ar: "العميل" },
  deleteProject: { en: "Delete project", ar: "حذف المشروع" },
  createProject: { en: "Create project", ar: "إنشاء المشروع" },
  confirmDeleteProject: { en: (p) => `Delete ${p.name}? This can't be undone.`, ar: (p) => `هل تريد حذف "${p.name}"؟ لا يمكن التراجع عن هذا الإجراء.` },
  taskTodo: { en: "To do", ar: "قيد الانتظار" },
  taskInProgress: { en: "In progress", ar: "قيد التنفيذ" },
  taskDone: { en: "Done", ar: "مكتملة" },

  settingsTitle: { en: "Settings", ar: "الإعدادات" },
  settingsSubtitle: { en: "Company preferences", ar: "إعدادات الشركة" },
  companyName: { en: "Company name", ar: "اسم الشركة" },
  currency: { en: "Currency", ar: "العملة" },
  dataAutoSaved: { en: "Data is saved automatically as you work — nothing to export or sync manually.", ar: "يتم حفظ بياناتك تلقائيًا أثناء العمل — لا حاجة للتصدير أو المزامنة يدويًا." },

  posTitle: { en: "Point of Sale", ar: "نقطة البيع" },
  posSubtitleEmpty: { en: "No sales yet today", ar: "لا توجد مبيعات اليوم بعد" },
  todaysSalesLine: { en: (p) => `${p.n} sales today · ${p.total}`, ar: (p) => `${p.n} عملية بيع اليوم · ${p.total}` },
  categories: { en: "Categories", ar: "الفئات" },
  itemsCount: { en: (p) => `${p.n} item${p.n === 1 ? "" : "s"}`, ar: (p) => `${p.n} صنف` },
  cart: { en: "Cart", ar: "السلة" },
  emptyCart: { en: "Your cart is empty. Tap a product to add it.", ar: "السلة فارغة. اضغط على منتج لإضافته." },
  cartBarLine: { en: (p) => `${p.n} item${p.n === 1 ? "" : "s"} · ${p.total}`, ar: (p) => `${p.n} صنف · ${p.total}` },
  completeSale: { en: "Complete sale", ar: "إتمام البيع" },
  saleCompleted: { en: "Sale completed", ar: "تمت عملية البيع" },
  noProductsPosHint: { en: "Add products in Inventory to start selling.", ar: "أضف منتجات في المخزون لتبدأ البيع." },

  printPdf: { en: "Print / Save as PDF", ar: "طباعة / حفظ PDF" },
  printPreview: { en: "Print preview", ar: "معاينة الطباعة" },
  invoiceWord: { en: "Invoice", ar: "فاتورة" },

  createAccountTitle: { en: "Create your login", ar: "أنشئ بيانات الدخول" },
  loginTitle: { en: "Log in", ar: "تسجيل الدخول" },
  username: { en: "Username", ar: "اسم المستخدم" },
  password: { en: "Password", ar: "كلمة المرور" },
  confirmPassword: { en: "Confirm password", ar: "تأكيد كلمة المرور" },
  createAccount: { en: "Create account", ar: "إنشاء الحساب" },
  login: { en: "Log in", ar: "دخول" },
  passwordHint: { en: "At least 4 characters", ar: "٤ أحرف على الأقل" },
  passwordMismatch: { en: "Passwords don't match", ar: "كلمتا المرور غير متطابقتين" },
  loginError: { en: "Incorrect username or password", ar: "اسم المستخدم أو كلمة المرور غير صحيحة" },
  forgotPassword: { en: "Forgot password?", ar: "نسيت كلمة المرور؟" },
  resetWarning: { en: "This erases all app data and starts over. This can't be undone.", ar: "سيؤدي هذا لمسح جميع بيانات التطبيق والبدء من جديد. لا يمكن التراجع عن هذا الإجراء." },
  resetConfirm: { en: "Erase and start over", ar: "مسح والبدء من جديد" },
  logout: { en: "Log out", ar: "تسجيل الخروج" },
  loggedInAs: { en: (p) => `Logged in as ${p.username}`, ar: (p) => `مسجّل الدخول باسم ${p.username}` },
};

function makeT(lang) {
  return (key, params) => {
    const entry = STRINGS[key];
    if (!entry) return key;
    const val = entry[lang] ?? entry.en;
    return typeof val === "function" ? val(params || {}) : val;
  };
}

const MONTHS_EN = ["Jan", "Feb", "Mar", "Apr", "May", "Jun", "Jul", "Aug", "Sep", "Oct", "Nov", "Dec"];
const MONTHS_AR = ["يناير", "فبراير", "مارس", "أبريل", "مايو", "يونيو", "يوليو", "أغسطس", "سبتمبر", "أكتوبر", "نوفمبر", "ديسمبر"];

/* ---------- helpers ---------- */
let idCounter = 0;
const genId = (prefix) => `${prefix}_${Date.now().toString(36)}_${(idCounter++).toString(36)}`;

async function persist(key, value) {
  try { await window.storage.set(key, JSON.stringify(value)); }
  catch (err) { console.error("ODS: failed to save", key, err); }
}
async function loadKey(key, fallback) {
  try {
    const res = await window.storage.get(key);
    return res && res.value ? JSON.parse(res.value) : fallback;
  } catch (err) { return fallback; }
}

function formatMoney(amount, symbol, lang) {
  const n = Number(amount) || 0;
  const numStr = n.toLocaleString("en-US", { minimumFractionDigits: 2, maximumFractionDigits: 2 });
  return lang === "ar" ? `${numStr} ${symbol}` : `${symbol}${numStr}`;
}
function formatDate(dateStr, lang) {
  const d = new Date(dateStr);
  if (isNaN(d.getTime())) return "—";
  const months = lang === "ar" ? MONTHS_AR : MONTHS_EN;
  return `${d.getDate()} ${months[d.getMonth()]} ${d.getFullYear()}`;
}
function isoDaysFromNow(n) {
  const d = new Date();
  d.setDate(d.getDate() + n);
  return d.toISOString().slice(0, 10);
}
function invoiceTotal(inv) {
  return inv.items.reduce((sum, it) => sum + Number(it.qty) * Number(it.price), 0);
}
async function hashPassword(pw) {
  try {
    const buf = await crypto.subtle.digest("SHA-256", new TextEncoder().encode(pw));
    return Array.from(new Uint8Array(buf)).map((b) => b.toString(16).padStart(2, "0")).join("");
  } catch (err) {
    return `plain:${pw}`; // fallback if Web Crypto is unavailable
  }
}

/* ---------- seed data ---------- */
const seedContacts = [
  { id: "c1", name: "Sarah Chen", company: "Nova Retail Group", email: "sarah.chen@novaretail.com", phone: "+1 555 0142", value: 8500, stage: "Qualified" },
  { id: "c2", name: "Marcus Webb", company: "Webb & Sons Logistics", email: "marcus@webbsons.com", phone: "+1 555 0198", value: 15000, stage: "Proposal" },
  { id: "c3", name: "Layla Haddad", company: "Haddad Interiors", email: "layla@haddadinteriors.com", phone: "+971 4 555 0110", value: 6200, stage: "New" },
  { id: "c4", name: "Tom Richter", company: "Richter Manufacturing", email: "tom.richter@richtermfg.com", phone: "+1 555 0176", value: 22000, stage: "Won" },
  { id: "c5", name: "Priya Nair", company: "Nair Consulting", email: "priya@nairconsulting.com", phone: "+1 555 0133", value: 4800, stage: "New" },
  { id: "c6", name: "Diego Alvarez", company: "Alvarez Foods", email: "diego@alvarezfoods.com", phone: "+1 555 0187", value: 9300, stage: "Lost" },
];

const seedProducts = [
  { id: "p1", name: "Wireless Mouse", sku: "WM-100", category: "Electronics", price: 24.99, stock: 120, reorder: 30 },
  { id: "p2", name: "Mechanical Keyboard", sku: "KB-220", category: "Electronics", price: 79.99, stock: 8, reorder: 15 },
  { id: "p3", name: "Office Chair — Ergo", sku: "CH-310", category: "Furniture", price: 189, stock: 14, reorder: 10 },
  { id: "p4", name: "Standing Desk", sku: "DK-450", category: "Furniture", price: 349, stock: 5, reorder: 8 },
  { id: "p5", name: "Notebook Set (A5)", sku: "ST-010", category: "Stationery", price: 6.5, stock: 300, reorder: 50 },
  { id: "p6", name: "USB-C Hub", sku: "AC-075", category: "Electronics", price: 34.99, stock: 45, reorder: 20 },
  { id: "p7", name: "Sticky Notes (3-pack)", sku: "ST-021", category: "Stationery", price: 3.25, stock: 150, reorder: 40 },
  { id: "p8", name: "Ballpoint Pens (Box of 12)", sku: "ST-034", category: "Stationery", price: 4.5, stock: 200, reorder: 50 },
  { id: "p9", name: "Coffee Pods (Box of 24)", sku: "PN-011", category: "Pantry", price: 18.5, stock: 40, reorder: 15 },
  { id: "p10", name: "Bottled Water (Case of 24)", sku: "PN-022", category: "Pantry", price: 9.99, stock: 60, reorder: 20 },
];

const seedEmployees = [
  { id: "e1", name: "Amara Okafor", title: "Sales Manager", department: "Sales", email: "amara.okafor@ods.demo" },
  { id: "e2", name: "Ben Foster", title: "Warehouse Lead", department: "Operations", email: "ben.foster@ods.demo" },
  { id: "e3", name: "Yuki Tanaka", title: "Accountant", department: "Finance", email: "yuki.tanaka@ods.demo" },
  { id: "e4", name: "Hana Youssef", title: "HR Coordinator", department: "People", email: "hana.youssef@ods.demo" },
  { id: "e5", name: "Chris Doyle", title: "Project Manager", department: "Operations", email: "chris.doyle@ods.demo" },
];

const seedProjects = [
  { id: "pr1", name: "Website Relaunch", client: "Nova Retail Group", tasks: [
    { id: "t1", title: "Wireframes", status: "done" },
    { id: "t2", title: "Design system", status: "done" },
    { id: "t3", title: "Frontend build", status: "inprogress" },
    { id: "t4", title: "QA & launch", status: "todo" },
  ]},
  { id: "pr2", name: "Warehouse Automation", client: "Internal", tasks: [
    { id: "t5", title: "Vendor selection", status: "done" },
    { id: "t6", title: "Install sensors", status: "inprogress" },
    { id: "t7", title: "Staff training", status: "todo" },
    { id: "t8", title: "Go-live", status: "todo" },
  ]},
];

const seedInvoices = [
  { id: "inv1", number: "INV-0001", customer: "Richter Manufacturing", date: isoDaysFromNow(-18), dueDate: isoDaysFromNow(-4), status: "Paid",
    items: [{ id: "li1", name: "Standing Desk", qty: 10, price: 349 }] },
  { id: "inv2", number: "INV-0002", customer: "Webb & Sons Logistics", date: isoDaysFromNow(-6), dueDate: isoDaysFromNow(9), status: "Sent",
    items: [{ id: "li2", name: "Office Chair — Ergo", qty: 5, price: 189 }, { id: "li3", name: "Standing Desk", qty: 2, price: 349 }] },
  { id: "inv3", number: "INV-0003", customer: "Nova Retail Group", date: isoDaysFromNow(-1), dueDate: isoDaysFromNow(14), status: "Draft",
    items: [{ id: "li4", name: "Wireless Mouse", qty: 20, price: 24.99 }, { id: "li5", name: "USB-C Hub", qty: 10, price: 34.99 }] },
  { id: "inv4", number: "INV-0004", customer: "Alvarez Foods", date: isoDaysFromNow(-40), dueDate: isoDaysFromNow(-12), status: "Overdue",
    items: [{ id: "li6", name: "Notebook Set (A5)", qty: 100, price: 6.5 }] },
];

const seedCompany = { name: "My Company", currency: "$" };

/* ---------- shared style tokens ---------- */
const BTN_PRIMARY = "inline-flex items-center justify-center gap-1.5 rounded-lg bg-stone-900 px-4 py-2 text-sm font-medium text-white hover:bg-stone-800 disabled:opacity-40 disabled:cursor-not-allowed transition-colors";
const BTN_SECONDARY = "inline-flex items-center justify-center gap-1.5 rounded-lg border border-stone-300 px-4 py-2 text-sm font-medium text-stone-700 hover:bg-stone-50 transition-colors";
const BTN_DANGER = "inline-flex items-center justify-center gap-1.5 rounded-lg bg-rose-600 px-4 py-2 text-sm font-medium text-white hover:bg-rose-700 transition-colors";
const INPUT = "w-full rounded-lg border border-stone-300 px-3 py-2 text-sm text-stone-900 placeholder-stone-400 focus:outline-none focus:ring-2 focus:ring-stone-400 focus:border-stone-400";
const LABEL = "block text-xs font-medium uppercase tracking-wide text-stone-500 mb-1";

/* ---------- primitives ---------- */
function Field({ label, children }) {
  return (
    <label className="block">
      <span className={LABEL}>{label}</span>
      {children}
    </label>
  );
}

function Badge({ children, className = "" }) {
  return (
    <span className={`inline-flex items-center whitespace-nowrap rounded-full border px-2.5 py-0.5 text-xs font-medium ${className}`}>
      {children}
    </span>
  );
}

function IconButton({ icon: Icon, onClick, label, danger }) {
  return (
    <button
      onClick={onClick}
      aria-label={label}
      title={label}
      className={`rounded-lg p-1.5 text-stone-400 hover:bg-stone-100 focus:outline-none focus:ring-2 focus:ring-stone-400 ${danger ? "hover:text-rose-600" : "hover:text-stone-700"}`}
    >
      <Icon size={16} />
    </button>
  );
}

function Modal({ title, onClose, children, wide }) {
  const { t } = useLang();
  return (
    <div className="fixed inset-0 z-50 flex items-end justify-center bg-stone-900/50 sm:items-center sm:p-4" onClick={onClose}>
      <div
        className={`max-h-screen w-full overflow-y-auto rounded-t-2xl bg-white shadow-xl sm:rounded-2xl ${wide ? "sm:max-w-2xl" : "sm:max-w-md"}`}
        onClick={(e) => e.stopPropagation()}
      >
        <div className="flex items-center justify-between border-b border-stone-200 px-5 py-4">
          <h3 className="font-serif text-lg text-stone-900">{title}</h3>
          <IconButton icon={X} onClick={onClose} label={t("close")} />
        </div>
        <div className="p-5">{children}</div>
      </div>
    </div>
  );
}

function ConfirmDialog({ label, onConfirm, onCancel }) {
  const { t } = useLang();
  return (
    <Modal title={t("confirmTitle")} onClose={onCancel}>
      <p className="text-sm text-stone-600">{label}</p>
      <div className="mt-5 flex justify-end gap-2">
        <button onClick={onCancel} className={BTN_SECONDARY}>{t("cancel")}</button>
        <button onClick={onConfirm} className={BTN_DANGER}>
          <Trash2 size={15} /> {t("delete")}
        </button>
      </div>
    </Modal>
  );
}

function EmptyState({ icon: Icon, title, hint, actionLabel, onAction }) {
  return (
    <div className="flex flex-col items-center justify-center rounded-2xl border border-dashed border-stone-300 px-6 py-14 text-center">
      <Icon size={26} className="text-stone-300" />
      <p className="mt-3 font-serif text-base text-stone-700">{title}</p>
      <p className="mt-1 max-w-xs text-sm text-stone-500">{hint}</p>
      {actionLabel && (
        <button onClick={onAction} className={`${BTN_PRIMARY} mt-4`}>
          <Plus size={16} /> {actionLabel}
        </button>
      )}
    </div>
  );
}

function SectionHeader({ title, subtitle, action }) {
  return (
    <div className="mb-5 flex flex-wrap items-end justify-between gap-3">
      <div>
        <h2 className="font-serif text-xl text-stone-900 sm:text-2xl">{title}</h2>
        {subtitle && <p className="mt-0.5 text-sm text-stone-500">{subtitle}</p>}
      </div>
      {action}
    </div>
  );
}

function initials(name) {
  return (name || "?").trim().split(/\s+/).map((w) => w[0]).slice(0, 2).join("").toUpperCase();
}

function Avatar({ name, className = "" }) {
  return (
    <div className={`flex h-9 w-9 shrink-0 items-center justify-center rounded-full bg-stone-200 font-serif text-xs font-semibold text-stone-600 ${className}`}>
      {initials(name)}
    </div>
  );
}

/* ---------- top bar ---------- */
function TopBar({ company, currentApp, onNavigate }) {
  const { t, lang, toggleLang } = useLang();
  const active = APPS.find((a) => a.id === currentApp);
  return (
    <header className="sticky top-0 z-30 bg-stone-900 text-white">
      <div className="mx-auto flex max-w-6xl items-center gap-2 px-4 py-3 sm:px-6">
        <button onClick={() => onNavigate(null)} className="flex shrink-0 items-center gap-2">
          <span className="flex h-8 w-8 items-center justify-center rounded-lg font-serif text-sm font-bold text-stone-900" style={{ backgroundColor: BRAND.brass }}>
            O
          </span>
          <span className="hidden sm:block">
            <span className="block font-serif text-base leading-none">ODS</span>
            <span className="block text-xs uppercase tracking-wider text-stone-400">{t("tagline")}</span>
          </span>
        </button>

        <button
          onClick={() => onNavigate(null)}
          aria-label={t("allApps")}
          className={`ms-1 rounded-lg p-2 hover:bg-stone-800 focus:outline-none focus:ring-2 focus:ring-stone-600 ${currentApp === null ? "bg-stone-800" : ""}`}
        >
          <LayoutGrid size={18} />
        </button>

        <nav className="hidden items-center gap-1 lg:flex">
          {APPS.map((a) => (
            <button
              key={a.id}
              onClick={() => onNavigate(a.id)}
              className={`flex items-center gap-1.5 rounded-lg px-2.5 py-1.5 text-sm font-medium hover:bg-stone-800 ${
                currentApp === a.id ? "bg-stone-800 text-white" : "text-stone-300"
              }`}
            >
              <a.icon size={15} />
              {t(`app_${a.id}_label`)}
            </button>
          ))}
        </nav>

        <div className="ms-auto flex items-center gap-1">
          <button onClick={toggleLang} className="flex items-center gap-1.5 rounded-lg px-2.5 py-1.5 text-xs font-medium text-stone-300 hover:bg-stone-800">
            <Languages size={15} />
            {lang === "en" ? "العربية" : "English"}
          </button>
          <button aria-label={t("search")} className="rounded-lg p-2 text-stone-300 hover:bg-stone-800">
            <Search size={18} />
          </button>
          <button aria-label={t("notifications")} className="rounded-lg p-2 text-stone-300 hover:bg-stone-800">
            <Bell size={18} />
          </button>
          <div className="ms-1 flex h-8 w-8 items-center justify-center rounded-full bg-stone-700 font-serif text-xs font-semibold">
            {initials(company.name)}
          </div>
        </div>
      </div>
      {active && (
        <div className="border-t border-stone-800 px-4 py-2 text-xs text-stone-400 sm:px-6">
          <button onClick={() => onNavigate(null)} className="hover:text-stone-200">ODS</button>
          <span className="mx-1.5">/</span>
          <span className="text-stone-200">{t(`app_${active.id}_label`)}</span>
        </div>
      )}
    </header>
  );
}

/* ---------- home ---------- */
function StatCard({ icon: Icon, label, value, accent }) {
  return (
    <div className="min-w-0">
      <div className="flex items-center gap-1.5 text-stone-400">
        <Icon size={13} />
        <span className="text-xs font-medium uppercase tracking-wider">{label}</span>
      </div>
      <div className={`mt-1 truncate font-mono text-xl font-semibold sm:text-2xl ${accent}`}>{value}</div>
    </div>
  );
}

function Home({ company, contacts, invoices, products, projects, posOrders, onNavigate }) {
  const { t, lang, ForwardIcon } = useLang();
  const posTotal = posOrders.reduce((s, o) => s + o.total, 0);
  const revenue = invoices.filter((i) => i.status === "Paid").reduce((s, i) => s + invoiceTotal(i), 0) + posTotal;
  const pipeline = contacts.filter((c) => c.stage !== "Won" && c.stage !== "Lost").reduce((s, c) => s + Number(c.value || 0), 0);
  const lowStock = products.filter((p) => Number(p.stock) <= Number(p.reorder)).length;
  const openTasks = projects.reduce((s, p) => s + p.tasks.filter((tk) => tk.status !== "done").length, 0);

  const chartData = INVOICE_STATUSES.map((s) => ({
    name: t(STATUS_LABEL_KEY[s]),
    total: invoices.filter((i) => i.status === s).reduce((sum, i) => sum + invoiceTotal(i), 0),
  }));

  return (
    <div className="mx-auto max-w-6xl px-4 py-6 sm:px-6 sm:py-8">
      <div className="mb-6">
        <p className="text-sm text-stone-500">{t("welcomeBack")}</p>
        <h1 className="font-serif text-2xl text-stone-900 sm:text-3xl">{company.name}</h1>
      </div>

      <div className="mb-6 rounded-2xl bg-stone-900 px-5 py-5 sm:px-6 sm:py-6">
        <div className="grid grid-cols-2 gap-5 sm:grid-cols-4">
          <StatCard icon={DollarSign} label={t("kpiRevenue")} value={formatMoney(revenue, company.currency, lang)} accent="text-emerald-400" />
          <StatCard icon={TrendingUp} label={t("kpiPipeline")} value={formatMoney(pipeline, company.currency, lang)} accent="text-sky-400" />
          <StatCard icon={AlertTriangle} label={t("kpiLowStock")} value={lowStock} accent={lowStock > 0 ? "text-amber-400" : "text-stone-200"} />
          <StatCard icon={CheckCircle2} label={t("kpiOpenTasks")} value={openTasks} accent="text-violet-400" />
        </div>
      </div>

      <div className="mb-8 rounded-2xl border border-stone-200 bg-white p-5">
        <h3 className="mb-4 font-serif text-base text-stone-900">{t("revenueByStatus")}</h3>
        <ResponsiveContainer width="100%" height={200}>
          <BarChart data={chartData}>
            <CartesianGrid strokeDasharray="3 3" stroke="#e7e5e4" vertical={false} />
            <XAxis dataKey="name" tick={{ fontSize: 12, fill: "#78716c" }} axisLine={{ stroke: "#e7e5e4" }} tickLine={false} />
            <YAxis tick={{ fontSize: 12, fill: "#78716c" }} axisLine={false} tickLine={false} width={40} orientation={lang === "ar" ? "right" : "left"} />
            <Tooltip formatter={(v) => formatMoney(v, company.currency, lang)} contentStyle={{ borderRadius: 8, borderColor: "#e7e5e4", fontSize: 13 }} />
            <Bar dataKey="total" radius={[4, 4, 0, 0]} fill="#B5852B" />
          </BarChart>
        </ResponsiveContainer>
      </div>

      <h3 className="mb-3 font-serif text-base text-stone-900">{t("appsHeading")}</h3>
      <div className="grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-3">
        {APPS.map((a) => (
          <button
            key={a.id}
            onClick={() => onNavigate(a.id)}
            className="group relative flex items-start gap-3 overflow-hidden rounded-2xl border border-stone-200 bg-white p-4 pt-5 text-start shadow-sm transition hover:-translate-y-0.5 hover:shadow-md"
          >
            <span className={`absolute inset-x-0 top-0 h-1.5 ${a.tab}`} />
            <span className="flex h-10 w-10 shrink-0 items-center justify-center rounded-xl bg-stone-100 text-stone-700">
              <a.icon size={19} />
            </span>
            <span className="min-w-0 flex-1">
              <span className="block font-serif text-base text-stone-900">{t(`app_${a.id}_label`)}</span>
              <span className="block text-sm text-stone-500">{t(`app_${a.id}_desc`)}</span>
            </span>
            <ForwardIcon size={16} className="mt-2 shrink-0 text-stone-300 transition group-hover:text-stone-500" />
          </button>
        ))}
      </div>
    </div>
  );
}

/* ---------- CRM ---------- */
function CRM({ contacts, currency, openModal }) {
  const { t, lang } = useLang();
  const total = contacts.reduce((s, c) => s + Number(c.value || 0), 0);
  return (
    <div className="mx-auto max-w-6xl px-4 py-6 sm:px-6 sm:py-8">
      <SectionHeader
        title={t("crmTitle")}
        subtitle={t("crmSubtitle", { n: contacts.length, total: formatMoney(total, currency, lang) })}
        action={
          <button className={BTN_PRIMARY} onClick={() => openModal("contact", null)}>
            <Plus size={16} /> {t("newLead")}
          </button>
        }
      />
      {contacts.length === 0 ? (
        <EmptyState icon={Users} title={t("noLeadsTitle")} hint={t("noLeadsHint")} actionLabel={t("newLead")} onAction={() => openModal("contact", null)} />
      ) : (
        <div className="flex gap-4 overflow-x-auto pb-3">
          {STAGES.map((stg) => {
            const items = contacts.filter((c) => c.stage === stg);
            return (
              <div key={stg} className="w-72 shrink-0">
                <div className="mb-2 flex items-center justify-between px-1">
                  <span className="text-sm font-semibold text-stone-700">{t(STAGE_LABEL_KEY[stg])}</span>
                  <span className="text-xs text-stone-400">{items.length}</span>
                </div>
                <div className="space-y-2">
                  {items.map((c) => (
                    <button key={c.id} onClick={() => openModal("contact", c)} className="w-full rounded-xl border border-stone-200 bg-white p-3 text-start shadow-sm hover:shadow-md">
                      <div className="flex items-center gap-2">
                        <Avatar name={c.name} />
                        <div className="min-w-0">
                          <p className="truncate text-sm font-medium text-stone-900">{c.name}</p>
                          <p className="truncate text-xs text-stone-500">{c.company}</p>
                        </div>
                      </div>
                      <div className="mt-2 flex items-center justify-between">
                        <span className="font-mono text-sm font-semibold text-stone-700">{formatMoney(c.value, currency, lang)}</span>
                        <Badge className={STAGE_STYLES[c.stage]}>{t(STAGE_LABEL_KEY[c.stage])}</Badge>
                      </div>
                    </button>
                  ))}
                  {items.length === 0 && (
                    <div className="rounded-xl border border-dashed border-stone-200 p-3 text-center text-xs text-stone-400">{t("noLeadsInColumn")}</div>
                  )}
                </div>
              </div>
            );
          })}
        </div>
      )}
    </div>
  );
}

function ContactForm({ initial, onSave, onCancel, onDelete }) {
  const { t } = useLang();
  const [form, setForm] = useState(initial || { name: "", company: "", email: "", phone: "", value: "", stage: "New" });
  const set = (k) => (e) => setForm((f) => ({ ...f, [k]: e.target.value }));
  const canSave = form.name.trim().length > 0;
  return (
    <div className="space-y-4">
      <Field label={t("name")}>
        <input className={INPUT} value={form.name} onChange={set("name")} />
      </Field>
      <Field label={t("company")}>
        <input className={INPUT} value={form.company} onChange={set("company")} />
      </Field>
      <div className="grid grid-cols-2 gap-3">
        <Field label={t("email")}>
          <input className={INPUT} value={form.email} onChange={set("email")} type="email" />
        </Field>
        <Field label={t("phone")}>
          <input className={INPUT} value={form.phone} onChange={set("phone")} />
        </Field>
      </div>
      <div className="grid grid-cols-2 gap-3">
        <Field label={t("dealValue")}>
          <input className={INPUT} value={form.value} onChange={set("value")} placeholder="0.00" type="number" min="0" step="0.01" />
        </Field>
        <Field label={t("stage")}>
          <select className={INPUT} value={form.stage} onChange={set("stage")}>
            {STAGES.map((s) => (
              <option key={s} value={s}>{t(STAGE_LABEL_KEY[s])}</option>
            ))}
          </select>
        </Field>
      </div>
      <div className="flex items-center justify-between pt-2">
        <div>{initial && <button onClick={onDelete} className="text-sm font-medium text-rose-600 hover:text-rose-700">{t("deleteLead")}</button>}</div>
        <div className="flex gap-2">
          <button onClick={onCancel} className={BTN_SECONDARY}>{t("cancel")}</button>
          <button disabled={!canSave} onClick={() => onSave({ ...form, value: Number(form.value) || 0 })} className={BTN_PRIMARY}>
            {initial ? t("save") : t("addLead")}
          </button>
        </div>
      </div>
    </div>
  );
}

/* ---------- Sales / Invoicing ---------- */
function Sales({ invoices, currency, openModal, onSetStatus, onPrint }) {
  const { t, lang } = useLang();
  const outstanding = invoices.filter((i) => i.status === "Sent" || i.status === "Overdue").reduce((s, i) => s + invoiceTotal(i), 0);
  const sorted = invoices.slice().sort((a, b) => new Date(b.date) - new Date(a.date));
  return (
    <div className="mx-auto max-w-6xl px-4 py-6 sm:px-6 sm:py-8">
      <SectionHeader
        title={t("salesTitle")}
        subtitle={t("salesSubtitle", { n: invoices.length, total: formatMoney(outstanding, currency, lang) })}
        action={
          <button className={BTN_PRIMARY} onClick={() => openModal("invoice", null)}>
            <Plus size={16} /> {t("newInvoice")}
          </button>
        }
      />
      {invoices.length === 0 ? (
        <EmptyState icon={FileText} title={t("noInvoicesTitle")} hint={t("noInvoicesHint")} actionLabel={t("newInvoice")} onAction={() => openModal("invoice", null)} />
      ) : (
        <div className="grid grid-cols-1 gap-3 sm:grid-cols-2 lg:grid-cols-3">
          {sorted.map((inv) => (
            <div key={inv.id} className="overflow-hidden rounded-2xl border border-stone-200 bg-white shadow-sm">
              <button onClick={() => openModal("invoice", inv)} className="w-full p-4 text-start hover:bg-stone-50">
                <div className="flex items-start justify-between gap-3">
                  <div className="min-w-0">
                    <p className="font-mono text-xs text-stone-500">{inv.number}</p>
                    <p className="truncate font-serif text-base text-stone-900">{inv.customer}</p>
                  </div>
                  <Badge className={STATUS_STYLES[inv.status]}>{t(STATUS_LABEL_KEY[inv.status])}</Badge>
                </div>
                <div className="mt-3 flex items-center justify-between">
                  <span className="text-xs text-stone-500">{formatDate(inv.date, lang)}</span>
                  <span className="font-mono text-base font-semibold text-stone-900">{formatMoney(invoiceTotal(inv), currency, lang)}</span>
                </div>
              </button>
              <div className="flex items-center gap-1 border-t border-stone-100 px-3 py-2">
                {inv.status !== "Paid" && (
                  <button onClick={() => onSetStatus(inv.id, "Paid")} className="rounded-lg px-2.5 py-1.5 text-xs font-medium text-emerald-700 hover:bg-emerald-50">
                    {t("markPaid")}
                  </button>
                )}
                <button onClick={() => onPrint(inv)} className="ms-auto flex items-center gap-1 rounded-lg px-2.5 py-1.5 text-xs font-medium text-stone-600 hover:bg-stone-100">
                  <Printer size={14} /> {t("printPdf")}
                </button>
              </div>
            </div>
          ))}
        </div>
      )}
    </div>
  );
}

function InvoiceForm({ initial, contacts, products, currency, nextNumber, onSave, onCancel, onDelete }) {
  const { t, lang } = useLang();
  const [form, setForm] = useState(
    initial
      ? { ...initial }
      : { number: nextNumber, customer: "", date: new Date().toISOString().slice(0, 10), dueDate: isoDaysFromNow(14), status: "Draft",
          items: [{ id: genId("li"), name: "", qty: 1, price: 0 }] }
  );
  const set = (k) => (e) => setForm((f) => ({ ...f, [k]: e.target.value }));
  const updateItem = (idx, patch) => {
    setForm((f) => { const items = f.items.slice(); items[idx] = { ...items[idx], ...patch }; return { ...f, items }; });
  };
  const addItem = () => setForm((f) => ({ ...f, items: [...f.items, { id: genId("li"), name: "", qty: 1, price: 0 }] }));
  const removeItem = (idx) => setForm((f) => ({ ...f, items: f.items.filter((_, i) => i !== idx) }));
  const handleNameBlur = (idx, value) => {
    const v = value.trim().toLowerCase();
    const match = products.find((p) => productName(p, lang).toLowerCase() === v || p.name.toLowerCase() === v);
    if (match) updateItem(idx, { price: form.items[idx].price ? form.items[idx].price : match.price });
  };
  const total = form.items.reduce((s, it) => s + Number(it.qty || 0) * Number(it.price || 0), 0);
  const canSave = form.customer.trim().length > 0 && form.items.some((it) => it.name.trim().length > 0);

  return (
    <div className="space-y-4">
      <div className="grid grid-cols-2 gap-3">
        <Field label={t("invoiceNumber")}>
          <input className={INPUT} value={form.number} onChange={set("number")} />
        </Field>
        <Field label={t("status")}>
          <select className={INPUT} value={form.status} onChange={set("status")}>
            {INVOICE_STATUSES.map((s) => (
              <option key={s} value={s}>{t(STATUS_LABEL_KEY[s])}</option>
            ))}
          </select>
        </Field>
      </div>
      <Field label={t("customer")}>
        <input className={INPUT} list="ods-customers" value={form.customer} onChange={set("customer")} placeholder={t("customerPlaceholder")} />
      </Field>
      <datalist id="ods-customers">
        {contacts.map((c) => (
          <option key={c.id} value={c.company || c.name} />
        ))}
      </datalist>
      <div className="grid grid-cols-2 gap-3">
        <Field label={t("colDate")}>
          <input type="date" className={INPUT} value={form.date} onChange={set("date")} />
        </Field>
        <Field label={t("dueDate")}>
          <input type="date" className={INPUT} value={form.dueDate} onChange={set("dueDate")} />
        </Field>
      </div>

      <div>
        <span className={LABEL}>{t("lineItems")}</span>
        <datalist id="ods-products">
          {products.map((p) => (
            <option key={p.id} value={productName(p, lang)} />
          ))}
        </datalist>
        <div className="space-y-2 rounded-xl border border-stone-200 p-3">
          {form.items.map((it, idx) => (
            <div key={it.id} className="grid grid-cols-12 items-center gap-2">
              <input
                className="col-span-12 rounded-lg border border-stone-300 px-2 py-1.5 text-sm sm:col-span-6"
                list="ods-products"
                placeholder={t("itemNamePlaceholder")}
                value={it.name}
                onChange={(e) => updateItem(idx, { name: e.target.value })}
                onBlur={(e) => handleNameBlur(idx, e.target.value)}
              />
              <input
                type="number" min="0" step="1"
                className="col-span-3 rounded-lg border border-stone-300 px-2 py-1.5 text-sm sm:col-span-2"
                placeholder={t("qty")}
                value={it.qty}
                onChange={(e) => updateItem(idx, { qty: e.target.value })}
              />
              <input
                type="number" min="0" step="0.01"
                className="col-span-4 rounded-lg border border-stone-300 px-2 py-1.5 text-sm sm:col-span-2"
                placeholder={t("price")}
                value={it.price}
                onChange={(e) => updateItem(idx, { price: e.target.value })}
              />
              <span className="col-span-4 text-end font-mono text-sm text-stone-600 sm:col-span-1">
                {formatMoney(Number(it.qty || 0) * Number(it.price || 0), "", lang)}
              </span>
              <button type="button" onClick={() => removeItem(idx)} aria-label={t("delete")} className="col-span-1 flex justify-end text-stone-400 hover:text-rose-600">
                <X size={16} />
              </button>
            </div>
          ))}
          <button type="button" onClick={addItem} className="inline-flex items-center gap-1 pt-1 text-sm font-medium text-stone-600 hover:text-stone-900">
            <Plus size={14} /> {t("addLine")}
          </button>
        </div>
      </div>

      <div className="flex items-center justify-between border-t border-stone-200 pt-3">
        <span className="text-sm font-medium text-stone-600">{t("total")}</span>
        <span className="font-mono text-lg font-semibold text-stone-900">{formatMoney(total, currency, lang)}</span>
      </div>

      <div className="flex items-center justify-between pt-2">
        <div>{initial && <button onClick={onDelete} className="text-sm font-medium text-rose-600 hover:text-rose-700">{t("deleteInvoice")}</button>}</div>
        <div className="flex gap-2">
          <button onClick={onCancel} className={BTN_SECONDARY}>{t("cancel")}</button>
          <button
            disabled={!canSave}
            onClick={() =>
              onSave({ ...form, items: form.items.filter((it) => it.name.trim()).map((it) => ({ ...it, qty: Number(it.qty) || 0, price: Number(it.price) || 0 })) })
            }
            className={BTN_PRIMARY}
          >
            {initial ? t("save") : t("createInvoice")}
          </button>
        </div>
      </div>
    </div>
  );
}

/* ---------- Inventory ---------- */
function Inventory({ products, currency, openModal, onAdjustStock }) {
  const { t, lang } = useLang();
  const lowCount = products.filter((p) => Number(p.stock) <= Number(p.reorder)).length;
  return (
    <div className="mx-auto max-w-6xl px-4 py-6 sm:px-6 sm:py-8">
      <SectionHeader
        title={t("inventoryTitle")}
        subtitle={t("inventorySubtitle", { n: products.length, low: lowCount })}
        action={
          <button className={BTN_PRIMARY} onClick={() => openModal("product", null)}>
            <Plus size={16} /> {t("newProduct")}
          </button>
        }
      />
      {products.length === 0 ? (
        <EmptyState icon={Package} title={t("noProductsTitle")} hint={t("noProductsHint")} actionLabel={t("newProduct")} onAction={() => openModal("product", null)} />
      ) : (
        <div className="grid grid-cols-1 gap-3 sm:grid-cols-2 lg:grid-cols-3">
          {products.map((p) => {
            const low = Number(p.stock) <= Number(p.reorder);
            return (
              <div key={p.id} className="overflow-hidden rounded-2xl border border-stone-200 bg-white shadow-sm">
                <button onClick={() => openModal("product", p)} className="w-full p-4 text-start hover:bg-stone-50">
                  <div className="flex items-start justify-between gap-3">
                    <div className="min-w-0">
                      <p className="truncate font-serif text-base text-stone-900">{productName(p, lang)}</p>
                      <p className="font-mono text-xs text-stone-500">{p.sku} · {categoryName(p.category, lang)}</p>
                    </div>
                    <span className="font-mono text-sm font-semibold text-stone-900">{formatMoney(p.price, currency, lang)}</span>
                  </div>
                </button>
                <div className="flex items-center gap-2 border-t border-stone-100 px-4 py-2.5">
                  <span className="text-xs text-stone-500">{t("stock")}</span>
                  <button onClick={() => onAdjustStock(p.id, -1)} aria-label="-1" className="h-6 w-6 rounded-md border border-stone-200 text-stone-500 hover:bg-stone-100">–</button>
                  <span className={`w-8 text-center font-mono text-sm ${low ? "font-semibold text-rose-600" : "text-stone-700"}`}>{p.stock}</span>
                  <button onClick={() => onAdjustStock(p.id, 1)} aria-label="+1" className="h-6 w-6 rounded-md border border-stone-200 text-stone-500 hover:bg-stone-100">+</button>
                  {low && <Badge className="ms-auto border-rose-200 bg-rose-50 text-rose-700">{t("low")}</Badge>}
                </div>
              </div>
            );
          })}
        </div>
      )}
    </div>
  );
}

function ProductForm({ initial, onSave, onCancel, onDelete }) {
  const { t } = useLang();
  const [form, setForm] = useState(initial || { name: "", sku: "", category: "", price: "", stock: "", reorder: "" });
  const set = (k) => (e) => setForm((f) => ({ ...f, [k]: e.target.value }));
  const canSave = form.name.trim().length > 0;
  return (
    <div className="space-y-4">
      <Field label={t("productName")}>
        <input className={INPUT} value={form.name} onChange={set("name")} />
      </Field>
      <div className="grid grid-cols-2 gap-3">
        <Field label={t("sku")}>
          <input className={INPUT} value={form.sku} onChange={set("sku")} />
        </Field>
        <Field label={t("category")}>
          <input className={INPUT} value={form.category} onChange={set("category")} />
        </Field>
      </div>
      <div className="grid grid-cols-3 gap-3">
        <Field label={t("price")}>
          <input type="number" min="0" step="0.01" className={INPUT} value={form.price} onChange={set("price")} />
        </Field>
        <Field label={t("stock")}>
          <input type="number" min="0" step="1" className={INPUT} value={form.stock} onChange={set("stock")} />
        </Field>
        <Field label={t("reorderAt")}>
          <input type="number" min="0" step="1" className={INPUT} value={form.reorder} onChange={set("reorder")} />
        </Field>
      </div>
      <div className="flex items-center justify-between pt-2">
        <div>{initial && <button onClick={onDelete} className="text-sm font-medium text-rose-600 hover:text-rose-700">{t("deleteProduct")}</button>}</div>
        <div className="flex gap-2">
          <button onClick={onCancel} className={BTN_SECONDARY}>{t("cancel")}</button>
          <button
            disabled={!canSave}
            onClick={() => onSave({ ...form, price: Number(form.price) || 0, stock: Number(form.stock) || 0, reorder: Number(form.reorder) || 0 })}
            className={BTN_PRIMARY}
          >
            {initial ? t("save") : t("addProduct")}
          </button>
        </div>
      </div>
    </div>
  );
}

/* ---------- Employees ---------- */
function HR({ employees, openModal }) {
  const { t } = useLang();
  return (
    <div className="mx-auto max-w-6xl px-4 py-6 sm:px-6 sm:py-8">
      <SectionHeader
        title={t("hrTitle")}
        subtitle={t("hrSubtitle", { n: employees.length })}
        action={
          <button className={BTN_PRIMARY} onClick={() => openModal("employee", null)}>
            <Plus size={16} /> {t("newEmployee")}
          </button>
        }
      />
      {employees.length === 0 ? (
        <EmptyState icon={Briefcase} title={t("noEmployeesTitle")} hint={t("noEmployeesHint")} actionLabel={t("newEmployee")} onAction={() => openModal("employee", null)} />
      ) : (
        <div className="grid grid-cols-1 gap-3 sm:grid-cols-2 lg:grid-cols-3">
          {employees.map((e) => (
            <button
              key={e.id}
              onClick={() => openModal("employee", e)}
              className="flex items-start gap-3 rounded-2xl border border-stone-200 bg-white p-4 text-start shadow-sm hover:shadow-md"
            >
              <Avatar name={e.name} />
              <div className="min-w-0 flex-1">
                <p className="truncate text-sm font-medium text-stone-900">{e.name}</p>
                <p className="truncate text-sm text-stone-500">{e.title}</p>
                <div className="mt-2 flex items-center gap-1 text-xs text-stone-400">
                  <Building2 size={12} /> {e.department}
                </div>
                <div className="mt-1 flex items-center gap-1 truncate text-xs text-stone-400">
                  <Mail size={12} /> <span className="truncate">{e.email}</span>
                </div>
              </div>
            </button>
          ))}
        </div>
      )}
    </div>
  );
}

function EmployeeForm({ initial, onSave, onCancel, onDelete }) {
  const { t } = useLang();
  const [form, setForm] = useState(initial || { name: "", title: "", department: "", email: "" });
  const set = (k) => (e) => setForm((f) => ({ ...f, [k]: e.target.value }));
  const canSave = form.name.trim().length > 0;
  return (
    <div className="space-y-4">
      <Field label={t("fullName")}>
        <input className={INPUT} value={form.name} onChange={set("name")} />
      </Field>
      <Field label={t("jobTitle")}>
        <input className={INPUT} value={form.title} onChange={set("title")} />
      </Field>
      <div className="grid grid-cols-2 gap-3">
        <Field label={t("department")}>
          <input className={INPUT} value={form.department} onChange={set("department")} />
        </Field>
        <Field label={t("email")}>
          <input type="email" className={INPUT} value={form.email} onChange={set("email")} />
        </Field>
      </div>
      <div className="flex items-center justify-between pt-2">
        <div>{initial && <button onClick={onDelete} className="text-sm font-medium text-rose-600 hover:text-rose-700">{t("removeEmployee")}</button>}</div>
        <div className="flex gap-2">
          <button onClick={onCancel} className={BTN_SECONDARY}>{t("cancel")}</button>
          <button disabled={!canSave} onClick={() => onSave(form)} className={BTN_PRIMARY}>{initial ? t("save") : t("addEmployee")}</button>
        </div>
      </div>
    </div>
  );
}

/* ---------- Projects ---------- */
function Projects({ projects, openModal, onAddTask, onCycleTask, onDeleteTask }) {
  const { t } = useLang();
  const [selectedId, setSelectedId] = useState(null);
  const selected = projects.find((p) => p.id === selectedId);

  if (selected) {
    return (
      <ProjectBoard
        project={selected}
        onBack={() => setSelectedId(null)}
        onAddTask={onAddTask}
        onCycleTask={onCycleTask}
        onDeleteTask={onDeleteTask}
        onEdit={() => openModal("project", selected)}
      />
    );
  }

  return (
    <div className="mx-auto max-w-6xl px-4 py-6 sm:px-6 sm:py-8">
      <SectionHeader
        title={t("projectsTitle")}
        subtitle={t("projectsSubtitle", { n: projects.length })}
        action={
          <button className={BTN_PRIMARY} onClick={() => openModal("project", null)}>
            <Plus size={16} /> {t("newProject")}
          </button>
        }
      />
      {projects.length === 0 ? (
        <EmptyState icon={ClipboardList} title={t("noProjectsTitle")} hint={t("noProjectsHint")} actionLabel={t("newProject")} onAction={() => openModal("project", null)} />
      ) : (
        <div className="grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-3">
          {projects.map((p) => {
            const done = p.tasks.filter((tk) => tk.status === "done").length;
            const pct = p.tasks.length ? Math.round((done / p.tasks.length) * 100) : 0;
            return (
              <button
                key={p.id}
                onClick={() => setSelectedId(p.id)}
                className="flex flex-col rounded-2xl border border-stone-200 bg-white p-4 text-start shadow-sm hover:shadow-md"
              >
                <p className="font-serif text-base text-stone-900">{p.name}</p>
                <p className="text-sm text-stone-500">{p.client}</p>
                <div className="mt-3 h-1.5 overflow-hidden rounded-full bg-stone-100">
                  <div className="h-full rounded-full bg-emerald-500" style={{ width: `${pct}%` }} />
                </div>
                <p className="mt-2 text-xs text-stone-400">{t("tasksDoneLine", { done, n: p.tasks.length })}</p>
              </button>
            );
          })}
        </div>
      )}
    </div>
  );
}

function ProjectBoard({ project, onBack, onAddTask, onCycleTask, onDeleteTask, onEdit }) {
  const { t, BackIcon } = useLang();
  const [taskTitle, setTaskTitle] = useState("");
  const statusIcon = { todo: Circle, inprogress: Clock, done: Check };

  const submit = (e) => {
    e.preventDefault();
    if (!taskTitle.trim()) return;
    onAddTask(project.id, taskTitle.trim());
    setTaskTitle("");
  };

  return (
    <div className="mx-auto max-w-6xl px-4 py-6 sm:px-6 sm:py-8">
      <button onClick={onBack} className="mb-4 inline-flex items-center gap-1 text-sm font-medium text-stone-500 hover:text-stone-800">
        <BackIcon size={16} /> {t("allProjects")}
      </button>
      <SectionHeader
        title={project.name}
        subtitle={project.client}
        action={
          <button onClick={onEdit} className={BTN_SECONDARY}>
            <Pencil size={15} /> {t("edit")}
          </button>
        }
      />
      <form onSubmit={submit} className="mb-5 flex gap-2">
        <input className={INPUT} value={taskTitle} onChange={(e) => setTaskTitle(e.target.value)} placeholder={t("addTaskPlaceholder")} />
        <button type="submit" className={BTN_PRIMARY}>
          <Plus size={16} /> {t("add")}
        </button>
      </form>
      <div className="grid grid-cols-1 gap-4 sm:grid-cols-3">
        {TASK_COLUMNS.map((col) => {
          const tasks = project.tasks.filter((tk) => tk.status === col.id);
          return (
            <div key={col.id}>
              <div className="mb-2 flex items-center justify-between px-1">
                <span className="text-sm font-semibold text-stone-700">{t(col.labelKey)}</span>
                <span className="text-xs text-stone-400">{tasks.length}</span>
              </div>
              <div className="space-y-2">
                {tasks.map((tk) => {
                  const Icon = statusIcon[tk.status];
                  return (
                    <div key={tk.id} className="flex items-center gap-2 rounded-xl border border-stone-200 bg-white p-3 shadow-sm">
                      <button onClick={() => onCycleTask(project.id, tk.id)} aria-label="cycle status" className="text-stone-400 hover:text-emerald-600">
                        <Icon size={17} />
                      </button>
                      <span className={`flex-1 text-sm ${tk.status === "done" ? "text-stone-400 line-through" : "text-stone-800"}`}>{tk.title}</span>
                      <button onClick={() => onDeleteTask(project.id, tk.id)} aria-label={t("delete")} className="text-stone-300 hover:text-rose-600">
                        <X size={15} />
                      </button>
                    </div>
                  );
                })}
                {tasks.length === 0 && (
                  <div className="rounded-xl border border-dashed border-stone-200 p-3 text-center text-xs text-stone-400">{t("noTasks")}</div>
                )}
              </div>
            </div>
          );
        })}
      </div>
    </div>
  );
}

function ProjectForm({ initial, onSave, onCancel, onDelete }) {
  const { t } = useLang();
  const [form, setForm] = useState(initial ? { name: initial.name, client: initial.client } : { name: "", client: "" });
  const set = (k) => (e) => setForm((f) => ({ ...f, [k]: e.target.value }));
  const canSave = form.name.trim().length > 0;
  return (
    <div className="space-y-4">
      <Field label={t("projectName")}>
        <input className={INPUT} value={form.name} onChange={set("name")} />
      </Field>
      <Field label={t("client")}>
        <input className={INPUT} value={form.client} onChange={set("client")} />
      </Field>
      <div className="flex items-center justify-between pt-2">
        <div>{initial && <button onClick={onDelete} className="text-sm font-medium text-rose-600 hover:text-rose-700">{t("deleteProject")}</button>}</div>
        <div className="flex gap-2">
          <button onClick={onCancel} className={BTN_SECONDARY}>{t("cancel")}</button>
          <button disabled={!canSave} onClick={() => onSave(form)} className={BTN_PRIMARY}>{initial ? t("save") : t("createProject")}</button>
        </div>
      </div>
    </div>
  );
}

/* ---------- Settings ---------- */
function Settings({ company, onSave, account, onLogout }) {
  const { t } = useLang();
  const [form, setForm] = useState(company);
  const [savedFlash, setSavedFlash] = useState(false);
  const set = (k) => (e) => setForm((f) => ({ ...f, [k]: e.target.value }));

  const save = () => {
    onSave(form);
    setSavedFlash(true);
    setTimeout(() => setSavedFlash(false), 1800);
  };

  return (
    <div className="mx-auto max-w-2xl px-4 py-6 sm:px-6 sm:py-8">
      <SectionHeader title={t("settingsTitle")} subtitle={t("settingsSubtitle")} />
      <div className="space-y-4 rounded-2xl border border-stone-200 bg-white p-5">
        <Field label={t("companyName")}>
          <input className={INPUT} value={form.name} onChange={set("name")} />
        </Field>
        <Field label={t("currency")}>
          <select className={INPUT} value={form.currency} onChange={set("currency")}>
            {CURRENCIES.map((c) => (
              <option key={c} value={c}>{c}</option>
            ))}
          </select>
        </Field>
        <div className="flex items-center gap-3 pt-2">
          <button onClick={save} className={BTN_PRIMARY}>{t("save")}</button>
          {savedFlash && <span className="text-sm font-medium text-emerald-600">{t("saved")}</span>}
        </div>
      </div>
      <p className="mt-4 text-xs text-stone-400">{t("dataAutoSaved")}</p>

      {account && (
        <div className="mt-4 flex items-center justify-between rounded-2xl border border-stone-200 bg-white p-5">
          <span className="text-sm text-stone-600">{t("loggedInAs", { username: account.username })}</span>
          <button onClick={onLogout} className={BTN_SECONDARY}>
            <LogOut size={15} /> {t("logout")}
          </button>
        </div>
      )}
    </div>
  );
}

/* ---------- Point of Sale ---------- */
function POS({ products, posOrders, currency, onCompleteSale }) {
  const { t, lang, BackIcon } = useLang();
  const [category, setCategory] = useState(null);
  const [cart, setCart] = useState([]);
  const [cartOpen, setCartOpen] = useState(false);
  const [flash, setFlash] = useState(false);

  const categoryKeys = Array.from(new Set(products.map((p) => p.category || "")));

  const addToCart = (product) => {
    setCart((c) => {
      const idx = c.findIndex((it) => it.productId === product.id);
      if (idx >= 0) {
        const copy = c.slice();
        copy[idx] = { ...copy[idx], qty: copy[idx].qty + 1 };
        return copy;
      }
      return [...c, { productId: product.id, qty: 1 }];
    });
  };
  const changeQty = (productId, delta) => {
    setCart((c) => c.map((it) => (it.productId === productId ? { ...it, qty: it.qty + delta } : it)).filter((it) => it.qty > 0));
  };
  const removeFromCart = (productId) => setCart((c) => c.filter((it) => it.productId !== productId));

  const cartLines = cart
    .map((it) => {
      const p = products.find((pp) => pp.id === it.productId);
      return p ? { ...it, product: p, lineTotal: p.price * it.qty } : null;
    })
    .filter(Boolean);
  const cartTotal = cartLines.reduce((s, l) => s + l.lineTotal, 0);
  const cartCount = cartLines.reduce((s, l) => s + l.qty, 0);

  const completeSale = () => {
    if (cartLines.length === 0) return;
    onCompleteSale(cartLines);
    setCart([]);
    setCartOpen(false);
    setFlash(true);
    setTimeout(() => setFlash(false), 2000);
  };

  const todayStr = new Date().toISOString().slice(0, 10);
  const todaysOrders = posOrders.filter((o) => o.date.slice(0, 10) === todayStr);
  const todaysTotal = todaysOrders.reduce((s, o) => s + o.total, 0);

  if (products.length === 0) {
    return (
      <div className="mx-auto max-w-6xl px-4 py-6 sm:px-6 sm:py-8">
        <SectionHeader title={t("posTitle")} />
        <EmptyState icon={Tag} title={t("noProductsTitle")} hint={t("noProductsPosHint")} />
      </div>
    );
  }

  return (
    <div className="mx-auto max-w-6xl px-4 pb-28 pt-6 sm:px-6 sm:py-8">
      <SectionHeader
        title={t("posTitle")}
        subtitle={todaysOrders.length ? t("todaysSalesLine", { n: todaysOrders.length, total: formatMoney(todaysTotal, currency, lang) }) : t("posSubtitleEmpty")}
      />

      {flash && (
        <div className="mb-4 flex items-center gap-2 rounded-xl border border-emerald-200 bg-emerald-50 px-4 py-2.5 text-sm font-medium text-emerald-700">
          <Check size={16} /> {t("saleCompleted")}
        </div>
      )}

      {category === null ? (
        <div className="grid grid-cols-2 gap-4 sm:grid-cols-3">
          {categoryKeys.map((key) => {
            const count = products.filter((p) => (p.category || "") === key).length;
            return (
              <button
                key={key || "uncategorized"}
                onClick={() => setCategory(key)}
                className="flex flex-col items-center justify-center gap-2 rounded-2xl border border-stone-200 bg-white p-6 text-center shadow-sm transition hover:shadow-md active:scale-95"
              >
                <span className="flex h-12 w-12 items-center justify-center rounded-xl bg-stone-100 text-stone-700">
                  <Tag size={22} />
                </span>
                <span className="font-serif text-base text-stone-900">{categoryName(key, lang)}</span>
                <span className="text-xs text-stone-400">{t("itemsCount", { n: count })}</span>
              </button>
            );
          })}
        </div>
      ) : (
        <div>
          <button onClick={() => setCategory(null)} className="mb-4 inline-flex items-center gap-1 text-sm font-medium text-stone-500 hover:text-stone-800">
            <BackIcon size={16} /> {t("categories")}
          </button>
          <div className="grid grid-cols-2 gap-3 sm:grid-cols-3 lg:grid-cols-4">
            {products
              .filter((p) => (p.category || "") === category)
              .map((p) => {
                const low = Number(p.stock) <= Number(p.reorder);
                return (
                  <button
                    key={p.id}
                    onClick={() => addToCart(p)}
                    className="flex flex-col rounded-2xl border border-stone-200 bg-white p-3 text-start shadow-sm transition hover:shadow-md active:scale-95"
                  >
                    <span className="text-sm font-medium text-stone-900">{productName(p, lang)}</span>
                    <span className="mt-1 font-mono text-sm text-stone-500">{formatMoney(p.price, currency, lang)}</span>
                    {low && <Badge className="mt-2 self-start border-rose-200 bg-rose-50 text-rose-700">{t("low")}</Badge>}
                  </button>
                );
              })}
          </div>
        </div>
      )}

      {cartCount > 0 && !cartOpen && (
        <button
          onClick={() => setCartOpen(true)}
          className="fixed inset-x-0 bottom-0 z-40 flex items-center justify-between bg-stone-900 px-5 py-3.5 text-white shadow-lg sm:mx-auto sm:max-w-md sm:rounded-t-2xl"
        >
          <span className="flex items-center gap-2 text-sm font-medium">
            <ShoppingCart size={16} /> {t("itemsCount", { n: cartCount })}
          </span>
          <span className="font-mono text-base font-semibold">{formatMoney(cartTotal, currency, lang)}</span>
        </button>
      )}

      {cartOpen && (
        <Modal title={t("cart")} onClose={() => setCartOpen(false)}>
          {cartLines.length === 0 ? (
            <p className="py-6 text-center text-sm text-stone-500">{t("emptyCart")}</p>
          ) : (
            <div className="space-y-4">
              <div className="space-y-3">
                {cartLines.map((l) => (
                  <div key={l.productId} className="flex items-center gap-3">
                    <div className="min-w-0 flex-1">
                      <p className="truncate text-sm font-medium text-stone-900">{productName(l.product, lang)}</p>
                      <p className="font-mono text-xs text-stone-500">{formatMoney(l.product.price, currency, lang)}</p>
                    </div>
                    <div className="flex items-center gap-1.5">
                      <button onClick={() => changeQty(l.productId, -1)} className="h-7 w-7 rounded-md border border-stone-200 text-stone-500 hover:bg-stone-100">–</button>
                      <span className="w-6 text-center font-mono text-sm">{l.qty}</span>
                      <button onClick={() => changeQty(l.productId, 1)} className="h-7 w-7 rounded-md border border-stone-200 text-stone-500 hover:bg-stone-100">+</button>
                    </div>
                    <span className="w-20 text-end font-mono text-sm font-medium text-stone-900">{formatMoney(l.lineTotal, currency, lang)}</span>
                    <button onClick={() => removeFromCart(l.productId)} aria-label={t("delete")} className="text-stone-300 hover:text-rose-600">
                      <X size={15} />
                    </button>
                  </div>
                ))}
              </div>
              <div className="flex items-center justify-between border-t border-stone-200 pt-3">
                <span className="text-sm font-medium text-stone-600">{t("total")}</span>
                <span className="font-mono text-lg font-semibold text-stone-900">{formatMoney(cartTotal, currency, lang)}</span>
              </div>
              <button onClick={completeSale} className={`${BTN_PRIMARY} w-full`}>
                <Check size={16} /> {t("completeSale")}
              </button>
            </div>
          )}
        </Modal>
      )}
    </div>
  );
}

/* ---------- App (root) ---------- */
export default function App() {
  const [loading, setLoading] = useState(true);
  const [currentApp, setCurrentApp] = useState(null);
  const [modal, setModal] = useState(null);
  const [lang, setLang] = useState("ar");

  const [contacts, setContacts] = useState([]);
  const [invoices, setInvoices] = useState([]);
  const [products, setProducts] = useState([]);
  const [employees, setEmployees] = useState([]);
  const [projects, setProjects] = useState([]);
  const [posOrders, setPosOrders] = useState([]);
  const [company, setCompany] = useState(seedCompany);
  const [account, setAccount] = useState(null);
  const [isAuthed, setIsAuthed] = useState(false);
  const [authError, setAuthError] = useState("");
  const [printInvoice, setPrintInvoice] = useState(null);

  useEffect(() => {
    let cancelled = false;
    (async () => {
      const [c, i, p, e, pr, po, co, lg, acc, sess] = await Promise.all([
        loadKey(KEYS.contacts, seedContacts),
        loadKey(KEYS.invoices, seedInvoices),
        loadKey(KEYS.products, seedProducts),
        loadKey(KEYS.employees, seedEmployees),
        loadKey(KEYS.projects, seedProjects),
        loadKey(KEYS.posOrders, []),
        loadKey(KEYS.company, seedCompany),
        loadKey(KEYS.lang, "ar"),
        loadKey(KEYS.auth, null),
        loadKey(KEYS.session, false),
      ]);
      if (cancelled) return;
      setContacts(c); setInvoices(i); setProducts(p); setEmployees(e); setProjects(pr); setPosOrders(po); setCompany(co); setLang(lg);
      setAccount(acc); setIsAuthed(Boolean(acc) && Boolean(sess));
      setLoading(false);
    })();
    return () => { cancelled = true; };
  }, []);

  const dir = lang === "ar" ? "rtl" : "ltr";
  const t = makeT(lang);
  const BackIcon = dir === "rtl" ? ChevronRight : ChevronLeft;
  const ForwardIcon = dir === "rtl" ? ArrowLeft : ArrowRight;
  const toggleLang = () => {
    const next = lang === "en" ? "ar" : "en";
    setLang(next);
    persist(KEYS.lang, next);
  };
  const langCtx = { lang, dir, t, toggleLang, BackIcon, ForwardIcon };

  const openModal = (type, data) => setModal({ type, data });
  const closeModal = () => setModal(null);
  const confirmAndDelete = (label, action) => {
    setModal({ type: "confirm", label, onConfirm: () => { action(); setModal(null); } });
  };

  /* contacts */
  const saveContact = (form) => {
    const isNew = !modal.data;
    const updated = isNew ? [...contacts, { ...form, id: genId("c") }] : contacts.map((c) => (c.id === modal.data.id ? { ...c, ...form } : c));
    setContacts(updated); persist(KEYS.contacts, updated); closeModal();
  };
  const deleteContact = (id) => {
    const updated = contacts.filter((c) => c.id !== id);
    setContacts(updated); persist(KEYS.contacts, updated);
  };

  /* products */
  const saveProduct = (form) => {
    const isNew = !modal.data;
    const updated = isNew ? [...products, { ...form, id: genId("p") }] : products.map((p) => (p.id === modal.data.id ? { ...p, ...form } : p));
    setProducts(updated); persist(KEYS.products, updated); closeModal();
  };
  const deleteProduct = (id) => {
    const updated = products.filter((p) => p.id !== id);
    setProducts(updated); persist(KEYS.products, updated);
  };
  const adjustStock = (id, delta) => {
    const updated = products.map((p) => (p.id === id ? { ...p, stock: Math.max(0, Number(p.stock) + delta) } : p));
    setProducts(updated); persist(KEYS.products, updated);
  };

  /* employees */
  const saveEmployee = (form) => {
    const isNew = !modal.data;
    const updated = isNew ? [...employees, { ...form, id: genId("e") }] : employees.map((e) => (e.id === modal.data.id ? { ...e, ...form } : e));
    setEmployees(updated); persist(KEYS.employees, updated); closeModal();
  };
  const deleteEmployee = (id) => {
    const updated = employees.filter((e) => e.id !== id);
    setEmployees(updated); persist(KEYS.employees, updated);
  };

  /* projects + tasks */
  const saveProject = (form) => {
    const isNew = !modal.data;
    const updated = isNew ? [...projects, { ...form, id: genId("pr"), tasks: [] }] : projects.map((p) => (p.id === modal.data.id ? { ...p, ...form } : p));
    setProjects(updated); persist(KEYS.projects, updated); closeModal();
  };
  const deleteProject = (id) => {
    const updated = projects.filter((p) => p.id !== id);
    setProjects(updated); persist(KEYS.projects, updated);
  };
  const addTask = (projectId, title) => {
    const updated = projects.map((p) => (p.id !== projectId ? p : { ...p, tasks: [...p.tasks, { id: genId("t"), title, status: "todo" }] }));
    setProjects(updated); persist(KEYS.projects, updated);
  };
  const cycleTask = (projectId, taskId) => {
    const order = ["todo", "inprogress", "done"];
    const updated = projects.map((p) =>
      p.id !== projectId ? p : { ...p, tasks: p.tasks.map((tk) => (tk.id !== taskId ? tk : { ...tk, status: order[(order.indexOf(tk.status) + 1) % order.length] })) }
    );
    setProjects(updated); persist(KEYS.projects, updated);
  };
  const deleteTask = (projectId, taskId) => {
    const updated = projects.map((p) => (p.id !== projectId ? p : { ...p, tasks: p.tasks.filter((tk) => tk.id !== taskId) }));
    setProjects(updated); persist(KEYS.projects, updated);
  };

  /* invoices */
  const nextInvoiceNumber = `INV-${String(invoices.length + 1).padStart(4, "0")}`;
  const saveInvoice = (form) => {
    const isNew = !modal.data;
    const updated = isNew ? [...invoices, { ...form, id: genId("inv") }] : invoices.map((i) => (i.id === modal.data.id ? { ...i, ...form } : i));
    setInvoices(updated); persist(KEYS.invoices, updated); closeModal();
  };
  const deleteInvoice = (id) => {
    const updated = invoices.filter((i) => i.id !== id);
    setInvoices(updated); persist(KEYS.invoices, updated);
  };
  const setInvoiceStatus = (id, status) => {
    const updated = invoices.map((i) => (i.id === id ? { ...i, status } : i));
    setInvoices(updated); persist(KEYS.invoices, updated);
  };

  /* point of sale */
  const completePosSale = (cartLines) => {
    const order = {
      id: genId("pos"),
      date: new Date().toISOString(),
      items: cartLines.map((l) => ({ productId: l.product.id, name: l.product.name, qty: l.qty, price: l.product.price })),
      total: cartLines.reduce((s, l) => s + l.lineTotal, 0),
    };
    const updatedOrders = [...posOrders, order];
    setPosOrders(updatedOrders);
    persist(KEYS.posOrders, updatedOrders);

    const updatedProducts = products.map((p) => {
      const line = cartLines.find((l) => l.product.id === p.id);
      return line ? { ...p, stock: Math.max(0, Number(p.stock) - line.qty) } : p;
    });
    setProducts(updatedProducts);
    persist(KEYS.products, updatedProducts);
  };

  /* company */
  const saveCompany = (form) => { setCompany(form); persist(KEYS.company, form); };

  /* auth */
  const createAccount = async (username, password) => {
    const passwordHash = await hashPassword(password);
    const acc = { username, passwordHash };
    setAccount(acc);
    persist(KEYS.auth, acc);
    setIsAuthed(true);
    persist(KEYS.session, true);
    setAuthError("");
  };
  const login = async (username, password) => {
    const hash = await hashPassword(password);
    if (account && username === account.username && hash === account.passwordHash) {
      setIsAuthed(true);
      persist(KEYS.session, true);
      setAuthError("");
    } else {
      setAuthError(t("loginError"));
    }
  };
  const logout = () => {
    setIsAuthed(false);
    persist(KEYS.session, false);
  };
  const resetEverything = async () => {
    for (const k of Object.values(KEYS)) {
      try { await window.storage.delete(k); } catch (err) { /* key may not exist */ }
    }
    setAccount(null);
    setIsAuthed(false);
    setAuthError("");
    setContacts(seedContacts); setInvoices(seedInvoices); setProducts(seedProducts);
    setEmployees(seedEmployees); setProjects(seedProjects); setPosOrders([]); setCompany(seedCompany);
  };

  if (loading) {
    return (
      <div className="flex min-h-screen items-center justify-center" style={{ backgroundColor: BRAND.paper }} dir={dir}>
        <div className="flex items-center gap-2 text-stone-500">
          <Loader2 size={18} className="animate-spin" />
          <span className="font-serif text-sm">{t("loading")}</span>
        </div>
      </div>
    );
  }

  if (!account) {
    return (
      <LangContext.Provider value={langCtx}>
        <AuthGate mode="create" onCreateAccount={createAccount} />
      </LangContext.Provider>
    );
  }
  if (!isAuthed) {
    return (
      <LangContext.Provider value={langCtx}>
        <AuthGate mode="login" onLogin={login} onForgotReset={resetEverything} error={authError} />
      </LangContext.Provider>
    );
  }

  return (
    <LangContext.Provider value={langCtx}>
      <div className="min-h-screen" style={{ backgroundColor: BRAND.paper }} dir={dir}>
        <TopBar company={company} currentApp={currentApp} onNavigate={setCurrentApp} />

        {currentApp === null && (
          <Home company={company} contacts={contacts} invoices={invoices} products={products} projects={projects} posOrders={posOrders} onNavigate={setCurrentApp} />
        )}
        {currentApp === "crm" && <CRM contacts={contacts} currency={company.currency} openModal={openModal} />}
        {currentApp === "sales" && <Sales invoices={invoices} currency={company.currency} openModal={openModal} onSetStatus={setInvoiceStatus} onPrint={setPrintInvoice} />}
        {currentApp === "inventory" && <Inventory products={products} currency={company.currency} openModal={openModal} onAdjustStock={adjustStock} />}
        {currentApp === "hr" && <HR employees={employees} openModal={openModal} />}
        {currentApp === "projects" && (
          <Projects projects={projects} openModal={openModal} onAddTask={addTask} onCycleTask={cycleTask} onDeleteTask={deleteTask} />
        )}
        {currentApp === "pos" && <POS products={products} posOrders={posOrders} currency={company.currency} onCompleteSale={completePosSale} />}
        {currentApp === "settings" && <Settings company={company} onSave={saveCompany} account={account} onLogout={logout} />}

        {modal && modal.type === "contact" && (
          <Modal title={modal.data ? t("editLeadTitle") : t("newLeadTitle")} onClose={closeModal}>
            <ContactForm
              initial={modal.data}
              onSave={saveContact}
              onCancel={closeModal}
              onDelete={() => confirmAndDelete(t("confirmDeleteLead", { name: modal.data.name }), () => deleteContact(modal.data.id))}
            />
          </Modal>
        )}
        {modal && modal.type === "product" && (
          <Modal title={modal.data ? t("editProductTitle") : t("newProductTitle")} onClose={closeModal}>
            <ProductForm
              initial={modal.data}
              onSave={saveProduct}
              onCancel={closeModal}
              onDelete={() => confirmAndDelete(t("confirmDeleteProduct", { name: modal.data.name }), () => deleteProduct(modal.data.id))}
            />
          </Modal>
        )}
        {modal && modal.type === "employee" && (
          <Modal title={modal.data ? t("editEmployeeTitle") : t("newEmployeeTitle")} onClose={closeModal}>
            <EmployeeForm
              initial={modal.data}
              onSave={saveEmployee}
              onCancel={closeModal}
              onDelete={() => confirmAndDelete(t("confirmRemoveEmployee", { name: modal.data.name }), () => deleteEmployee(modal.data.id))}
            />
          </Modal>
        )}
        {modal && modal.type === "project" && (
          <Modal title={modal.data ? t("editProjectTitle") : t("newProjectTitle")} onClose={closeModal}>
            <ProjectForm
              initial={modal.data}
              onSave={saveProject}
              onCancel={closeModal}
              onDelete={() => confirmAndDelete(t("confirmDeleteProject", { name: modal.data.name }), () => deleteProject(modal.data.id))}
            />
          </Modal>
        )}
        {modal && modal.type === "invoice" && (
          <Modal title={modal.data ? t("editInvoiceTitle") : t("newInvoiceTitle")} onClose={closeModal} wide>
            <InvoiceForm
              initial={modal.data}
              contacts={contacts}
              products={products}
              currency={company.currency}
              nextNumber={nextInvoiceNumber}
              onSave={saveInvoice}
              onCancel={closeModal}
              onDelete={() => confirmAndDelete(t("confirmDeleteInvoice", { number: modal.data.number }), () => deleteInvoice(modal.data.id))}
            />
          </Modal>
        )}
        {modal && modal.type === "confirm" && (
          <ConfirmDialog label={modal.label} onConfirm={modal.onConfirm} onCancel={closeModal} />
        )}
        {printInvoice && <InvoicePrintView invoice={printInvoice} company={company} onClose={() => setPrintInvoice(null)} />}
      </div>
    </LangContext.Provider>
  );
}

/* ---------- invoice print / PDF view ---------- */
function InvoicePrintView({ invoice, company, onClose }) {
  const { t, lang } = useLang();
  return (
    <div className="fixed inset-0 z-50 overflow-y-auto bg-white">
      <style>{`
        @media print {
          body * { visibility: hidden; }
          #ods-print-area, #ods-print-area * { visibility: visible; }
          #ods-print-area { position: absolute; inset: 0; margin: 0; max-width: 100%; }
          .ods-no-print { display: none !important; }
        }
      `}</style>
      <div className="ods-no-print sticky top-0 flex items-center justify-between border-b border-stone-200 bg-white px-4 py-3 sm:px-6">
        <span className="font-serif text-sm text-stone-500">{t("printPreview")}</span>
        <div className="flex gap-2">
          <button onClick={() => window.print()} className={BTN_PRIMARY}>
            <Printer size={15} /> {t("printPdf")}
          </button>
          <button onClick={onClose} className={BTN_SECONDARY}>{t("close")}</button>
        </div>
      </div>

      <div id="ods-print-area" className="mx-auto max-w-2xl px-6 py-10">
        <div className="mb-8 flex items-start justify-between">
          <div>
            <span className="flex h-10 w-10 items-center justify-center rounded-lg font-serif text-base font-bold text-stone-900" style={{ backgroundColor: BRAND.brass }}>O</span>
            <p className="mt-2 font-serif text-lg text-stone-900">{company.name}</p>
          </div>
          <div className="text-end">
            <p className="font-serif text-2xl text-stone-900">{t("invoiceWord")}</p>
            <p className="font-mono text-sm text-stone-500">{invoice.number}</p>
          </div>
        </div>

        <div className="mb-6 grid grid-cols-2 gap-4 text-sm">
          <div>
            <p className="text-xs uppercase tracking-wide text-stone-400">{t("customer")}</p>
            <p className="text-stone-900">{invoice.customer}</p>
          </div>
          <div className="text-end">
            <p className="text-xs uppercase tracking-wide text-stone-400">{t("colDate")}</p>
            <p className="text-stone-900">{formatDate(invoice.date, lang)}</p>
            <p className="mt-1 text-xs uppercase tracking-wide text-stone-400">{t("dueDate")}</p>
            <p className="text-stone-900">{formatDate(invoice.dueDate, lang)}</p>
          </div>
        </div>

        <table className="w-full text-sm">
          <thead>
            <tr className="border-b-2 border-stone-900 text-xs uppercase tracking-wide text-stone-500">
              <th className="py-2 text-start font-medium">{t("itemNamePlaceholder")}</th>
              <th className="py-2 text-center font-medium">{t("qty")}</th>
              <th className="py-2 text-end font-medium">{t("price")}</th>
              <th className="py-2 text-end font-medium">{t("total")}</th>
            </tr>
          </thead>
          <tbody>
            {invoice.items.map((it) => (
              <tr key={it.id} className="border-b border-stone-100">
                <td className="py-2 text-stone-900">{it.name}</td>
                <td className="py-2 text-center font-mono text-stone-600">{it.qty}</td>
                <td className="py-2 text-end font-mono text-stone-600">{formatMoney(it.price, company.currency, lang)}</td>
                <td className="py-2 text-end font-mono text-stone-900">{formatMoney(it.qty * it.price, company.currency, lang)}</td>
              </tr>
            ))}
          </tbody>
        </table>

        <div className="mt-4 flex justify-end">
          <div className="w-48">
            <div className="flex items-center justify-between border-t-2 border-stone-900 pt-2">
              <span className="font-serif text-base text-stone-900">{t("total")}</span>
              <span className="font-mono text-lg font-semibold text-stone-900">{formatMoney(invoiceTotal(invoice), company.currency, lang)}</span>
            </div>
          </div>
        </div>

        <div className="mt-10">
          <Badge className={STATUS_STYLES[invoice.status]}>{t(STATUS_LABEL_KEY[invoice.status])}</Badge>
        </div>
      </div>
    </div>
  );
}

/* ---------- login / account gate ---------- */
function AuthGate({ mode, onCreateAccount, onLogin, onForgotReset, error }) {
  const { t, dir } = useLang();
  const [username, setUsername] = useState("");
  const [password, setPassword] = useState("");
  const [confirm, setConfirm] = useState("");
  const [showReset, setShowReset] = useState(false);
  const isCreate = mode === "create";

  const submit = (e) => {
    e.preventDefault();
    if (isCreate) {
      if (!username.trim() || password.length < 4 || password !== confirm) return;
      onCreateAccount(username.trim(), password);
    } else {
      if (!username.trim() || !password) return;
      onLogin(username.trim(), password);
    }
  };

  return (
    <div className="flex min-h-screen items-center justify-center px-4" style={{ backgroundColor: BRAND.paper }} dir={dir}>
      <div className="w-full max-w-sm rounded-2xl border border-stone-200 bg-white p-6 shadow-sm">
        <div className="mb-6 flex flex-col items-center text-center">
          <span className="flex h-12 w-12 items-center justify-center rounded-xl font-serif text-lg font-bold text-stone-900" style={{ backgroundColor: BRAND.brass }}>O</span>
          <p className="mt-3 font-serif text-xl text-stone-900">ODS</p>
          <p className="text-xs uppercase tracking-wider text-stone-400">{t("tagline")}</p>
        </div>
        <h2 className="mb-4 text-center font-serif text-lg text-stone-900">{isCreate ? t("createAccountTitle") : t("loginTitle")}</h2>
        <form onSubmit={submit} className="space-y-3">
          <Field label={t("username")}>
            <input className={INPUT} value={username} onChange={(e) => setUsername(e.target.value)} autoFocus />
          </Field>
          <Field label={t("password")}>
            <input type="password" className={INPUT} value={password} onChange={(e) => setPassword(e.target.value)} />
          </Field>
          {isCreate && (
            <Field label={t("confirmPassword")}>
              <input type="password" className={INPUT} value={confirm} onChange={(e) => setConfirm(e.target.value)} />
            </Field>
          )}
          {isCreate && password.length > 0 && password.length < 4 && <p className="text-xs text-stone-400">{t("passwordHint")}</p>}
          {isCreate && confirm.length > 0 && password !== confirm && <p className="text-xs text-rose-500">{t("passwordMismatch")}</p>}
          {error && <p className="text-sm text-rose-600">{error}</p>}
          <button type="submit" className={`${BTN_PRIMARY} w-full`}>{isCreate ? t("createAccount") : t("login")}</button>
        </form>

        {!isCreate && !showReset && (
          <button onClick={() => setShowReset(true)} className="mt-4 w-full text-center text-xs text-stone-400 hover:text-stone-600">
            {t("forgotPassword")}
          </button>
        )}
        {showReset && (
          <div className="mt-4 rounded-xl border border-rose-200 bg-rose-50 p-3 text-center">
            <p className="mb-2 text-xs text-rose-700">{t("resetWarning")}</p>
            <div className="flex justify-center gap-2">
              <button onClick={() => setShowReset(false)} className={BTN_SECONDARY}>{t("cancel")}</button>
              <button onClick={onForgotReset} className={BTN_DANGER}>{t("resetConfirm")}</button>
            </div>
          </div>
        )}
      </div>
    </div>
  );
}
