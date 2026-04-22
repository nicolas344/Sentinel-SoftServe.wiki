# 4. Finanzas

## 4.1 Presupuesto Pre-Operación

Presupuesto global para el desarrollo del MVP de Sentinel, considerando los recursos necesarios para llevar el producto al mercado.

| RUBROS | UNIDAD | COSTO UNITARIO | CANTIDAD | SUBTOTAL |
|---|---|---|---|---|
| **PERSONAL — Scrum Master / Dev** | hora | $18,000 | 180 h | $3,240,000 |
| **PERSONAL — Arquitecto / Dev** | hora | $18,000 | 160 h | $2,880,000 |
| **PERSONAL — Desarrollador Backend** | hora | $18,000 | 150 h | $2,700,000 |
| **PERSONAL — Desarrollador Frontend** | hora | $18,000 | 140 h | $2,520,000 |
| **PERSONAL — Diseñador UX/UI** | hora | $18,000 | 100 h | $1,800,000 |
| **PERSONAL — QA / Tester** | hora | $18,000 | 100 h | $1,800,000 |
| **LICENCIAS — OpenAI API** (gpt-4o-mini, desarrollo) | mes | $60,000 | 3 | $180,000 |
| **LICENCIAS — Claude Code Pro** (3 desarrolladores) | mes/usuario | $80,000 | 9 | $720,000 |
| **LICENCIAS — Supabase Free Tier** | mes | $0 | 3 | $0 |
| **LICENCIAS — GitHub Free** | mes | $0 | 3 | $0 |
| **REGISTRO PROP. INTELECTUAL** (DNDA — gratuito) | registro | $0 | 1 | $0 |
| **PUBLICIDAD** | — | — | — | $0 |
| **TOTAL** | | | | **$15,840,000 COP** |

> **Nota:** El registro de software ante la Dirección Nacional de Derechos de Autor (DNDA) es gratuito en Colombia y tiene una duración de 15 días hábiles. Los equipos de cómputo no se incluyen ya que son propiedad del equipo de desarrollo.

---

## 4.2 Presupuesto de Operación

Una vez desarrollado el MVP, los siguientes costos corresponden a la distribución, venta y mantenimiento del producto en producción.

### Costos Fijos

Costos que se mantienen independientes del número de clientes, estimados mensualmente.

| Rubro | Valor mensual |
|---|---|
| Supabase Pro (DB + Auth + Realtime) | $100,000 COP |
| VPS / Servidor cloud (backend + LangFuse + ChromaDB) | $200,000 COP |
| Dominio web | $8,300 COP (~$100,000/año) |
| GitHub Free (CI/CD incluido) | $0 |
| **Total Fijos** | **$308,300 COP/mes** |

### Costos Variables

Costos asociados al uso del sistema por parte de los clientes.

| Rubro | Valor por unidad |
|---|---|
| OpenAI API por incidente procesado (~5 llamadas LLM × 800 tokens) | ~$12 COP / incidente |
| Almacenamiento Supabase por incidente (logs, ~5 KB) | < $1 COP / incidente |
| Compute adicional por agente activo (estimado 100 incidentes/día) | ~$50,000 COP / mes |
