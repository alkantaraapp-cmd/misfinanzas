# 💰 MisFinanzas RD

> Control financiero personal con presupuesto quincenal y seguimiento de tarjetas de crédito — conectado a Google Sheets.

🔗 **App en vivo:** [alkantaraapp-cmd.github.io/misfinanzas](https://alkantaraapp-cmd.github.io/misfinanzas)

---

## ✨ Funciones

- 🔐 **Login con PIN** — acceso personal guardado en el navegador
- 📅 **Presupuesto quincenal** — Q15 y Q30 con categorías personalizadas
- 💳 **Control de tarjetas** — límite automático al 50% por tarjeta
  - Tarjeta QIK → límite: RD$22,500
  - Banreservas 4100 → límite: RD$22,000
  - Banreservas 5101 → límite: RD$5,000
- 📊 **Dashboard en tiempo real** — balance, gastos y disponible por tarjeta
- 🔄 **Sync con Google Sheets** — lee y escribe directo en tu hoja
- 📱 **Instalable como app** — funciona en móvil y desktop (PWA)
- 🌐 **Offline** — funciona sin internet con datos locales

---

## 🚀 Uso

### Online
Abre directamente: **https://alkantaraapp-cmd.github.io/misfinanzas**

### En tu teléfono
1. Abre la URL en Chrome
2. Menú (3 puntos) → **Añadir a pantalla de inicio**
3. Se instala como app nativa

---

## ⚙️ Conectar con Google Sheets

1. Ve a [console.cloud.google.com](https://console.cloud.google.com) → crea un proyecto
2. Activa **Google Sheets API**
3. Credenciales → **Crear API Key**
4. En la app → pestaña **Config** → pega tu API Key
5. Tu Google Sheet ID: `1YxsAehQGp6En8FFg7NG1i8UqR3lZR0Hy`

### Hojas del sistema
| Hoja | Uso |
|------|-----|
| 📅 Presupuesto Q15 | Gastos quincena 15 |
| 📅 Presupuesto Q30 | Gastos quincena 30 |
| 💳 Tarjetas | Consumo diario por tarjeta |
| 📊 Resumen Mensual | Balance automático |

---

## 📁 Archivos

```
misfinanzas/
├── index.html     # App principal
├── manifest.json  # Config PWA (instalable)
├── sw.js          # Service Worker (offline)
└── README.md      # Este archivo
```

---

*Construido con HTML, CSS y JavaScript puro · Sin dependencias externas*
