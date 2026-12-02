# ahmedtarek1.github.io
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Ahmed | 3D Recomp &amp; Performance Portal</title>

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Chart.js for Macro Breakdown Donut -->
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

  <!-- Three.js for Mouse-Reactive 3D Background Sculpture -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>

  <!-- Google Fonts: Plus Jakarta Sans -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <style>
    :root {
      --bg-base: #f8fafc;
      --bg-secondary: #f1f5f9;
      --accent-sky: #0284c7;
      --text-main: #0f172a;
      --text-muted: #475569;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: 'Plus Jakarta Sans', -apple-system, BlinkMacSystemFont, sans-serif;
      background-color: var(--bg-base);
      color: var(--text-main);
      overflow-x: hidden;
    }

    /* Full-screen non-blocking 3D canvas behind UI */
    #bg-3d-canvas {
      position: fixed;
      inset: 0;
      width: 100vw;
      height: 100vh;
      z-index: 0;
      pointer-events: none;
    }

    /* Side-flanking 3D sculpture canvases on desktop */
    .side-3d-canvas {
      position: fixed;
      top: 50%;
      transform: translateY(-50%);
      width: 148px;
      height: 440px;
      z-index: 1;
      pointer-events: none;
    }

    #left-3d-canvas {
      left: 8px;
    }

    #right-3d-canvas {
      right: 8px;
    }

    /* Refined light frosted card surface */
    .surface-card {
      background: rgba(255, 255, 255, 0.86);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      border: 1px solid rgba(15, 23, 42, 0.08);
      box-shadow:
        0 10px 28px -12px rgba(15, 23, 42, 0.10),
        0 2px 6px rgba(2, 132, 199, 0.05);
      transition: transform 0.24s cubic-bezier(0.22, 1, 0.36, 1),
                  box-shadow 0.24s cubic-bezier(0.22, 1, 0.36, 1),
                  border-color 0.24s ease;
    }

    .surface-card:hover {
      transform: translateY(-3px);
      border-color: rgba(2, 132, 199, 0.28);
      box-shadow:
        0 18px 36px -14px rgba(15, 23, 42, 0.14),
        0 6px 14px rgba(2, 132, 199, 0.10);
    }

    /* Custom subtle scrollbars */
    ::-webkit-scrollbar {
      width: 8px;
      height: 8px;
    }
    ::-webkit-scrollbar-track {
      background: #f1f5f9;
    }
    ::-webkit-scrollbar-thumb {
      background: #cbd5e1;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #0284c7;
    }
  </style>
</head>
<body class="min-h-screen relative selection:bg-sky-600 selection:text-white">

  <!-- Soft Ambient Light Gradient Accents -->
  <div class="fixed inset-0 pointer-events-none z-0 overflow-hidden" aria-hidden="true">
    <div class="absolute -top-32 -left-28 w-96 h-96 bg-sky-200/45 rounded-full blur-3xl"></div>
    <div class="absolute top-1/3 -right-28 w-96 h-96 bg-blue-200/35 rounded-full blur-3xl"></div>
    <div class="absolute -bottom-32 left-1/3 w-[28rem] h-[28rem] bg-slate-200/60 rounded-full blur-3xl"></div>
  </div>

  <!-- Mouse-Reactive Three.js 3D Background Canvas -->
  <canvas id="bg-3d-canvas" aria-hidden="true"></canvas>

  <!-- Left & Right Side-Flanking 3D Sculptures (Scroll & Pointer Reactive) -->
  <canvas id="left-3d-canvas" class="side-3d-canvas hidden xl:block" aria-hidden="true"></canvas>
  <canvas id="right-3d-canvas" class="side-3d-canvas hidden xl:block" aria-hidden="true"></canvas>

  <!-- Toast Notification Banner (Replaces alert/confirm cleanly) -->
  <div
    id="toast-banner"
    role="status"
    aria-live="polite"
    class="hidden fixed bottom-5 right-5 z-50 max-w-sm rounded-2xl bg-slate-900 text-white px-4 py-3 text-xs sm:text-sm font-semibold shadow-xl border border-slate-700/80 flex items-center gap-2.5"
  >
    <span class="w-2 h-2 rounded-full bg-sky-400 shrink-0"></span>
    <span id="toast-message">Updated successfully.</span>
  </div>

  <!-- ================= TOP HEADER CONTROL BAR (ALL EDITING ACTIONS CENTRALIZED HERE) ================= -->
  <header class="sticky top-0 z-30 bg-white/85 backdrop-blur-md border-b border-slate-200/80">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-3 flex flex-wrap items-center justify-between gap-3">
      <!-- Brand / Athlete Identity -->
      <div class="flex items-center gap-3 min-w-0">
        <div class="w-9 h-9 rounded-xl bg-sky-600 text-white font-extrabold text-sm flex items-center justify-center shadow-sm shrink-0">
          <span id="header-avatar-initials">AH</span>
        </div>
        <div class="truncate">
          <p class="text-sm font-extrabold text-slate-900 truncate">
            <span id="header-athlete-name">Ahmed</span>
            <span class="text-sky-600 font-bold">• Recomp Lab</span>
          </p>
          <p class="text-[11px] font-medium text-slate-500 truncate">
            <span id="header-kcal-badge">2300 kcal</span> • <span id="header-protein-badge">211g protein</span> • PPLPA 5-Day
          </p>
        </div>
      </div>

      <!-- Centralized Editing Controls -->
      <nav aria-label="Customization Controls" class="flex flex-wrap items-center gap-2">
        <button
          type="button"
          onclick="openModal('profile-modal')"
          class="px-3.5 py-2 rounded-xl bg-slate-100 hover:bg-slate-200/90 text-slate-800 border border-slate-200 text-xs font-bold transition flex items-center gap-1.5"
        >
          <span>Profile</span>
        </button>

        <button
          type="button"
          onclick="openModal('macro-modal')"
          class="px-3.5 py-2 rounded-xl bg-slate-100 hover:bg-slate-200/90 text-slate-800 border border-slate-200 text-xs font-bold transition flex items-center gap-1.5"
        >
          <span>Macros &amp; 4-Wk Cut</span>
        </button>

        <button
          type="button"
          onclick="openModal('food-modal')"
          class="px-3.5 py-2 rounded-xl bg-sky-600 hover:bg-sky-700 text-white text-xs font-bold shadow-sm transition flex items-center gap-1.5"
        >
          <span>Edit / Add Food</span>
        </button>

        <button
          type="button"
          onclick="openModal('workout-modal')"
          class="px-3.5 py-2 rounded-xl bg-slate-900 hover:bg-slate-800 text-white text-xs font-bold shadow-sm transition flex items-center gap-1.5"
        >
          <span>Edit Workout</span>
        </button>

        <button
          type="button"
          onclick="openModal('share-modal')"
          class="px-3.5 py-2 rounded-xl bg-sky-50 hover:bg-sky-100 text-sky-800 border border-sky-200 text-xs font-bold transition flex items-center gap-1.5"
        >
          <span>Share &amp; Access</span>
        </button>
      </nav>
    </div>
  </header>

  <!-- ================= MAIN CONTENT CONTAINER ================= -->
  <main class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8 sm:py-10 space-y-12">

    <!-- Hero Summary Card -->
    <section class="surface-card rounded-3xl p-6 sm:p-10">
      <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-8">
        <div class="space-y-3 max-w-2xl">
          <div class="inline-flex items-center gap-2 px-3.5 py-1 rounded-full bg-sky-500/10 border border-sky-500/20 text-sky-700 text-xs font-bold uppercase tracking-wider">
            <span class="w-2 h-2 rounded-full bg-sky-600"></span>
            Body Recomposition Protocol
          </div>
          <h1 class="text-3xl sm:text-5xl font-extrabold tracking-tight text-slate-900 leading-tight">
            <span id="hero-athlete-name">Ahmed</span>
            <span class="text-sky-600">Performance</span>
          </h1>
          <p class="text-slate-600 text-sm sm:text-base leading-relaxed">
            Precision nutrition, adaptive 4-week calorie adjustments, and a high-effort 5-day PPLPA split paired with daily conditioning and recovery.
          </p>
        </div>

        <!-- Clean Vitals Readout Grid -->
        <div class="grid grid-cols-2 sm:grid-cols-4 lg:grid-cols-2 xl:grid-cols-4 gap-3 shrink-0">
          <div class="rounded-2xl bg-slate-100/90 border border-slate-200/80 px-4 py-3 text-center">
            <span class="block text-[11px] font-semibold uppercase tracking-wide text-slate-500">Age</span>
            <span id="stat-age" class="text-xl font-extrabold text-slate-900">25</span>
            <span class="text-xs font-medium text-slate-500">yrs</span>
          </div>
          <div class="rounded-2xl bg-slate-100/90 border border-slate-200/80 px-4 py-3 text-center">
            <span class="block text-[11px] font-semibold uppercase tracking-wide text-slate-500">Weight</span>
            <span id="stat-weight" class="text-xl font-extrabold text-sky-700">96</span>
            <span class="text-xs font-medium text-slate-500">kg</span>
          </div>
          <div class="rounded-2xl bg-slate-100/90 border border-slate-200/80 px-4 py-3 text-center">
            <span class="block text-[11px] font-semibold uppercase tracking-wide text-slate-500">Height</span>
            <span id="stat-height" class="text-xl font-extrabold text-slate-900">176</span>
            <span class="text-xs font-medium text-slate-500">cm</span>
          </div>
          <div class="rounded-2xl bg-slate-100/90 border border-slate-200/80 px-4 py-3 text-center">
            <span class="block text-[11px] font-semibold uppercase tracking-wide text-slate-500">Cycle</span>
            <span id="stat-cycle" class="text-xl font-extrabold text-slate-900">Wk 1</span>
            <span class="text-xs font-medium text-slate-500">4-wk</span>
          </div>
        </div>
      </div>
    </section>

    <!-- ================= MACROS & DONUT CHART SECTION ================= -->
    <section aria-labelledby="macros-heading" class="space-y-5">
      <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-2">
        <div>
          <h2 id="macros-heading" class="text-2xl sm:text-3xl font-extrabold text-slate-900">Daily Targets &amp; Macros</h2>
          <p class="text-sm text-slate-600">
            Baseline <strong id="macro-target-label" class="text-slate-900">2300 kcal</strong> with protein anchored for lean recomposition.
          </p>
        </div>
        <span id="macro-cycle-status" class="inline-flex items-center px-3 py-1 rounded-full bg-sky-50 text-sky-700 border border-sky-200 text-xs font-bold w-fit">
          Baseline Phase (2300 kcal)
        </span>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
        <!-- Chart.js Doughnut Card -->
        <div class="surface-card rounded-3xl p-6 flex flex-col items-center justify-center">
          <div class="relative w-48 h-48">
            <canvas id="macroChart"></canvas>
            <div class="absolute inset-0 flex flex-col items-center justify-center pointer-events-none text-center">
              <span id="donut-kcal" class="text-2xl font-extrabold text-slate-900">2300</span>
              <span class="text-[11px] font-bold uppercase tracking-wider text-slate-500">kcal / day</span>
            </div>
          </div>
          <p class="mt-4 text-xs font-medium text-slate-500">Caloric energy distribution</p>
        </div>

        <!-- 3 Clean Macro Cards -->
        <div class="lg:col-span-2 grid grid-cols-1 sm:grid-cols-3 gap-4">
          <!-- Protein -->
          <div class="surface-card rounded-3xl p-6 flex flex-col justify-between border-t-4 border-t-sky-600">
            <div>
              <span class="text-xs font-extrabold uppercase tracking-wider text-sky-700">Protein</span>
              <div class="mt-2 flex items-baseline gap-1.5">
                <span id="macro-protein-g" class="text-3xl sm:text-4xl font-extrabold text-slate-900">211</span>
                <span class="text-sm font-semibold text-slate-500">g</span>
              </div>
            </div>
            <div class="mt-6 pt-3 border-t border-slate-200/80 flex items-center justify-between text-xs text-slate-600 font-semibold">
              <span><span id="macro-protein-kcal">844</span> kcal</span>
              <span id="macro-protein-pct" class="text-sky-700">37%</span>
            </div>
          </div>

          <!-- Carbohydrates -->
          <div class="surface-card rounded-3xl p-6 flex flex-col justify-between border-t-4 border-t-blue-600">
            <div>
              <span class="text-xs font-extrabold uppercase tracking-wider text-blue-700">Carbohydrates</span>
              <div class="mt-2 flex items-baseline gap-1.5">
                <span id="macro-carbs-g" class="text-3xl sm:text-4xl font-extrabold text-slate-900">249</span>
                <span class="text-sm font-semibold text-slate-500">g</span>
              </div>
            </div>
            <div class="mt-6 pt-3 border-t border-slate-200/80 flex items-center justify-between text-xs text-slate-600 font-semibold">
              <span><span id="macro-carbs-kcal">996</span> kcal</span>
              <span id="macro-carbs-pct" class="text-blue-700">43%</span>
            </div>
          </div>

          <!-- Fats -->
          <div class="surface-card rounded-3xl p-6 flex flex-col justify-between border-t-4 border-t-slate-700">
            <div>
              <span class="text-xs font-extrabold uppercase tracking-wider text-slate-700">Fats</span>
              <div class="mt-2 flex items-baseline gap-1.5">
                <span id="macro-fats-g" class="text-3xl sm:text-4xl font-extrabold text-slate-900">51</span>
                <span class="text-sm font-semibold text-slate-500">g</span>
              </div>
            </div>
            <div class="mt-6 pt-3 border-t border-slate-200/80 flex items-center justify-between text-xs text-slate-600 font-semibold">
              <span><span id="macro-fats-kcal">459</span> kcal</span>
              <span id="macro-fats-pct" class="text-slate-800">20%</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ================= DAILY MEALS SECTION (CLEAN DISPLAY CARDS BY DEFAULT) ================= -->
    <section aria-labelledby="meals-heading" class="space-y-5">
      <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-2">
        <div>
          <h2 id="meals-heading" class="text-2xl sm:text-3xl font-extrabold text-slate-900">Daily Meal Plan</h2>
          <p class="text-sm text-slate-600">Structured daily meals with exact weights and macro totals.</p>
        </div>
        <p class="text-xs font-bold text-slate-600 bg-white/80 border border-slate-200 px-3.5 py-1.5 rounded-full w-fit">
          Logged Meals Total: <span id="meals-total-kcal" class="text-sky-700">0 kcal</span>
        </p>
      </div>

      <div id="meals-grid" class="grid grid-cols-1 md:grid-cols-2 gap-6">
        <!-- Rendered cleanly by JS -->
      </div>
    </section>

    <!-- ================= 5-DAY PPLPA WORKOUT SPLIT SECTION ================= -->
    <section aria-labelledby="workout-heading" class="space-y-5">
      <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-2">
        <div>
          <h2 id="workout-heading" class="text-2xl sm:text-3xl font-extrabold text-slate-900">5-Day PPLPA Training Split</h2>
          <p class="text-sm text-slate-600">Pull, Push, Legs + Shoulders, Posterior, and Anterior with working sets.</p>
        </div>
        <span class="text-xs font-bold text-slate-600 bg-white/80 border border-slate-200 px-3.5 py-1.5 rounded-full w-fit">
          5 Training Days / Week
        </span>
      </div>

      <div id="workout-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-5 gap-4">
        <!-- Rendered cleanly by JS -->
      </div>
    </section>

    <!-- ================= CARDIO & RECOVERY PROTOCOL SECTION ================= -->
    <section aria-labelledby="recovery-heading" class="space-y-5">
      <div>
        <h2 id="recovery-heading" class="text-2xl sm:text-3xl font-extrabold text-slate-900">Cardio &amp; Recovery Protocol</h2>
        <p class="text-sm text-slate-600">Conditioning and recovery pillars supporting recomposition and performance.</p>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
        <!-- Cardio Card -->
        <div class="surface-card rounded-3xl p-6 sm:p-7 space-y-4 border-l-4 border-l-sky-600">
          <div class="flex items-center justify-between">
            <h3 class="text-lg font-extrabold text-slate-900">Cardio Conditioning</h3>
            <span class="px-3 py-1 rounded-full bg-sky-50 text-sky-700 border border-sky-200 text-xs font-bold">
              30–60 Min
            </span>
          </div>
          <p class="text-sm text-slate-600 leading-relaxed">
            Perform <strong class="text-slate-900">30 to 60 minutes</strong> of brisk incline walking, cycling, or steady low-to-moderate intensity cardio post-workout or on separate sessions.
          </p>
          <ul class="space-y-2 text-xs sm:text-sm text-slate-700 font-medium">
            <li class="flex items-start gap-2">
              <span class="text-sky-600 font-extrabold">•</span>
              <span>Increases weekly energy expenditure without excessive joint fatigue.</span>
            </li>
            <li class="flex items-start gap-2">
              <span class="text-sky-600 font-extrabold">•</span>
              <span>Supports cardiovascular endurance and insulin sensitivity during recomposition.</span>
            </li>
          </ul>
        </div>

        <!-- Recovery Card -->
        <div class="surface-card rounded-3xl p-6 sm:p-7 space-y-4 border-l-4 border-l-slate-800">
          <div class="flex items-center justify-between">
            <h3 class="text-lg font-extrabold text-slate-900">Recovery &amp; Execution</h3>
            <span class="px-3 py-1 rounded-full bg-slate-100 text-slate-700 border border-slate-200 text-xs font-bold">
              Daily Standards
            </span>
          </div>
          <ul class="space-y-2.5 text-xs sm:text-sm text-slate-700 font-medium">
            <li class="flex items-start gap-2.5">
              <span class="text-sky-700 font-extrabold">1.</span>
              <span><strong class="text-slate-900">Sleep:</strong> Aim for 7.5–9 hours per night with consistent wake/sleep timing.</span>
            </li>
            <li class="flex items-start gap-2.5">
              <span class="text-sky-700 font-extrabold">2.</span>
              <span><strong class="text-slate-900">Hydration &amp; Electrolytes:</strong> Drink 3.5–4.5 L of water daily and salt meals to taste.</span>
            </li>
            <li class="flex items-start gap-2.5">
              <span class="text-sky-700 font-extrabold">3.</span>
              <span><strong class="text-slate-900">Training Effort:</strong> Train close to technical failure with controlled eccentrics and progressive overload.</span>
            </li>
          </ul>
        </div>
      </div>
    </section>

    <!-- Footer -->
    <footer class="pt-4 pb-8 text-center text-xs font-medium text-slate-500">
      <span id="footer-athlete-name">Ahmed</span> • Body Recomposition &amp; PPLPA Performance System
    </footer>
  </main>

  <!-- ================= MODAL 1: EDIT PROFILE (NAME, AGE, WEIGHT, HEIGHT) ================= -->
  <div id="profile-modal" class="hidden fixed inset-0 z-50 bg-slate-900/45 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="surface-card rounded-3xl p-6 sm:p-7 max-w-md w-full space-y-5">
      <div class="flex items-center justify-between border-b border-slate-200/80 pb-3">
        <h3 class="text-lg font-extrabold text-slate-900">Edit Athlete Profile</h3>
        <button type="button" onclick="closeModal('profile-modal')" class="w-8 h-8 rounded-lg hover:bg-slate-100 text-slate-500 hover:text-slate-900 font-bold">✕</button>
      </div>

      <div class="space-y-3.5">
        <div>
          <label for="input-profile-name" class="block text-xs font-bold text-slate-600 mb-1">Athlete Name</label>
          <input
            type="text"
            id="input-profile-name"
            maxlength="40"
            placeholder="Ahmed"
            class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 border border-slate-200 text-sm font-semibold text-slate-900 focus:outline-none focus:border-sky-600"
          />
        </div>

        <div class="grid grid-cols-3 gap-3">
          <div>
            <label for="input-profile-age" class="block text-xs font-bold text-slate-600 mb-1">Age (yrs)</label>
            <input
              type="number"
              id="input-profile-age"
              min="14"
              max="90"
              class="w-full px-3 py-2.5 rounded-xl bg-slate-50 border border-slate-200 text-sm font-semibold text-slate-900 focus:outline-none focus:border-sky-600"
            />
          </div>
          <div>
            <label for="input-profile-weight" class="block text-xs font-bold text-slate-600 mb-1">Weight (kg)</label>
            <input
              type="number"
              id="input-profile-weight"
              min="35"
              max="250"
              step="0.5"
              class="w-full px-3 py-2.5 rounded-xl bg-slate-50 border border-slate-200 text-sm font-semibold text-slate-900 focus:outline-none focus:border-sky-600"
            />
          </div>
          <div>
            <label for="input-profile-height" class="block text-xs font-bold text-slate-600 mb-1">Height (cm)</label>
            <input
              type="number"
              id="input-profile-height"
              min="120"
              max="230"
              class="w-full px-3 py-2.5 rounded-xl bg-slate-50 border border-slate-200 text-sm font-semibold text-slate-900 focus:outline-none focus:border-sky-600"
            />
          </div>
        </div>
      </div>

      <div class="flex items-center justify-end gap-2.5 pt-2">
        <button
          type="button"
          onclick="closeModal('profile-modal')"
          class="px-4 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-bold transition"
        >
          Cancel
        </button>
        <button
          type="button"
          onclick="saveProfile()"
          class="px-5 py-2 rounded-xl bg-sky-600 hover:bg-sky-700 text-white text-xs font-bold transition"
        >
          Save Profile
        </button>
      </div>
    </div>
  </div>

  <!-- ================= MODAL 2: TARGET CALORIES & 4-WEEK CYCLE DROP ================= -->
  <div id="macro-modal" class="hidden fixed inset-0 z-50 bg-slate-900/45 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="surface-card rounded-3xl p-6 sm:p-7 max-w-lg w-full space-y-5">
      <div class="flex items-center justify-between border-b border-slate-200/80 pb-3">
        <h3 class="text-lg font-extrabold text-slate-900">Target Calories &amp; 4-Week Cycle Drop</h3>
        <button type="button" onclick="closeModal('macro-modal')" class="w-8 h-8 rounded-lg hover:bg-slate-100 text-slate-500 hover:text-slate-900 font-bold">✕</button>
      </div>

      <div class="space-y-4">
        <div>
          <div class="flex items-center justify-between mb-1.5">
            <label for="input-kcal-range" class="text-xs font-bold text-slate-600">Daily Target Calories</label>
            <span id="modal-kcal-readout" class="text-base font-extrabold text-sky-700">2300 kcal</span>
          </div>
          <input
            type="range"
            id="input-kcal-range"
            min="1400"
            max="3600"
            step="25"
            value="2300"
            oninput="previewTargetKcal(this.value)"
            class="w-full accent-sky-600 cursor-pointer"
          />
          <div class="flex justify-between text-[11px] text-slate-400 font-semibold mt-1">
            <span>1400 kcal</span>
            <span>2300 kcal (Default)</span>
            <span>3600 kcal</span>
          </div>
        </div>

        <div class="rounded-2xl bg-slate-100/90 border border-slate-200/80 p-4 space-y-3">
          <div class="flex items-center justify-between">
            <span class="text-xs font-extrabold uppercase tracking-wider text-slate-700">4-Week Cycle Adjustment</span>
            <span id="modal-cycle-badge" class="text-xs font-bold text-sky-700">Week 1</span>
          </div>
          <p class="text-xs text-slate-600">
            Apply a scheduled 100 or 150 kcal step-down when entering a new 4-week recomposition block, or reset to the 2300 kcal baseline.
          </p>
          <div class="flex flex-wrap gap-2">
            <button
              type="button"
              onclick="applyCycleCut(100)"
              class="px-3.5 py-2 rounded-xl bg-white hover:bg-sky-50 text-sky-700 border border-sky-200 text-xs font-bold transition"
            >
              -100 kcal Cut
            </button>
            <button
              type="button"
              onclick="applyCycleCut(150)"
              class="px-3.5 py-2 rounded-xl bg-white hover:bg-sky-50 text-sky-700 border border-sky-200 text-xs font-bold transition"
            >
              -150 kcal Cut
            </button>
            <button
              type="button"
              onclick="resetMacroBaseline()"
              class="px-3.5 py-2 rounded-xl bg-white hover:bg-slate-200/70 text-slate-700 border border-slate-300 text-xs font-bold transition"
            >
              Reset (2300 kcal)
            </button>
          </div>
        </div>
      </div>

      <div class="flex items-center justify-end gap-2.5 pt-2">
        <button
          type="button"
          onclick="closeModal('macro-modal')"
          class="px-5 py-2 rounded-xl bg-sky-600 hover:bg-sky-700 text-white text-xs font-bold transition"
        >
          Done
        </button>
      </div>
    </div>
  </div>

  <!-- ================= MODAL 3: SMART AUTO-MACRO FOOD LOOKUP ================= -->
  <div id="food-modal" class="hidden fixed inset-0 z-50 bg-slate-900/45 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="surface-card rounded-3xl p-6 sm:p-7 max-w-lg w-full space-y-5">
      <div class="flex items-center justify-between border-b border-slate-200/80 pb-3">
        <h3 class="text-lg font-extrabold text-slate-900">Smart Food &amp; Drink Lookup</h3>
        <button type="button" onclick="closeModal('food-modal')" class="w-8 h-8 rounded-lg hover:bg-slate-100 text-slate-500 hover:text-slate-900 font-bold">✕</button>
      </div>

      <div class="space-y-4">
        <div>
          <label for="select-target-meal" class="block text-xs font-bold text-slate-600 mb-1">Select Meal</label>
          <select
            id="select-target-meal"
            onchange="renderModalMealItemsList()"
            class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 border border-slate-200 text-sm font-semibold text-slate-900 focus:outline-none focus:border-sky-600"
          ></select>
        </div>

        <div class="rounded-2xl bg-slate-100/90 border border-slate-200/80 p-3.5 space-y-2">
          <span class="block text-xs font-extrabold uppercase tracking-wider text-slate-700">Current Items in Meal (Edit Grams or Remove)</span>
          <div id="modal-meal-items-list" class="divide-y divide-slate-200/80 rounded-xl border border-slate-200/80 bg-white px-3 max-h-48 overflow-y-auto">
            <!-- Populated dynamically -->
          </div>
        </div>

        <hr class="border-slate-200/80" />

        <span class="block text-xs font-extrabold uppercase tracking-wider text-slate-700">Add Food or Drink (Auto Macros)</span>
        <div>
          <label for="select-food-item" class="block text-xs font-bold text-slate-600 mb-1">Choose Food or Drink (per 100g / 100ml)</label>
          <select
            id="select-food-item"
            onchange="updateFoodPreview()"
            class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 border border-slate-200 text-sm font-semibold text-slate-900 focus:outline-none focus:border-sky-600"
          ></select>
        </div>

        <div>
          <label for="input-food-grams" class="block text-xs font-bold text-slate-600 mb-1">Quantity (Grams or ml)</label>
          <input
            type="number"
            id="input-food-grams"
            min="1"
            max="2000"
            step="1"
            value="100"
            oninput="updateFoodPreview()"
            class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 border border-slate-200 text-sm font-semibold text-slate-900 focus:outline-none focus:border-sky-600"
          />
        </div>

        <!-- Live Macro Preview -->
        <div class="rounded-2xl bg-sky-50/80 border border-sky-200/80 p-4">
          <span class="block text-[11px] font-bold uppercase tracking-wider text-sky-800 mb-1">Calculated Item Macros</span>
          <p id="food-macro-preview" class="text-sm font-extrabold text-slate-900">
            0 kcal • 0g P • 0g C • 0g F
          </p>
        </div>
      </div>

      <div class="flex items-center justify-end gap-2.5 pt-2">
        <button
          type="button"
          onclick="closeModal('food-modal')"
          class="px-4 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-bold transition"
        >
          Cancel
        </button>
        <button
          type="button"
          onclick="addFoodFromLookup()"
          class="px-5 py-2 rounded-xl bg-sky-600 hover:bg-sky-700 text-white text-xs font-bold transition"
        >
          Add to Meal
        </button>
      </div>
    </div>
  </div>

  <!-- ================= MODAL 4: WORKOUT & EXERCISE MANAGER ================= -->
  <div id="workout-modal" class="hidden fixed inset-0 z-50 bg-slate-900/45 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="surface-card rounded-3xl p-6 sm:p-7 max-w-xl w-full space-y-5 max-h-[90vh] overflow-y-auto">
      <div class="flex items-center justify-between border-b border-slate-200/80 pb-3">
        <h3 class="text-lg font-extrabold text-slate-900">Manage PPLPA Sets &amp; Exercises</h3>
        <button type="button" onclick="closeModal('workout-modal')" class="w-8 h-8 rounded-lg hover:bg-slate-100 text-slate-500 hover:text-slate-900 font-bold">✕</button>
      </div>

      <!-- Day Selector -->
      <div>
        <label for="select-workout-day" class="block text-xs font-bold text-slate-600 mb-1">Select Training Day</label>
        <select
          id="select-workout-day"
          onchange="renderWorkoutModalList()"
          class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 border border-slate-200 text-sm font-semibold text-slate-900 focus:outline-none focus:border-sky-600"
        ></select>
      </div>

      <!-- Add New Exercise Row -->
      <div class="rounded-2xl bg-slate-100/90 border border-slate-200/80 p-4 space-y-3">
        <span class="block text-xs font-extrabold uppercase tracking-wider text-slate-700">Add New Exercise</span>
        <div class="grid grid-cols-1 sm:grid-cols-12 gap-2.5">
          <input
            type="text"
            id="input-new-exercise-name"
            placeholder="Exercise name (e.g. Incline Chest Fly)"
            class="sm:col-span-7 px-3.5 py-2 rounded-xl bg-white border border-slate-200 text-xs sm:text-sm font-semibold text-slate-900 focus:outline-none focus:border-sky-600"
          />
          <input
            type="number"
            id="input-new-exercise-sets"
            min="1"
            max="10"
            value="3"
            class="sm:col-span-2 px-3 py-2 rounded-xl bg-white border border-slate-200 text-xs sm:text-sm font-semibold text-slate-900 focus:outline-none focus:border-sky-600"
          />
          <button
            type="button"
            onclick="addExerciseToSelectedDay()"
            class="sm:col-span-3 px-3.5 py-2 rounded-xl bg-sky-600 hover:bg-sky-700 text-white text-xs font-bold transition"
          >
            + Add
          </button>
        </div>
      </div>

      <!-- Exercises List for Selected Day -->
      <div class="space-y-2">
        <span class="block text-xs font-extrabold uppercase tracking-wider text-slate-600">Exercises &amp; Working Sets</span>
        <div id="modal-exercise-list" class="divide-y divide-slate-200/80 rounded-2xl border border-slate-200/80 bg-white px-4">
          <!-- Populated dynamically -->
        </div>
      </div>

      <div class="flex items-center justify-end pt-2">
        <button
          type="button"
          onclick="closeModal('workout-modal')"
          class="px-5 py-2 rounded-xl bg-slate-900 hover:bg-slate-800 text-white text-xs font-bold transition"
        >
          Save &amp; Close
        </button>
      </div>
    </div>
  </div>

  <!-- ================= MODAL 5: SHARE LINK & PUBLIC ACCESS GUIDE ================= -->
  <div id="share-modal" class="hidden fixed inset-0 z-50 bg-slate-900/45 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="surface-card rounded-3xl p-6 sm:p-7 max-w-xl w-full space-y-5 max-h-[90vh] overflow-y-auto">
      <div class="flex items-center justify-between border-b border-slate-200/80 pb-3">
        <h3 class="text-lg font-extrabold text-slate-900">Share &amp; Public Link Access Guide</h3>
        <button type="button" onclick="closeModal('share-modal')" class="w-8 h-8 rounded-lg hover:bg-slate-100 text-slate-500 hover:text-slate-900 font-bold">✕</button>
      </div>

      <div class="space-y-4 text-xs sm:text-sm text-slate-700">
        <p class="text-slate-600 leading-relaxed">
          Because this portal is a self-contained single <strong class="text-slate-900">index.html</strong> file using public CDN libraries, anyone can open it in a browser once hosted on a public link—no backend database or login is required.
        </p>

        <div class="rounded-2xl bg-slate-100/90 border border-slate-200/80 p-4 space-y-2">
          <span class="block text-xs font-extrabold uppercase tracking-wider text-slate-800">Current Session Link</span>
          <div class="flex items-center gap-2">
            <input
              type="text"
              id="share-url-input"
              readonly
              class="flex-1 px-3 py-2 rounded-xl bg-white border border-slate-200 text-xs font-semibold text-slate-800 focus:outline-none"
            />
            <button
              type="button"
              onclick="copyShareLink()"
              class="px-3.5 py-2 rounded-xl bg-sky-600 hover:bg-sky-700 text-white text-xs font-bold transition shrink-0"
            >
              Copy Link
            </button>
          </div>
          <p class="text-[11px] text-slate-500">
            Note: If you are viewing a local or preview URL, publish the file to a free static host below to share a permanent public link with anyone.
          </p>
        </div>

        <div class="space-y-2.5">
          <span class="block text-xs font-extrabold uppercase tracking-wider text-slate-800">How to Publish a Public Link Anyone Can Open</span>
          <ol class="space-y-2 text-xs sm:text-sm text-slate-700 list-decimal list-inside">
            <li><strong class="text-slate-900">GitHub Pages:</strong> Create a repository, upload <code class="px-1.5 py-0.5 rounded bg-slate-100 font-mono text-xs">index.html</code>, enable Pages in Settings, and share the generated <code class="text-sky-700 font-semibold">https://</code> URL.</li>
            <li><strong class="text-slate-900">Netlify Drop / Vercel:</strong> Drag and drop your folder containing <code class="px-1.5 py-0.5 rounded bg-slate-100 font-mono text-xs">index.html</code> to get an instant public link.</li>
            <li><strong class="text-slate-900">Public Access Check:</strong> Make sure the repository or hosting deployment is set to <strong class="text-slate-900">Public</strong> (not private/authenticated) and avoid sharing <code class="text-slate-800 font-mono text-xs">file:///</code> local paths from your computer.</li>
          </ol>
        </div>
      </div>

      <div class="flex items-center justify-end pt-2">
        <button
          type="button"
          onclick="closeModal('share-modal')"
          class="px-5 py-2 rounded-xl bg-sky-600 hover:bg-sky-700 text-white text-xs font-bold transition"
        >
          Close
        </button>
      </div>
    </div>
  </div>

  <script>
    // =========================================================================
    // 1. APPLICATION STATE (DEFAULTING TO AHMED'S RECOMP & PPLPA BASELINE)
    // =========================================================================
    const DEFAULT_KCAL = 2300;
    const DEFAULT_PROTEIN_G = 211;

    const appState = {
      profile: {
        name: "Ahmed",
        age: 25,
        weight: 96,
        height: 176
      },
      nutrition: {
        targetKcal: DEFAULT_KCAL,
        proteinGrams: DEFAULT_PROTEIN_G,
        cycleWeek: 1
      },
      meals: [
        {
          id: 1,
          title: "Meal 1: Cottage Cheese Shake",
          timing: "Shake / Recovery",
          items: [
            { name: "Cottage Cheese", grams: 250, p: 28, c: 8, f: 5 },
            { name: "Skimmed Milk", grams: 200, p: 7, c: 10, f: 0.4 },
            { name: "Banana / Strawberry", grams: 120, p: 1.2, c: 27, f: 0.3 }
          ]
        },
        {
          id: 2,
          title: "Meal 2: Rice Flour Bowl",
          timing: "Carbohydrate Fuel",
          items: [
            { name: "Rice Flour", grams: 100, p: 7, c: 80, f: 1 },
            { name: "Bananas", grams: 150, p: 1.6, c: 34, f: 0.4 },
            { name: "Cocoa Powder", grams: 15, p: 3, c: 8, f: 2 },
            { name: "Mixed Nuts", grams: 25, p: 4, c: 5, f: 14 }
          ]
        },
        {
          id: 3,
          title: "Meal 3: Whole Eggs Meal",
          timing: "Whole Food Protein & Fats",
          items: [
            { name: "4 Whole Eggs", grams: 200, p: 24, c: 2, f: 20 }
          ]
        },
        {
          id: 4,
          title: "Meal 4: Grilled Chicken Breast (Baneh)",
          timing: "Lean Protein Anchor",
          items: [
            { name: "Grilled Chicken Breast / Baneh", grams: 300, p: 90, c: 0, f: 9 }
          ]
        }
      ],
      workouts: [
        {
          dayLabel: "Day 1",
          splitName: "PULL",
          exercises: [
            { name: "Cable Y Raises", sets: 3 },
            { name: "Wide Grip Lat Pulldown", sets: 3 },
            { name: "Kelso Shrugs", sets: 2 },
            { name: "T-Bar Machine", sets: 1 },
            { name: "SA Cable Lat Row", sets: 2 },
            { name: "Vertical Shrugs", sets: 2 },
            { name: "Bayesian Curl", sets: 2 },
            { name: "DB Incline Curl", sets: 2 },
            { name: "Cable Abs Crunches", sets: 2 }
          ]
        },
        {
          dayLabel: "Day 2",
          splitName: "PUSH",
          exercises: [
            { name: "Low Incline DB Press", sets: 2 },
            { name: "High Incline Smith Press", sets: 2 },
            { name: "Flat Chest Press Machine", sets: 1 },
            { name: "Rope Triceps Pushdown", sets: 2 },
            { name: "Rope Overhead Extension", sets: 2 },
            { name: "Decline Fly Machine", sets: 2 },
            { name: "Cable Wrist Flexion", sets: 2 },
            { name: "Cable Reverse Curl", sets: 3 }
          ]
        },
        {
          dayLabel: "Day 3",
          splitName: "LEGS + SHOULDERS",
          exercises: [
            { name: "Kelso Shrugs", sets: 1 },
            { name: "Cable Lat Pullover", sets: 2 },
            { name: "Seated Leg Curl", sets: 3 },
            { name: "Leg Press Machine", sets: 2 },
            { name: "Adductors Machine", sets: 3 },
            { name: "Smith Standing Calf Raises", sets: 3 },
            { name: "Lateral Raises Machine", sets: 2 },
            { name: "Cable Abs Crunches", sets: 2 }
          ]
        },
        {
          dayLabel: "Day 4",
          splitName: "POSTERIOR",
          exercises: [
            { name: "T-Bar Machine", sets: 2 },
            { name: "Fly Machine Rear Delt", sets: 2 },
            { name: "Wide Grip Lat Pulldown", sets: 1 },
            { name: "Close Grip Seated Row", sets: 2 },
            { name: "Seated Leg Curl", sets: 3 },
            { name: "Smith Hip Thrust", sets: 2 },
            { name: "Smith Standing Calf Raises", sets: 3 },
            { name: "DB Preacher Curl", sets: 3 },
            { name: "Cable Reverse Curl", sets: 2 }
          ]
        },
        {
          dayLabel: "Day 5",
          splitName: "ANTERIOR",
          exercises: [
            { name: "Chest Fly Machine", sets: 3 },
            { name: "Smith High Incline Press", sets: 1 },
            { name: "Lateral Raises Machine", sets: 3 },
            { name: "Hack Squat Machine", sets: 2 },
            { name: "Leg Extension Machine", sets: 3 },
            { name: "Adductors Machine", sets: 2 },
            { name: "Rope Triceps Pushdown", sets: 3 },
            { name: "Cable Wrist Flexion", sets: 2 }
          ]
        }
      ]
    };

    // Built-in food & drink reference database (values per 100g or 100ml)
    const FOOD_DATABASE = [
      { id: "oats", name: "Rolled Oats", p: 13.5, c: 67.0, f: 6.9 },
      { id: "peanut-butter", name: "Peanut Butter", p: 25.0, c: 20.0, f: 50.0 },
      { id: "white-rice", name: "Cooked White Rice", p: 2.7, c: 28.0, f: 0.3 },
      { id: "rice-flour", name: "Rice Flour", p: 7.0, c: 80.0, f: 1.0 },
      { id: "chicken-breast", name: "Grilled Chicken Breast", p: 30.0, c: 0.0, f: 3.0 },
      { id: "cottage-cheese", name: "Cottage Cheese", p: 11.2, c: 3.2, f: 2.0 },
      { id: "whole-eggs", name: "Whole Eggs", p: 12.0, c: 1.0, f: 10.0 },
      { id: "greek-yogurt", name: "Greek Yogurt", p: 10.0, c: 3.6, f: 0.4 },
      { id: "skim-milk", name: "Skimmed Milk", p: 3.4, c: 5.0, f: 0.2 },
      { id: "whole-milk", name: "Whole Milk", p: 3.2, c: 4.8, f: 3.6 },
      { id: "whey-isolate", name: "Whey Protein", p: 80.0, c: 5.0, f: 3.0 },
      { id: "banana", name: "Banana", p: 1.1, c: 22.8, f: 0.3 },
      { id: "almonds", name: "Almonds", p: 21.2, c: 21.6, f: 49.9 },
      { id: "iced-coffee-milk", name: "Coffee with Skimmed Milk", p: 1.7, c: 2.5, f: 0.1 }
    ];

    let macroChart = null;
    let toastTimeout = null;

    // =========================================================================
    // 2. UI HELPERS (MODALS & TOAST NOTIFICATIONS)
    // =========================================================================
    function showToast(message) {
      const banner = document.getElementById("toast-banner");
      const textEl = document.getElementById("toast-message");
      if (!banner || !textEl) return;

      textEl.textContent = message;
      banner.classList.remove("hidden");

      if (toastTimeout) {
        clearTimeout(toastTimeout);
      }
      toastTimeout = setTimeout(() => {
        banner.classList.add("hidden");
      }, 2600);
    }

    function openModal(modalId) {
      const modal = document.getElementById(modalId);
      if (!modal) return;

      if (modalId === "profile-modal") {
        document.getElementById("input-profile-name").value = appState.profile.name;
        document.getElementById("input-profile-age").value = appState.profile.age;
        document.getElementById("input-profile-weight").value = appState.profile.weight;
        document.getElementById("input-profile-height").value = appState.profile.height;
      } else if (modalId === "macro-modal") {
        document.getElementById("input-kcal-range").value = appState.nutrition.targetKcal;
        previewTargetKcal(appState.nutrition.targetKcal);
        document.getElementById("modal-cycle-badge").textContent = `Week ${appState.nutrition.cycleWeek}`;
      } else if (modalId === "food-modal") {
        populateFoodModalControls();
        renderModalMealItemsList();
        updateFoodPreview();
      } else if (modalId === "workout-modal") {
        populateWorkoutDaySelect();
        renderWorkoutModalList();
      } else if (modalId === "share-modal") {
        const shareInput = document.getElementById("share-url-input");
        if (shareInput) {
          shareInput.value = window.location.href || "https://your-username.github.io/ahmed-recomp-portal/";
        }
      }

      modal.classList.remove("hidden");
    }

    function copyShareLink() {
      const shareInput = document.getElementById("share-url-input");
      if (!shareInput) return;
      shareInput.select();
      shareInput.setSelectionRange(0, shareInput.value.length);
      try {
        document.execCommand("copy");
        showToast("Link copied to clipboard.");
      } catch (err) {
        showToast("Select and copy the link manually.");
      }
    }

    function closeModal(modalId) {
      const modal = document.getElementById(modalId);
      if (modal) {
        modal.classList.add("hidden");
      }
    }

    // =========================================================================
    // 3. PROFILE & MACRO ENGINE
    // =========================================================================
    function getInitials(name) {
      const parts = (name || "AH").trim().split(/\s+/);
      if (parts.length === 1) return parts[0].slice(0, 2).toUpperCase();
      return (parts[0][0] + parts[parts.length - 1][0]).toUpperCase();
    }

    function saveProfile() {
      const nameInput = document.getElementById("input-profile-name").value.trim();
      const ageVal = parseInt(document.getElementById("input-profile-age").value, 10);
      const weightVal = parseFloat(document.getElementById("input-profile-weight").value);
      const heightVal = parseInt(document.getElementById("input-profile-height").value, 10);

      if (nameInput) appState.profile.name = nameInput;
      if (!Number.isNaN(ageVal) && ageVal >= 14 && ageVal <= 90) appState.profile.age = ageVal;
      if (!Number.isNaN(weightVal) && weightVal >= 35 && weightVal <= 250) appState.profile.weight = weightVal;
      if (!Number.isNaN(heightVal) && heightVal >= 120 && heightVal <= 230) appState.profile.height = heightVal;

      // Preserve 211g on exact default (96kg & 2300 kcal), otherwise scale cleanly (~2.2g/kg)
      if (Math.abs(appState.profile.weight - 96) < 0.01 && appState.nutrition.targetKcal === DEFAULT_KCAL) {
        appState.nutrition.proteinGrams = DEFAULT_PROTEIN_G;
      } else {
        appState.nutrition.proteinGrams = Math.max(90, Math.round(appState.profile.weight * 2.2));
      }

      renderProfile();
      recalculateAndRenderMacros();
      closeModal("profile-modal");
      showToast(`Profile updated for ${appState.profile.name}.`);
    }

    function renderProfile() {
      const { name, age, weight, height } = appState.profile;
      document.getElementById("header-athlete-name").textContent = name;
      document.getElementById("hero-athlete-name").textContent = name;
      document.getElementById("footer-athlete-name").textContent = name;
      document.getElementById("header-avatar-initials").textContent = getInitials(name);
      document.title = `${name} | 3D Recomp & Performance Portal`;

      document.getElementById("stat-age").textContent = age;
      document.getElementById("stat-weight").textContent = weight;
      document.getElementById("stat-height").textContent = height;
      document.getElementById("stat-cycle").textContent = `Wk ${appState.nutrition.cycleWeek}`;
    }

    function previewTargetKcal(val) {
      const kcal = parseInt(val, 10) || DEFAULT_KCAL;
      appState.nutrition.targetKcal = kcal;
      document.getElementById("modal-kcal-readout").textContent = `${kcal} kcal`;
      recalculateAndRenderMacros();
    }

    function applyCycleCut(cutAmount) {
      appState.nutrition.targetKcal = Math.max(1400, appState.nutrition.targetKcal - cutAmount);
      appState.nutrition.cycleWeek = Math.min(12, appState.nutrition.cycleWeek + 1);
      document.getElementById("input-kcal-range").value = appState.nutrition.targetKcal;
      document.getElementById("modal-kcal-readout").textContent = `${appState.nutrition.targetKcal} kcal`;
      document.getElementById("modal-cycle-badge").textContent = `Week ${appState.nutrition.cycleWeek}`;
      recalculateAndRenderMacros();
      showToast(`Applied -${cutAmount} kcal cycle adjustment (${appState.nutrition.targetKcal} kcal).`);
    }

    function resetMacroBaseline() {
      appState.nutrition.targetKcal = DEFAULT_KCAL;
      appState.nutrition.proteinGrams = DEFAULT_PROTEIN_G;
      appState.nutrition.cycleWeek = 1;
      document.getElementById("input-kcal-range").value = DEFAULT_KCAL;
      document.getElementById("modal-kcal-readout").textContent = `${DEFAULT_KCAL} kcal`;
      document.getElementById("modal-cycle-badge").textContent = "Week 1";
      recalculateAndRenderMacros();
      showToast("Reset to 2300 kcal baseline.");
    }

    function recalculateAndRenderMacros() {
      const targetKcal = Math.max(1200, appState.nutrition.targetKcal);
      const proteinGrams = appState.nutrition.proteinGrams;
      const proteinKcal = proteinGrams * 4;

      // Distribute remaining calories (~68% carbs, ~32% fats) while keeping exact 249g carbs / 51g fats at 2300 kcal / 211g protein
      const remainingKcal = Math.max(0, targetKcal - proteinKcal);
      let carbsGrams = Math.round((remainingKcal * 0.684) / 4);
      let fatsGrams = Math.round((remainingKcal * 0.316) / 9);

      if (targetKcal === DEFAULT_KCAL && proteinGrams === DEFAULT_PROTEIN_G) {
        carbsGrams = 249;
        fatsGrams = 51;
      }

      const carbsKcal = carbsGrams * 4;
      const fatsKcal = fatsGrams * 9;

      const proteinPct = Math.round((proteinKcal / targetKcal) * 100);
      const carbsPct = Math.round((carbsKcal / targetKcal) * 100);
      const fatsPct = Math.max(0, 100 - proteinPct - carbsPct);

      document.getElementById("header-kcal-badge").textContent = `${targetKcal} kcal`;
      document.getElementById("header-protein-badge").textContent = `${proteinGrams}g protein`;
      document.getElementById("macro-target-label").textContent = `${targetKcal} kcal`;
      document.getElementById("donut-kcal").textContent = targetKcal;
      document.getElementById("stat-cycle").textContent = `Wk ${appState.nutrition.cycleWeek}`;

      const diff = targetKcal - DEFAULT_KCAL;
      const statusEl = document.getElementById("macro-cycle-status");
      if (diff === 0) {
        statusEl.textContent = "Baseline Phase (2300 kcal)";
      } else if (diff < 0) {
        statusEl.textContent = `Cycle Adjustment (${diff} kcal vs baseline)`;
      } else {
        statusEl.textContent = `Elevated Intake (+${diff} kcal vs baseline)`;
      }

      document.getElementById("macro-protein-g").textContent = proteinGrams;
      document.getElementById("macro-protein-kcal").textContent = proteinKcal;
      document.getElementById("macro-protein-pct").textContent = `${proteinPct}%`;

      document.getElementById("macro-carbs-g").textContent = carbsGrams;
      document.getElementById("macro-carbs-kcal").textContent = carbsKcal;
      document.getElementById("macro-carbs-pct").textContent = `${carbsPct}%`;

      document.getElementById("macro-fats-g").textContent = fatsGrams;
      document.getElementById("macro-fats-kcal").textContent = fatsKcal;
      document.getElementById("macro-fats-pct").textContent = `${fatsPct}%`;

      if (macroChart) {
        macroChart.data.datasets[0].data = [proteinKcal, carbsKcal, fatsKcal];
        macroChart.update();
      }
    }

    function initMacroChart() {
      const canvas = document.getElementById("macroChart");
      if (!canvas || typeof Chart === "undefined") return;

      const ctx = canvas.getContext("2d");
      macroChart = new Chart(ctx, {
        type: "doughnut",
        data: {
          labels: ["Protein (kcal)", "Carbs (kcal)", "Fats (kcal)"],
          datasets: [
            {
              data: [844, 996, 459],
              backgroundColor: ["#0284c7", "#2563eb", "#334155"],
              borderWidth: 2,
              borderColor: "#ffffff",
              hoverOffset: 5
            }
          ]
        },
        options: {
          cutout: "76%",
          responsive: true,
          maintainAspectRatio: false,
          plugins: {
            legend: { display: false },
            tooltip: { enabled: true }
          }
        }
      });
    }

    // =========================================================================
    // 4. MEALS & SMART AUTO-MACRO FOOD LOOKUP
    // =========================================================================
    function populateFoodModalControls() {
      const foodSelect = document.getElementById("select-food-item");
      const mealSelect = document.getElementById("select-target-meal");
      const previousMealId = mealSelect.value;

      foodSelect.innerHTML = FOOD_DATABASE.map(
        (f, idx) =>
          `<option value="${idx}">${f.name} — ${f.p}g P / ${f.c}g C / ${f.f}g F (100g)</option>`
      ).join("");

      mealSelect.innerHTML = appState.meals
        .map((m) => `<option value="${m.id}">${m.title}</option>`)
        .join("");

      if (previousMealId && appState.meals.some((m) => String(m.id) === String(previousMealId))) {
        mealSelect.value = previousMealId;
      }

      document.getElementById("input-food-grams").value = 100;
    }

    function renderModalMealItemsList() {
      const mealId = parseInt(document.getElementById("select-target-meal").value, 10);
      const listEl = document.getElementById("modal-meal-items-list");
      const meal = appState.meals.find((m) => m.id === mealId);
      if (!listEl || !meal) return;

      if (!meal.items.length) {
        listEl.innerHTML = `<p class="py-3 text-xs font-medium text-slate-500">No items in this meal yet.</p>`;
        return;
      }

      listEl.innerHTML = meal.items
        .map((item, itemIdx) => {
          const kcal = Math.round(item.p * 4 + item.c * 4 + item.f * 9);
          return `
            <div class="py-2 flex items-center justify-between gap-2 text-xs">
              <div class="min-w-0">
                <p class="font-bold text-slate-900 truncate">${item.name}</p>
                <p class="text-[11px] font-semibold text-slate-500">${kcal} kcal · ${Math.round(item.p * 10) / 10}g P</p>
              </div>
              <div class="flex items-center gap-1.5 shrink-0">
                <input
                  type="number"
                  min="1"
                  max="5000"
                  step="1"
                  value="${item.grams}"
                  aria-label="Grams for ${item.name}"
                  onchange="updateMealItemGrams(${mealId}, ${itemIdx}, this.value)"
                  class="w-16 px-2 py-1 rounded-lg bg-slate-50 border border-slate-200 text-xs font-bold text-slate-900 text-right focus:outline-none focus:border-sky-600"
                />
                <span class="text-[11px] font-semibold text-slate-500">g</span>
                <button
                  type="button"
                  onclick="removeMealItem(${mealId}, ${itemIdx})"
                  aria-label="Remove ${item.name}"
                  class="px-2 py-1 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold text-[11px]"
                >✕</button>
              </div>
            </div>
          `;
        })
        .join("");
    }

    function updateMealItemGrams(mealId, itemIdx, newGramsRaw) {
      const meal = appState.meals.find((m) => m.id === mealId);
      if (!meal || !meal.items[itemIdx]) return;

      const newGrams = parseFloat(newGramsRaw);
      if (Number.isNaN(newGrams) || newGrams <= 0) {
        renderModalMealItemsList();
        showToast("Enter a gram amount greater than 0.");
        return;
      }

      const item = meal.items[itemIdx];
      const prevGrams = item.grams > 0 ? item.grams : 100;
      const scale = newGrams / prevGrams;

      item.grams = newGrams;
      item.p = Math.round(item.p * scale * 10) / 10;
      item.c = Math.round(item.c * scale * 10) / 10;
      item.f = Math.round(item.f * scale * 10) / 10;

      renderMeals();
      renderModalMealItemsList();
      showToast(`Updated ${item.name} to ${newGrams}g.`);
    }

    function removeMealItem(mealId, itemIdx) {
      const meal = appState.meals.find((m) => m.id === mealId);
      if (!meal || !meal.items[itemIdx]) return;

      const removedName = meal.items[itemIdx].name;
      meal.items.splice(itemIdx, 1);

      renderMeals();
      renderModalMealItemsList();
      showToast(`Removed ${removedName}.`);
    }

    function updateFoodPreview() {
      const foodSelect = document.getElementById("select-food-item");
      const gramsInput = document.getElementById("input-food-grams");
      const previewEl = document.getElementById("food-macro-preview");
      if (!foodSelect || !gramsInput || !previewEl) return;

      const food = FOOD_DATABASE[parseInt(foodSelect.value, 10) || 0];
      const grams = Math.max(0, parseFloat(gramsInput.value) || 0);
      const factor = grams / 100;

      const p = Math.round(food.p * factor * 10) / 10;
      const c = Math.round(food.c * factor * 10) / 10;
      const f = Math.round(food.f * factor * 10) / 10;
      const kcal = Math.round(p * 4 + c * 4 + f * 9);

      previewEl.textContent = `${kcal} kcal • ${p}g P • ${c}g C • ${f}g F (${grams}g)`;
    }

    function addFoodFromLookup() {
      const foodIdx = parseInt(document.getElementById("select-food-item").value, 10) || 0;
      const grams = parseFloat(document.getElementById("input-food-grams").value);
      const targetMealId = parseInt(document.getElementById("select-target-meal").value, 10);

      if (Number.isNaN(grams) || grams <= 0) {
        showToast("Please enter a valid gram amount greater than 0.");
        return;
      }

      const food = FOOD_DATABASE[foodIdx];
      const meal = appState.meals.find((m) => m.id === targetMealId);
      if (!meal) return;

      const factor = grams / 100;
      const p = Math.round(food.p * factor * 10) / 10;
      const c = Math.round(food.c * factor * 10) / 10;
      const f = Math.round(food.f * factor * 10) / 10;

      meal.items.push({
        name: food.name,
        grams,
        p,
        c,
        f
      });

      renderMeals();
      renderModalMealItemsList();
      closeModal("food-modal");
      showToast(`Added ${grams}g ${food.name} to ${meal.title}.`);
    }

    function renderMeals() {
      const container = document.getElementById("meals-grid");
      if (!container) return;

      let grandKcal = 0;
      container.innerHTML = "";

      appState.meals.forEach((meal) => {
        let mealP = 0;
        let mealC = 0;
        let mealF = 0;

        const rowsHtml = meal.items
          .map((item) => {
            mealP += item.p;
            mealC += item.c;
            mealF += item.f;
            const itemKcal = Math.round(item.p * 4 + item.c * 4 + item.f * 9);

            return `
              <div class="py-2.5 flex items-center justify-between gap-3 text-xs sm:text-sm">
                <div class="min-w-0">
                  <p class="font-bold text-slate-900 truncate">${item.name}</p>
                  <p class="text-xs font-medium text-slate-500">${item.grams}g</p>
                </div>
                <div class="text-right shrink-0">
                  <p class="font-extrabold text-slate-900">${itemKcal} kcal</p>
                  <p class="text-[11px] font-semibold text-slate-500">
                    <span class="text-sky-700">${Math.round(item.p * 10) / 10}g P</span> ·
                    <span class="text-blue-700">${Math.round(item.c * 10) / 10}g C</span> ·
                    <span class="text-slate-700">${Math.round(item.f * 10) / 10}g F</span>
                  </p>
                </div>
              </div>
            `;
          })
          .join("");

        const mealKcal = Math.round(mealP * 4 + mealC * 4 + mealF * 9);
        grandKcal += mealKcal;

        const card = document.createElement("article");
        card.className = "surface-card rounded-3xl p-6 flex flex-col justify-between space-y-4";
        card.innerHTML = `
          <div>
            <div class="flex items-start justify-between gap-3 pb-3 border-b border-slate-200/80">
              <div>
                <h3 class="text-base sm:text-lg font-extrabold text-slate-900">${meal.title}</h3>
                <span class="text-xs font-bold text-sky-700">${meal.timing}</span>
              </div>
              <span class="px-3 py-1 rounded-full bg-slate-100 border border-slate-200 text-xs font-extrabold text-slate-900 shrink-0">
                ${mealKcal} kcal
              </span>
            </div>
            <div class="mt-2 divide-y divide-slate-200/60">
              ${rowsHtml}
            </div>
          </div>
          <div class="pt-3 border-t border-slate-200/80 flex items-center justify-between text-xs font-extrabold">
            <span class="text-sky-700">${Math.round(mealP)}g Protein</span>
            <span class="text-blue-700">${Math.round(mealC)}g Carbs</span>
            <span class="text-slate-700">${Math.round(mealF)}g Fats</span>
          </div>
        `;
        container.appendChild(card);
      });

      const totalEl = document.getElementById("meals-total-kcal");
      if (totalEl) {
        totalEl.textContent = `${grandKcal} kcal`;
      }
    }

    // =========================================================================
    // 5. 5-DAY PPLPA WORKOUT SPLIT & MANAGER
    // =========================================================================
    function renderWorkoutGrid() {
      const container = document.getElementById("workout-grid");
      if (!container) return;

      container.innerHTML = "";

      appState.workouts.forEach((day) => {
        const totalSets = day.exercises.reduce((acc, ex) => acc + ex.sets, 0);
        const itemsHtml = day.exercises
          .map(
            (ex) => `
              <li class="flex items-center justify-between gap-2 py-1 text-xs">
                <span class="font-medium text-slate-700 leading-snug">${ex.name}</span>
                <span class="font-extrabold text-sky-700 shrink-0">${ex.sets}x</span>
              </li>
            `
          )
          .join("");

        const card = document.createElement("article");
        card.className = "surface-card rounded-2xl p-5 flex flex-col justify-between space-y-4 border-t-4 border-t-sky-600";
        card.innerHTML = `
          <div>
            <div class="flex items-center justify-between gap-2 pb-2.5 mb-2.5 border-b border-slate-200/80">
              <span class="text-xs font-extrabold uppercase tracking-wider text-slate-500">${day.dayLabel}</span>
              <span class="px-2.5 py-0.5 rounded-full bg-sky-50 text-sky-700 border border-sky-200 text-[10px] font-extrabold">
                ${day.splitName}
              </span>
            </div>
            <ul class="divide-y divide-slate-100">
              ${itemsHtml}
            </ul>
          </div>
          <div class="pt-2.5 border-t border-slate-200/80 flex items-center justify-between text-[11px] font-bold text-slate-500">
            <span>${day.exercises.length} exercises</span>
            <span class="text-slate-900">${totalSets} sets</span>
          </div>
        `;
        container.appendChild(card);
      });
    }

    function populateWorkoutDaySelect() {
      const select = document.getElementById("select-workout-day");
      if (!select) return;
      const currentVal = select.value || "0";
      select.innerHTML = appState.workouts
        .map((d, idx) => `<option value="${idx}">${d.dayLabel} — ${d.splitName}</option>`)
        .join("");
      select.value = currentVal;
    }

    function renderWorkoutModalList() {
      const dayIdx = parseInt(document.getElementById("select-workout-day").value, 10) || 0;
      const listContainer = document.getElementById("modal-exercise-list");
      const dayObj = appState.workouts[dayIdx];
      if (!dayObj || !listContainer) return;

      listContainer.innerHTML = dayObj.exercises
        .map(
          (ex, exIdx) => `
            <div class="py-2.5 flex items-center justify-between gap-3 text-xs sm:text-sm">
              <span class="font-semibold text-slate-800">${ex.name}</span>
              <div class="flex items-center gap-2 shrink-0">
                <button
                  type="button"
                  onclick="adjustExerciseSets(${dayIdx}, ${exIdx}, -1)"
                  aria-label="Decrease sets for ${ex.name}"
                  class="w-7 h-7 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-800 font-extrabold"
                >-</button>
                <span class="w-8 text-center font-extrabold text-sky-700">${ex.sets}x</span>
                <button
                  type="button"
                  onclick="adjustExerciseSets(${dayIdx}, ${exIdx}, 1)"
                  aria-label="Increase sets for ${ex.name}"
                  class="w-7 h-7 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-800 font-extrabold"
                >+</button>
              </div>
            </div>
          `
        )
        .join("");
    }

    function adjustExerciseSets(dayIdx, exIdx, delta) {
      const dayObj = appState.workouts[dayIdx];
      if (!dayObj || !dayObj.exercises[exIdx]) return;
      dayObj.exercises[exIdx].sets = Math.max(1, Math.min(12, dayObj.exercises[exIdx].sets + delta));
      renderWorkoutModalList();
      renderWorkoutGrid();
    }

    function addExerciseToSelectedDay() {
      const dayIdx = parseInt(document.getElementById("select-workout-day").value, 10) || 0;
      const nameInput = document.getElementById("input-new-exercise-name");
      const setsInput = document.getElementById("input-new-exercise-sets");

      const exName = nameInput.value.trim();
      const exSets = Math.max(1, Math.min(12, parseInt(setsInput.value, 10) || 3));

      if (!exName) {
        showToast("Please enter an exercise name.");
        return;
      }

      appState.workouts[dayIdx].exercises.push({ name: exName, sets: exSets });
      nameInput.value = "";
      setsInput.value = "3";

      renderWorkoutModalList();
      renderWorkoutGrid();
      showToast(`Added "${exName}" (${exSets}x) to ${appState.workouts[dayIdx].dayLabel}.`);
    }

    // =========================================================================
    // 6. PLAYFUL MOUSE-REACTIVE THREE.JS 3D BACKGROUND SCULPTURE
    // =========================================================================
    function init3DBackground() {
      const canvas = document.getElementById("bg-3d-canvas");
      if (!canvas || typeof THREE === "undefined") return;

      let renderer;
      try {
        renderer = new THREE.WebGLRenderer({ canvas, alpha: true, antialias: true });
      } catch (err) {
        return;
      }

      const scene = new THREE.Scene();
      const camera = new THREE.PerspectiveCamera(
        50,
        window.innerWidth / Math.max(1, window.innerHeight),
        0.1,
        100
      );
      camera.position.set(0, 0, 14);

      renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));
      renderer.setSize(window.innerWidth, window.innerHeight);

      // Sculpture Group
      const sculptureGroup = new THREE.Group();
      scene.add(sculptureGroup);

      // Core Wireframe Icosahedron + Inner Glowing Knot
      const outerGeo = new THREE.IcosahedronGeometry(3.2, 1);
      const outerMat = new THREE.MeshStandardMaterial({
        color: 0x0284c7,
        wireframe: true,
        transparent: true,
        opacity: 0.24,
        roughness: 0.3,
        metalness: 0.2
      });
      const outerMesh = new THREE.Mesh(outerGeo, outerMat);
      sculptureGroup.add(outerMesh);

      const knotGeo = new THREE.TorusKnotGeometry(1.55, 0.36, 96, 16);
      const knotMat = new THREE.MeshStandardMaterial({
        color: 0x0ea5e9,
        emissive: 0x0284c7,
        emissiveIntensity: 0.12,
        roughness: 0.25,
        metalness: 0.4,
        transparent: true,
        opacity: 0.32
      });
      const knotMesh = new THREE.Mesh(knotGeo, knotMat);
      sculptureGroup.add(knotMesh);

      // Orbiting Playful Nodes
      const orbitNodes = [];
      const nodeGeo = new THREE.OctahedronGeometry(0.32, 0);
      for (let i = 0; i < 8; i++) {
        const nodeMat = new THREE.MeshStandardMaterial({
          color: i % 2 === 0 ? 0x0284c7 : 0x334155,
          emissive: 0x0284c7,
          emissiveIntensity: 0.08,
          roughness: 0.3,
          transparent: true,
          opacity: 0.42
        });
        const node = new THREE.Mesh(nodeGeo, nodeMat);
        const angle = (i / 8) * Math.PI * 2;
        const radius = 4.6 + (i % 2) * 0.85;
        node.userData = { angle, radius, speed: 0.008 + (i % 3) * 0.003, yOffset: ((i % 5) - 2) * 0.65 };
        sculptureGroup.add(node);
        orbitNodes.push(node);
      }

      // Soft Lighting suited for Light Theme
      const ambientLight = new THREE.AmbientLight(0xffffff, 1.1);
      scene.add(ambientLight);

      const keyLight = new THREE.DirectionalLight(0x38bdf8, 1.3);
      keyLight.position.set(6, 8, 10);
      scene.add(keyLight);

      const rimLight = new THREE.DirectionalLight(0x0284c7, 0.8);
      rimLight.position.set(-8, -6, 6);
      scene.add(rimLight);

      // Pointer tracking for playful tilt, scale, and glow response
      let targetPointerX = 0;
      let targetPointerY = 0;
      let hoverProximity = 0;
      let scrollProgress = 0;

      function updateScrollProgress() {
        const maxScroll = Math.max(1, document.documentElement.scrollHeight - window.innerHeight);
        scrollProgress = Math.min(1, Math.max(0, window.scrollY / maxScroll));
      }

      window.addEventListener("scroll", updateScrollProgress, { passive: true });
      updateScrollProgress();

      window.addEventListener("pointermove", (e) => {
        const nx = (e.clientX / Math.max(1, window.innerWidth)) * 2 - 1;
        const ny = -((e.clientY / Math.max(1, window.innerHeight)) * 2 - 1);
        targetPointerX = nx;
        targetPointerY = ny;

        const dist = Math.hypot(nx, ny);
        hoverProximity = Math.max(0, 1 - dist / 1.15);
      });

      window.addEventListener("pointerleave", () => {
        targetPointerX = 0;
        targetPointerY = 0;
        hoverProximity = 0;
      });

      let currentScale = 1;

      function animateSculpture() {
        requestAnimationFrame(animateSculpture);

        // Base spin + scroll & pointer tilt
        outerMesh.rotation.y += 0.004 + hoverProximity * 0.012;
        outerMesh.rotation.x += 0.002;
        knotMesh.rotation.x -= 0.006 + hoverProximity * 0.015;
        knotMesh.rotation.y += 0.008;

        sculptureGroup.rotation.y += (targetPointerX * 0.65 + scrollProgress * 1.4 - sculptureGroup.rotation.y) * 0.06;
        sculptureGroup.rotation.x += (-targetPointerY * 0.55 + scrollProgress * 0.7 - sculptureGroup.rotation.x) * 0.06;
        sculptureGroup.position.y += ((0.5 - scrollProgress) * 2.4 - sculptureGroup.position.y) * 0.06;

        // Playful scale & glow when pointer approaches
        const desiredScale = 1 + hoverProximity * 0.16;
        currentScale += (desiredScale - currentScale) * 0.08;
        sculptureGroup.scale.setScalar(currentScale);

        knotMat.emissiveIntensity = 0.1 + hoverProximity * 0.45;
        outerMat.opacity = 0.22 + hoverProximity * 0.22;

        // Orbiting nodes dance smoothly
        orbitNodes.forEach((node) => {
          node.userData.angle += node.userData.speed * (1 + hoverProximity * 1.4);
          const a = node.userData.angle;
          const r = node.userData.radius + hoverProximity * 0.45;
          node.position.x = Math.cos(a) * r;
          node.position.z = Math.sin(a) * r;
          node.position.y = node.userData.yOffset + Math.sin(a * 2) * 0.45;
          node.rotation.x += 0.02;
          node.rotation.y += 0.025;
        });

        renderer.render(scene, camera);
      }

      animateSculpture();

      window.addEventListener("resize", () => {
        camera.aspect = window.innerWidth / Math.max(1, window.innerHeight);
        camera.updateProjectionMatrix();
        renderer.setSize(window.innerWidth, window.innerHeight);
      });
    }

    // =========================================================================
    // 6B. LEFT & RIGHT SIDE-FLANKING 3D SCULPTURES (MOUSE + SCROLL REACTIVE)
    // =========================================================================
    function initSide3DShapes() {
      if (typeof THREE === "undefined") return;

      const configs = [
        { canvasId: "left-3d-canvas", side: -1, color: 0x0284c7, accent: 0x2563eb },
        { canvasId: "right-3d-canvas", side: 1, color: 0x0ea5e9, accent: 0x334155 }
      ];

      let pointerX = 0;
      let pointerY = 0;
      let scrollRatio = 0;

      const onPointerMove = (e) => {
        pointerX = (e.clientX / Math.max(1, window.innerWidth)) * 2 - 1;
        pointerY = -((e.clientY / Math.max(1, window.innerHeight)) * 2 - 1);
      };

      const onScroll = () => {
        const maxScroll = Math.max(1, document.documentElement.scrollHeight - window.innerHeight);
        scrollRatio = Math.min(1, Math.max(0, window.scrollY / maxScroll));
      };

      window.addEventListener("pointermove", onPointerMove, { passive: true });
      window.addEventListener("scroll", onScroll, { passive: true });
      onScroll();

      configs.forEach((cfg) => {
        const canvas = document.getElementById(cfg.canvasId);
        if (!canvas) return;

        let renderer;
        try {
          renderer = new THREE.WebGLRenderer({ canvas, alpha: true, antialias: true });
        } catch (err) {
          return;
        }

        const width = 148;
        const height = 440;
        renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));
        renderer.setSize(width, height);

        const scene = new THREE.Scene();
        const camera = new THREE.PerspectiveCamera(45, width / height, 0.1, 60);
        camera.position.set(0, 0, 9.5);

        const ambient = new THREE.AmbientLight(0xffffff, 1.15);
        scene.add(ambient);
        const dirLight = new THREE.DirectionalLight(0x38bdf8, 1.2);
        dirLight.position.set(cfg.side * 4, 6, 8);
        scene.add(dirLight);

        const group = new THREE.Group();
        scene.add(group);

        // Top & Bottom geometric 3D pieces along each side rail
        const topShape =
          cfg.side === -1
            ? new THREE.Mesh(
                new THREE.OctahedronGeometry(1.15, 0),
                new THREE.MeshStandardMaterial({
                  color: cfg.color,
                  wireframe: true,
                  transparent: true,
                  opacity: 0.42
                })
              )
            : new THREE.Mesh(
                new THREE.DodecahedronGeometry(1.15, 0),
                new THREE.MeshStandardMaterial({
                  color: cfg.color,
                  wireframe: true,
                  transparent: true,
                  opacity: 0.42
                })
              );
        topShape.position.set(0, 1.85, 0);
        group.add(topShape);

        const bottomShape = new THREE.Mesh(
          new THREE.TorusGeometry(0.92, 0.24, 14, 32),
          new THREE.MeshStandardMaterial({
            color: cfg.accent,
            roughness: 0.3,
            metalness: 0.25,
            transparent: true,
            opacity: 0.34
          })
        );
        bottomShape.position.set(0, -1.85, 0);
        group.add(bottomShape);

        function renderSide() {
          requestAnimationFrame(renderSide);

          const sideFocus = cfg.side === -1 ? Math.max(0, -pointerX) : Math.max(0, pointerX);
          const scaleBoost = 1 + sideFocus * 0.2;

          topShape.rotation.x += 0.008 + sideFocus * 0.015;
          topShape.rotation.y += 0.011;
          bottomShape.rotation.x -= 0.009;
          bottomShape.rotation.y += 0.012 + sideFocus * 0.015;

          group.rotation.y += (pointerX * 0.55 + scrollRatio * 1.8 - group.rotation.y) * 0.07;
          group.rotation.x += (-pointerY * 0.45 + scrollRatio * 0.9 - group.rotation.x) * 0.07;
          group.position.y += ((0.5 - scrollRatio) * 2.2 - group.position.y) * 0.07;
          group.scale.setScalar(scaleBoost);

          renderer.render(scene, camera);
        }

        renderSide();
      });
    }

    // =========================================================================
    // 7. SAFE INITIALIZATION AFTER DOM LOAD
    // =========================================================================
    window.addEventListener("DOMContentLoaded", () => {
      renderProfile();
      initMacroChart();
      recalculateAndRenderMacros();
      renderMeals();
      renderWorkoutGrid();
      init3DBackground();
      initSide3DShapes();
    });
  </script>
</body>
</html>
