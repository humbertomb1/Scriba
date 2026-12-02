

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

## O que fica para a Parte 2

| Tela | Status |
|------|--------|
| Histórico (seção 4.3) | 🔲 Próxima parte |
| Exportar (seção 4.4) | 🔲 Próxima parte |
| Perfis (seção 4.5) | 🔲 Próxima parte |
| PDF Builder (seção 6) | 🔲 Próxima parte |
| DatePicker nativo (MaterialDatePicker) | 🔲 (campo é read-only por ora) |

---

## Como abrir no Android Studio

1. Abrir a pasta `scriba_android/` como projeto
2. Aguardar sync do Gradle
3. `Run 'app'` em um device/emulador com API 26+

> **Nota:** o campo de data na tela Registrar está como read-only por enquanto.
> Na Parte 2 será conectado ao `MaterialDatePicker` via `FragmentManager`.
