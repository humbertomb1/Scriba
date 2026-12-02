

#### ✅ Dashboard (seção 4.1)
- Header com logo + chip de perfil ativo
- Banner da quinzena com progress bar
- Stat cards (trabalhados / folgas / sem rota)
- Card de total acumulado + média/dia
- 3 botões de atalho rápido
- Lista dos últimos 4 registros
- 3 estados vazios (sem perfil / sem quinzena / sem registros)
- `DashboardViewModel` com Flow reativo

#### ✅ Registrar (seção 4.2)
- Toggle tipo do dia (Trabalho / Folga / Sem rota) — Material 3
- Header com banner de quinzena ativa / alerta de sem quinzena
- **Modo Trabalho:**
  - Seletor de turno com chips e preço/rota
  - Toggle feriado/domingo (condicional ao profile.holidayConfig.enabled)
  - Stepper de quantidade de rotas (1–9) + campos de código por rota
  - Toggle login alternativo + campo
  - Lista dinâmica de adicionais (tipo + valor)
  - Campo de observações multilinha
  - Cálculo em tempo real
  - Diálogo de confirmação para data fora da quinzena
  - Botão "Registrar Dia de Trabalho"
- **Modo Folga:** obs + botão azul/roxo
- **Modo Sem rota:** motivo + botão laranja
- Todas as validações da seção 3.4
- `RegisterViewModel` com submit separado para cada tipo

### Navegação
- `MainActivity.kt` com `ScribaNavigation()`
- `NavigationBar` com 5 abas (ícones Material Icons)
- Telas 3–5 com placeholder "em breve" (Parte 2)

---
