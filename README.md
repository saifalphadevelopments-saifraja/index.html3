<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>SF Alpha Developments ERP v2.0 Enterprise — CEO Saif Liaquat</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    * {
      font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Arial, sans-serif;
      box-sizing: border-box;
    }
    html, body {
      margin: 0;
      padding: 0;
      max-width: 100vw;
      overflow-x: hidden;
      background-color: #f1f5f9;
      color: #0f172a;
    }
    .alpha-grad {
      background: linear-gradient(135deg, #0284c7 0%, #0d9488 55%, #15803d 100%);
    }
    .alpha-card {
      background: #ffffff;
      border: 1px solid #e2e8f0;
      border-radius: 1rem;
      box-shadow: 0 1px 3px rgba(15, 23, 42, 0.06);
    }
    .doc-sheet {
      background: #ffffff;
      border: 1px solid #cbd5e1;
      border-radius: 1rem;
      box-shadow: 0 10px 25px -5px rgba(15, 23, 42, 0.08);
    }
    .custom-scroll::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    .custom-scroll::-webkit-scrollbar-thumb {
      background: #cbd5e1;
      border-radius: 9999px;
    }
    @media print {
      .no-print {
        display: none !important;
      }
      body {
        background: #ffffff !important;
      }
      .doc-sheet {
        box-shadow: none !important;
        border: 1px solid #94a3b8 !important;
      }
    }
  </style>
</head>
<body class="min-h-screen flex flex-col">
  <div id="toast-banner" class="no-print fixed bottom-5 right-5 z-50 hidden max-w-sm rounded-xl bg-slate-900 text-white px-4 py-3 text-xs font-bold shadow-2xl border border-slate-700"></div>
  <div id="app" class="flex-1 flex flex-col">
    <div style="padding: 32px; text-align: center; font-weight: 700; color: #0f172a;">
      Loading SF Alpha Developments ERP v2.0 Enterprise...
    </div>
  </div>

  <!-- Switch User / Staff & Client ID Login Modal -->
  <div id="auth-modal" class="no-print fixed inset-0 z-50 hidden bg-slate-950/60 flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-2xl w-full p-6 sm:p-7 border border-slate-200 shadow-2xl space-y-5 max-h-[92vh] overflow-y-auto custom-scroll">
      <div class="flex items-start justify-between gap-4 border-b border-slate-100 pb-4">
        <div>
          <span class="px-2.5 py-0.5 rounded-full bg-emerald-100 text-emerald-900 text-[10px] font-black uppercase tracking-wider">Staff & Client ID Gate</span>
          <h2 class="text-xl font-black text-slate-900 mt-1">Sign In / Switch ID — SF Alpha ERP</h2>
          <p class="text-xs text-slate-500 mt-0.5">Authenticate with Staff ID, Client ID, or Email + Password.</p>
        </div>
        <button type="button" onclick="closeAuthModal()" class="px-3 py-1.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-extrabold text-xs cursor-pointer">✕ Close</button>
      </div>

      <div id="auth-error-box" class="hidden p-3 rounded-xl bg-rose-50 border border-rose-200 text-rose-800 text-xs font-bold"></div>

      <form onsubmit="handleAuthModalSubmit(event)" class="grid grid-cols-1 sm:grid-cols-3 gap-3 text-xs">
        <div>
          <label class="font-bold text-slate-700 block mb-1">Staff / Client ID or Email</label>
          <input id="modal-login-id" type="text" required placeholder="CEO-001 or CLT-201" class="w-full px-3 py-2 rounded-xl border border-slate-300 font-bold text-slate-900" />
        </div>
        <div>
          <label class="font-bold text-slate-700 block mb-1">Password</label>
          <input id="modal-login-pass" type="password" required placeholder="Password" class="w-full px-3 py-2 rounded-xl border border-slate-300 font-bold text-slate-900" />
        </div>
        <div class="flex items-end">
          <button type="submit" class="w-full py-2 px-4 rounded-xl alpha-grad text-white font-black shadow cursor-pointer">
            🔐 Sign In Now
          </button>
        </div>
      </form>

      <div class="space-y-2 text-xs">
        <div class="font-black text-slate-800">One-Click Fill Staff & Client IDs:</div>
        <div id="modal-quick-accounts" class="grid grid-cols-1 sm:grid-cols-2 gap-2.5"></div>
      </div>
    </div>
  </div>

  <!-- Team & WhatsApp Multi-User Sync Modal -->
  <div id="sync-modal" class="no-print fixed inset-0 z-50 hidden bg-slate-950/60 flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-xl w-full p-6 border border-slate-200 shadow-2xl space-y-4 text-xs">
      <div class="flex items-start justify-between gap-3 border-b border-slate-100 pb-3">
        <div>
          <span class="px-2.5 py-0.5 rounded-full bg-sky-100 text-sky-900 text-[10px] font-black uppercase">WhatsApp & Multi-Device Sync</span>
          <h2 class="text-lg font-black text-slate-900 mt-1">Share Live ERP Link on WhatsApp</h2>
          <p class="text-slate-500 mt-0.5">Generates a proper HTTPS web link (never raw HTML code) so staff & clients open it in one tap.</p>
        </div>
        <button type="button" onclick="closeSyncModal()" class="px-3 py-1.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-extrabold cursor-pointer">✕ Close</button>
      </div>

      <div class="p-3.5 rounded-2xl bg-amber-50 border border-amber-200 space-y-2">
        <div class="font-black text-amber-950">Hosted Live Web URL (GitHub Pages / Domain)</div>
        <p class="text-[11px] text-amber-900">To prevent WhatsApp from sending an HTML file attachment, host this file on GitHub Pages and confirm your HTTPS URL below:</p>
        <input id="hosted-url-input" type="url" value="" onchange="state.hostedBaseUrl=this.value.trim(); persistState();" placeholder="https://yourusername.github.io/sf-alpha-erp/index2.html" class="w-full px-3 py-2 rounded-xl border border-amber-300 bg-white font-mono text-[11px] font-bold text-slate-900" />
      </div>

      <div class="p-4 rounded-2xl bg-slate-50 border border-slate-200 space-y-2.5">
        <div class="font-black text-slate-900">1. Send Direct Clickable Link via WhatsApp</div>
        <div class="flex flex-wrap gap-2">
          <button type="button" onclick="shareDirectlyToWhatsApp()" class="px-4 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-black cursor-pointer">
            📲 Send Link to WhatsApp
          </button>
          <button type="button" onclick="copyWorkspaceShareLink()" class="px-4 py-2 rounded-xl bg-slate-900 text-white font-black cursor-pointer">
            📋 Copy Clean Web Link
          </button>
          <button type="button" onclick="downloadWorkspaceFile()" class="px-4 py-2 rounded-xl alpha-grad text-white font-black cursor-pointer">
            ⬇️ Backup (.json)
          </button>
        </div>
      </div>

      <div class="p-4 rounded-2xl bg-emerald-50/60 border border-emerald-200 space-y-2.5">
        <div class="font-black text-slate-900">2. Load Workspace Backup Received from Team</div>
        <label class="inline-block px-4 py-2 rounded-xl bg-emerald-700 hover:bg-emerald-800 text-white font-black cursor-pointer">
          📂 Upload Team Workspace (.json)
          <input type="file" accept=".json,application/json" class="hidden" onchange="importWorkspaceFile(this)" />
        </label>
      </div>
    </div>
  </div>

  <!-- Printable Document / BOQ / NOC Modal -->
  <div id="print-modal" class="fixed inset-0 z-50 hidden bg-slate-950/65 flex items-center justify-center p-4">
    <div class="bg-slate-100 rounded-3xl max-w-4xl w-full p-5 sm:p-6 border border-slate-300 shadow-2xl space-y-4 max-h-[92vh] overflow-y-auto custom-scroll">
      <div class="no-print flex flex-wrap items-center justify-between gap-2 bg-white px-4 py-3 rounded-2xl border border-slate-200">
        <div class="font-black text-sm text-slate-900">Official Print / PDF Preview</div>
        <div class="flex items-center gap-2">
          <button type="button" onclick="window.print()" class="px-4 py-2 rounded-xl alpha-grad text-white font-black text-xs cursor-pointer">🖨️ Print / Save PDF</button>
          <button type="button" onclick="closePrintModal()" class="px-3 py-2 rounded-xl bg-slate-200 hover:bg-slate-300 text-slate-800 font-extrabold text-xs cursor-pointer">Close</button>
        </div>
      </div>
      <div id="print-modal-body"></div>
    </div>
  </div>

  <script>
    window.onerror = function (msg, url, lineNo) {
      var appEl = document.getElementById('app');
      if (appEl) {
        appEl.innerHTML = '<div style="padding:24px;margin:20px;background:#fef2f2;border:2px solid #ef4444;border-radius:12px;color:#991b1b;font-family:sans-serif;">' +
          '<strong>ERP Startup Notice:</strong> ' + msg + ' (Line ' + lineNo + ')<br><br>' +
          '<button onclick="localStorage.clear(); location.reload();" style="padding:10px 16px;background:#0f172a;color:#fff;border:none;border-radius:8px;font-weight:bold;cursor:pointer;">Reset & Reload ERP</button>' +
          '</div>';
      }
      return false;
    };

    var ERP_STORAGE_KEY = 'sf_alpha_erp_v200_saif_liaquat';

    function escapeHtml(str) {
      return String(str == null ? '' : str)
        .replace(/&/g, '&')
        .replace(/</g, '<')
        .replace(/>/g, '>')
        .replace(/"/g, '"');
    }

    function alphaEmblemSvg(size) {
      size = size || 44;
      return '<div class="inline-flex items-center gap-2.5 select-none">' +
        '<svg width="' + size + '" height="' + size + '" viewBox="0 0 120 120" fill="none" xmlns="http://www.w3.org/2000/svg" class="shrink-0">' +
        '<defs>' +
        '<linearGradient id="sfAlphaGrad" x1="15" y1="15" x2="105" y2="105" gradientUnits="userSpaceOnUse">' +
        '<stop offset="0%" stop-color="#0284c7" />' +
        '<stop offset="55%" stop-color="#0d9488" />' +
        '<stop offset="100%" stop-color="#15803d" />' +
        '</linearGradient>' +
        '</defs>' +
        '<path d="M36 18V102M84 18V102M18 36H102M18 84H102" stroke="url(#sfAlphaGrad)" stroke-width="11" stroke-linecap="round" />' +
        '<path d="M36 56L60 34L84 56" stroke="url(#sfAlphaGrad)" stroke-width="9" stroke-linecap="round" stroke-linejoin="round" />' +
        '<path d="M48 84V64H72V84" stroke="url(#sfAlphaGrad)" stroke-width="8" stroke-linecap="round" stroke-linejoin="round" />' +
        '</svg>' +
        '<div class="leading-tight text-left">' +
        '<div class="text-[11px] font-black tracking-wider text-sky-700">SF ALPHA</div>' +
        '<div class="text-[9px] font-extrabold tracking-widest text-emerald-700 uppercase">DEVELOPMENTS</div>' +
        '</div>' +
        '</div>';
    }

    function formatPKR(amount) {
      var num = Number(amount || 0);
      if (isNaN(num)) return 'PKR 0';
      return 'PKR ' + Math.round(num).toLocaleString('en-US');
    }

    function formatShortPKR(amount) {
      var num = Number(amount || 0);
      var abs = Math.abs(num);
      var sign = num < 0 ? '-' : '';
      if (abs >= 10000000) return sign + 'PKR ' + (abs / 10000000).toFixed(2) + ' Cr';
      if (abs >= 100000) return sign + 'PKR ' + (abs / 100000).toFixed(2) + ' Lac';
      return sign + formatPKR(abs);
    }

    function showToast(msg) {
      var el = document.getElementById('toast-banner');
      if (!el) return;
      el.textContent = msg;
      el.classList.remove('hidden');
      clearTimeout(window.__sfToastTimer);
      window.__sfToastTimer = setTimeout(function () {
        el.classList.add('hidden');
      }, 3400);
    }

    var DEPT_TABS = {
      CEO: ['dashboard', 'client_portal', 'crm_sales', 'marketing', 'estimation_boq', 'rates_vendors', 'inventory_property', 'doc_editor', 'social_studio', 'hr_noc'],
      Client: ['client_portal'],
      HR: ['hr_noc'],
      Sales: ['crm_sales', 'client_portal', 'inventory_property'],
      Marketing: ['marketing', 'social_studio'],
      Constructions: ['estimation_boq', 'rates_vendors', 'inventory_property', 'client_portal'],
      Finance: ['rates_vendors', 'inventory_property'],
      Suppliers: ['rates_vendors'],
      Vendor: ['rates_vendors'],
      Legal: ['doc_editor']
    };

    var ALL_TABS = [
      { id: 'dashboard', label: 'CEO KPI & Activity Hub' },
      { id: 'client_portal', label: 'Client Department & Transparency' },
      { id: 'crm_sales', label: 'CRM & Sales' },
      { id: 'marketing', label: 'Marketing' },
      { id: 'estimation_boq', label: 'Constructions & BOQ' },
      { id: 'rates_vendors', label: 'Finance, Rates & Vendors' },
      { id: 'inventory_property', label: 'Property & Inventory' },
      { id: 'doc_editor', label: '1-Click Doc & Legal Editor' },
      { id: 'social_studio', label: 'Social & 2D/3D Studio' },
      { id: 'hr_noc', label: 'HR Admin, Staff IDs & NOC' }
    ];

    // Clean, unambiguous floor names (eliminates "G + G+1" confusion)
    var FLOOR_OPTIONS = [
      'Basement 4', 'Basement 3', 'Basement 2', 'Basement 1',
      'Ground Floor', '1st Floor', '2nd Floor', '3rd Floor', '4th Floor', '5th Floor',
      '6th Floor', '7th Floor', '8th Floor', '9th Floor', '10th Floor',
      '11th Floor', '12th Floor', '13th Floor', '14th Floor', '15th Floor',
      '16th Floor', '17th Floor', '18th Floor', '19th Floor', '20th Floor'
    ];

    function formatFloorSummary(floors) {
      if (!floors || !floors.length) return 'None';
      var count = floors.length;
      var storeyTag = count === 1 ? 'Single Storey' : count === 2 ? 'Double Storey (G+1)' : count === 3 ? 'Triple Storey (G+2)' : count + ' Floors';
      return storeyTag + ' [' + floors.join(' + ') + ']';
    }

    var AREA_UNITS = ['Marla (225 sq.ft)', 'Marla (250 sq.ft)', 'Marla (272.25 sq.ft)', 'Kanal', 'Sq.Ft', 'Sq.Yd', 'Sq.M'];
    var MEASURE_UNITS = ['Bags', 'Tons', 'CFT', 'Sq.Ft', 'RFT', 'Nos', 'Man-Days', 'Hours'];

    var PLOT_SIZE_PRESETS = [];
    (function () {
      for (var m = 2; m <= 19; m++) {
        PLOT_SIZE_PRESETS.push({ id: 'm-' + m, label: m + ' Marla', value: m, unit: 'Marla (225 sq.ft)' });
      }
      for (var k = 1; k <= 10; k++) {
        PLOT_SIZE_PRESETS.push({ id: 'k-' + k, label: k + ' Kanal (' + (k * 20) + ' Marla)', value: k, unit: 'Kanal' });
      }
    })();

    var AUTO_BOQ_PRESETS = {
      residential: [
        { id: 'res-lg3', label: 'Residential: LG-3 (3 Basements + Ground)', marla: 10, unit: 'Marla (225 sq.ft)', floors: ['Basement 3', 'Basement 2', 'Basement 1', 'Ground Floor'] },
        { id: 'res-lg2', label: 'Residential: LG-2 (2 Basements + Ground)', marla: 10, unit: 'Marla (225 sq.ft)', floors: ['Basement 2', 'Basement 1', 'Ground Floor'] },
        { id: 'res-lg1', label: 'Residential: LG-1 (1 Basement + Ground)', marla: 10, unit: 'Marla (225 sq.ft)', floors: ['Basement 1', 'Ground Floor'] },
        { id: 'res-g',   label: 'Residential: G (Single Storey — Ground Only)', marla: 5, unit: 'Marla (225 sq.ft)', floors: ['Ground Floor'] },
        { id: 'res-g1',  label: 'Residential: G+1 (Double Storey — Ground + 1st)', marla: 5, unit: 'Marla (225 sq.ft)', floors: ['Ground Floor', '1st Floor'] },
        { id: 'res-g2',  label: 'Residential: G+2 (Triple Storey — Ground + 2 Floors)', marla: 10, unit: 'Marla (225 sq.ft)', floors: ['Ground Floor', '1st Floor', '2nd Floor'] },
        { id: 'res-g3',  label: 'Residential: G+3 (4 Floors — Ground + 3 Floors)', marla: 10, unit: 'Marla (225 sq.ft)', floors: ['Ground Floor', '1st Floor', '2nd Floor', '3rd Floor'] }
      ],
      commercial: [
        { id: 'com-lg4', label: 'Commercial: LG-4 (4 Basements + Ground)', marla: 20, unit: 'Marla (225 sq.ft)', floors: ['Basement 4', 'Basement 3', 'Basement 2', 'Basement 1', 'Ground Floor'] },
        { id: 'com-lg3', label: 'Commercial: LG-3 (3 Basements + Ground)', marla: 20, unit: 'Marla (225 sq.ft)', floors: ['Basement 3', 'Basement 2', 'Basement 1', 'Ground Floor'] },
        { id: 'com-lg2', label: 'Commercial: LG-2 (2 Basements + Ground)', marla: 20, unit: 'Marla (225 sq.ft)', floors: ['Basement 2', 'Basement 1', 'Ground Floor'] },
        { id: 'com-lg1', label: 'Commercial: LG-1 (1 Basement + Ground)', marla: 20, unit: 'Marla (225 sq.ft)', floors: ['Basement 1', 'Ground Floor'] },
        { id: 'com-g',   label: 'Commercial: G (Single Floor Ground Plaza)', marla: 10, unit: 'Marla (225 sq.ft)', floors: ['Ground Floor'] }
      ]
    };
    (function () {
      for (var n = 1; n <= 20; n++) {
        var fls = ['Ground Floor'];
        for (var j = 1; j <= n; j++) {
          var suffix = j === 1 ? 'st' : j === 2 ? 'nd' : j === 3 ? 'rd' : 'th';
          fls.push(j + suffix + ' Floor');
        }
        AUTO_BOQ_PRESETS.commercial.push({
          id: 'com-g' + n,
          label: 'Commercial: G+' + n + ' (' + (n + 1) + ' Floors Total)',
          marla: n >= 8 ? 40 : 20,
          unit: 'Marla (225 sq.ft)',
          floors: fls
        });
      }
    })();

    function areaToSqFt(value, unit) {
      var v = Number(value || 0);
      var u = String(unit || '');
      if (u.indexOf('225') !== -1) return v * 225;
      if (u.indexOf('250') !== -1) return v * 250;
      if (u.indexOf('272.25') !== -1) return v * 272.25;
      if (u === 'Kanal') return v * 4500;
      if (u === 'Sq.Yd') return v * 9;
      if (u === 'Sq.M') return v * 10.7639;
      return v;
    }

    function getLedgerRate(code, fallback) {
      if (typeof state !== 'undefined' && state && Array.isArray(state.rates)) {
        for (var i = 0; i < state.rates.length; i++) {
          if (state.rates[i].code === code && Number(state.rates[i].rate) > 0) {
            return Number(state.rates[i].rate);
          }
        }
      }
      return fallback;
    }

    // Calibrated engineering ratios: footprint items (excavation/foundation) apply once, superstructure scales accurately per floor
    function generateCalibratedBoqLines(plotSqFt, floorsArr, mode) {
      mode = mode || 'grey';
      var list = Array.isArray(floorsArr) && floorsArr.length ? floorsArr : ['Ground Floor'];
      var totalFloors = list.length;
      var basementCount = list.filter(function (f) { return f.indexOf('Basement') !== -1; }).length;
      var footprintSqFt = Math.max(450, plotSqFt * 0.72);
      var coveredArea = Math.round(footprintSqFt * totalFloors);

      var cemRate = getLedgerRate('MAT-CEM', 1380);
      var stlRate = getLedgerRate('MAT-STL', 256000);
      var brkRate = getLedgerRate('MAT-BRK', 22);
      var sndRate = getLedgerRate('MAT-SND', 85);
      var crshRate = getLedgerRate('MAT-CRSH', 145);

      // Excavation & foundation depend on plot footprint + basement depth (not upper floors)
      var excavationCft = Math.round(footprintSqFt * (3.5 + basementCount * 9.5));
      var foundationCft = Math.round(footprintSqFt * (1.35 + basementCount * 0.65));

      var lines = [
        { trade: 'Excavation, Earthwork & Termite Proofing (Footprint)', qty: excavationCft, unit: 'CFT', rate: 65 },
        { trade: 'Foundation PCC & RCC Raft/Footings (1:4:8 / 1:2:4)', qty: foundationCft, unit: 'CFT', rate: 410 },
        { trade: 'OPC Cement (Foundation, Masonry, RCC Slabs & Plaster)', qty: Math.round(coveredArea * 0.42), unit: 'Bags', rate: cemRate },
        { trade: 'Grade-60 Deformed Steel Bars (60G)', qty: Number(((coveredArea * 3.6) / 1000).toFixed(2)), unit: 'Tons', rate: stlRate },
        { trade: 'First Class Clay Bricks (Awwal Masonry)', qty: Math.round(coveredArea * 24), unit: 'Nos', rate: brkRate },
        { trade: 'Chenab / Ravi Construction Sand', qty: Math.round(coveredArea * 0.85), unit: 'CFT', rate: sndRate },
        { trade: 'Margalla Bajri / Crush', qty: Math.round(coveredArea * 0.70), unit: 'CFT', rate: crshRate },
        { trade: 'Grey Structure Labour, Shuttering & MEP Conduits', qty: coveredArea, unit: 'Sq.Ft', rate: 880 }
      ];

      if (mode === 'turnkey') {
        lines.push({ trade: 'Luxury Turnkey Finishing (Tiles, Woodwork, Paint & Fixtures)', qty: coveredArea, unit: 'Sq.Ft', rate: 2350 });
      }
      return lines;
    }

    function syncBoqFromCurrentInputs(toastMsg) {
      var est = state.estimator;
      var plotSqFt = areaToSqFt(est.areaValue, est.areaUnit);
      var mode = est.buildMode || 'grey';
      est.boqLines = generateCalibratedBoqLines(plotSqFt, est.floors, mode);
      persistState();
      if (toastMsg) showToast(toastMsg);
      renderApp();
    }

    function handleBuildModeChange(modeVal) {
      state.estimator.buildMode = modeVal;
      syncBoqFromCurrentInputs('Switched to ' + (modeVal === 'turnkey' ? 'Luxury Turnkey' : 'Grey Structure'));
    }

    function handleSendCostToDocEditor() {
      var est = state.estimator;
      var modeLabel = (est.buildMode || 'grey') === 'turnkey' ? 'Luxury Turnkey' : 'Grey Structure';
      state.docEditor.subject = 'Construction Proposal — ' + est.projectTitle;
      state.docEditor.briefSummary = 'Prepared for ' + est.projectTitle + ' (' + est.areaValue + ' ' + est.areaUnit + ', ' + formatFloorSummary(est.floors) + ', Mode: ' + modeLabel + '). Total estimated project value: ' + formatPKR(computeEstimation().grandTotal) + '.';
      state.activeTab = 'doc_editor';
      logActivity('Sent BOQ to Doc Editor', est.projectTitle);
      persistState();
      showToast('Estimation synced to 1-Click Doc Editor');
      renderApp();
    }

    function applyPlotSizePreset(presetId) {
      var found = null;
      for (var i = 0; i < PLOT_SIZE_PRESETS.length; i++) {
        if (PLOT_SIZE_PRESETS[i].id === presetId) { found = PLOT_SIZE_PRESETS[i]; break; }
      }
      if (!found) return;
      state.estimator.areaValue = found.value;
      state.estimator.areaUnit = found.unit;
      state.estimator.overheadPct = 5;
      state.estimator.profitPct = 10;
      state.estimator.taxPct = 0;
      logActivity('Selected Plot Size', found.label);
      syncBoqFromCurrentInputs('BOQ updated for ' + found.label);
    }

    function applyAutoBoqPreset(presetId) {
      var all = AUTO_BOQ_PRESETS.residential.concat(AUTO_BOQ_PRESETS.commercial);
      var found = null;
      for (var i = 0; i < all.length; i++) {
        if (all[i].id === presetId) { found = all[i]; break; }
      }
      if (!found) return;
      if (!state.estimator.areaValue || state.estimator.areaValue <= 0) {
        state.estimator.areaValue = found.marla;
        state.estimator.areaUnit = found.unit;
      }
      state.estimator.floors = found.floors.slice();
      state.estimator.selectedFloorPreset = presetId;
      state.estimator.overheadPct = 5;
      state.estimator.profitPct = 10;
      state.estimator.taxPct = 0;
      logActivity('Applied Auto-BOQ Preset', state.estimator.areaValue + ' ' + state.estimator.areaUnit + ' • ' + found.label);
      syncBoqFromCurrentInputs('Recalculated BOQ: ' + formatFloorSummary(found.floors));
    }

    function toggleFloorOption(fl) {
      var arr = state.estimator.floors;
      var idx = arr.indexOf(fl);
      if (idx >= 0) {
        if (arr.length > 1) arr.splice(idx, 1);
      } else {
        arr.push(fl);
      }
      // Keep floors in logical architectural order
      arr.sort(function (a, b) {
        return FLOOR_OPTIONS.indexOf(a) - FLOOR_OPTIONS.indexOf(b);
      });
      state.estimator.selectedFloorPreset = '';
      syncBoqFromCurrentInputs('Recalculated for ' + formatFloorSummary(arr));
    }

    function defaultState() {
      var ceoPhoto = 'https://placehold.co/112x112/0f172a/ffffff?text=SL';
      var defaultPlotSqFt = areaToSqFt(5, 'Marla (225 sq.ft)');
      var defaultFloors = ['Ground Floor', '1st Floor'];
      return {
        activeTab: 'dashboard',
        hostedBaseUrl: 'https://sfalphadevelopments.github.io/erp/index2.html',
        activeUser: {
          userId: 'CEO-001',
          name: 'Saif Liaquat',
          email: 'ceo@sfalpha.pk',
          role: 'CEO_SUPER_ADMIN',
          roleLabel: 'CEO Super Admin',
          dept: 'CEO',
          photoUrl: ceoPhoto
        },
        users: [
          { userId: 'CEO-001', name: 'Saif Liaquat', email: 'ceo@sfalpha.pk', password: 'saif123', role: 'CEO_SUPER_ADMIN', roleLabel: 'CEO Super Admin', dept: 'CEO', photoUrl: ceoPhoto },
          { userId: 'CLT-201', name: 'Iftekhar Ahmed Abbasi', email: 'client@sfalpha.pk', password: 'client123', role: 'CLIENT_PORTAL', roleLabel: 'Verified Client', dept: 'Client', photoUrl: 'https://placehold.co/80x80/0284c7/ffffff?text=IA' },
          { userId: 'HR-002', name: 'Ayesha Siddiq', email: 'hr@sfalpha.pk', password: 'hr123', role: 'HR_ADMIN', roleLabel: 'HR Admin', dept: 'HR', photoUrl: 'https://placehold.co/80x80/15803d/ffffff?text=AS' },
          { userId: 'SAL-101', name: 'Bilal Tariq', email: 'sales@sfalpha.pk', password: 'sales123', role: 'STAFF', roleLabel: 'Sales Executive', dept: 'Sales', photoUrl: 'https://placehold.co/80x80/0d9488/ffffff?text=BT' },
          { userId: 'MKT-102', name: 'Hina Zubair', email: 'marketing@sfalpha.pk', password: 'mkt123', role: 'STAFF', roleLabel: 'Marketing Lead', dept: 'Marketing', photoUrl: 'https://placehold.co/80x80/0284c7/ffffff?text=HZ' },
          { userId: 'CON-103', name: 'Tariq Mehmood', email: 'const@sfalpha.pk', password: 'build123', role: 'STAFF', roleLabel: 'Construction Lead', dept: 'Constructions', photoUrl: 'https://placehold.co/80x80/0369a1/ffffff?text=TM' },
          { userId: 'FIN-104', name: 'Kamran Akmal', email: 'finance@sfalpha.pk', password: 'fin123', role: 'STAFF', roleLabel: 'Finance Officer', dept: 'Finance', photoUrl: 'https://placehold.co/80x80/0f766e/ffffff?text=KA' },
          { userId: 'SUP-105', name: 'Raja Usman', email: 'suppliers@sfalpha.pk', password: 'sup123', role: 'STAFF', roleLabel: 'Suppliers Lead', dept: 'Suppliers', photoUrl: 'https://placehold.co/80x80/166534/ffffff?text=RU' },
          { userId: 'VND-106', name: 'Adeel Malik', email: 'vendor@sfalpha.pk', password: 'vnd123', role: 'STAFF', roleLabel: 'Vendor Coordinator', dept: 'Vendor', photoUrl: 'https://placehold.co/80x80/1e40af/ffffff?text=AM' },
          { userId: 'LEG-107', name: 'Adv. Salman Raza', email: 'legal@sfalpha.pk', password: 'leg123', role: 'STAFF', roleLabel: 'Legal Advisor', dept: 'Legal', photoUrl: 'https://placehold.co/80x80/334155/ffffff?text=SR' }
        ],
        companyInfo: {
          name: 'SF Alpha Developments',
          ceoName: 'Saif Liaquat',
          ceoTitle: 'Chief Executive Officer & Sole Super Admin',
          address: 'Office 01, First Floor, Al Barka Plaza, Abubakar Avenue, Hub Commercial, Bahria Town Phase 8, Rawalpindi, Pakistan',
          ceoPhotoUrl: ceoPhoto
        },
        topPostings: [
          'CEO Directive: 100% live transparency enabled across Client Department, Inventory, Rent, Sale Negotiations & Construction Progress.',
          'Daily Market Alert: Residential & commercial plot demand active in Bahria Town Phase 8, DHA Phase 2/5, and Murree.',
          'Approval Policy: All auto-generated social media posts & videos require CEO Saif Liaquat approval before publishing.'
        ],
        projectsRevenue: [
          { id: 'PRJ-1002', name: 'Park Enclave Phase 3 — Plot 1002 (Iftekhar Ahmed Abbasi)', revenue: 68500000, profit: 14200000, collected: 49000000, status: 'Active Execution' },
          { id: 'PRJ-204', name: 'Bahria Town Phase 8 Commercial & Villas', revenue: 94000000, profit: 21500000, collected: 71200000, status: 'On Track' },
          { id: 'PRJ-309', name: 'Alpha Villas & Heights — Murree Hills', revenue: 52800000, profit: 11800000, collected: 36500000, status: 'Finishing' },
          { id: 'PRJ-412', name: 'Islamabad & Rawalpindi Turnkey Builds', revenue: 39700000, profit: 8900000, collected: 28900000, status: 'In Progress' }
        ],
        dailyAchievements: [
          { date: '2026-12-06', title: 'Slab & RCC Milestone Completed — Plot 1002', detail: 'Zero-incident structural inspection passed with full quality checklist sign-off.', tag: 'Construction' },
          { date: '2026-12-05', title: '3 High-Value Client Proposals Dispatched', detail: 'Turnkey proposals issued for Bahria Town Phase 8 & Islamabad clients.', tag: 'Sales & CRM' },
          { date: '2026-12-04', title: 'Bulk Cement & Steel Rate Lock Secured', detail: 'Direct vendor pricing locked for upcoming phase excavation and foundation work.', tag: 'Procurement' }
        ],
        marketRates: [
          { region: 'Bahria Town', area: 'Phase 8 — Sector C / Abubakar Commercial', category: '10 Marla Plot / Commercial', rateText: 'PKR 1.85 Cr – 3.40 Cr', trend: '+2.4%' },
          { region: 'Bahria Town', area: 'Phase 4 / Phase 7 Civic & Overseas', category: '5–10 Marla Residential', rateText: 'PKR 1.15 Cr – 2.75 Cr', trend: '+1.8%' },
          { region: 'DHA', area: 'DHA Islamabad-Rawalpindi (Phase 2 & Phase 5)', category: '10 Marla – 1 Kanal Plot', rateText: 'PKR 2.60 Cr – 7.20 Cr', trend: '+3.1%' },
          { region: 'Islamabad', area: 'Park Enclave / Gulberg Greens / F-11 & E-11', category: 'Plot & Turnkey House', rateText: 'PKR 3.50 Cr – 14.50 Cr', trend: '+2.0%' },
          { region: 'Rawalpindi', area: 'Saddar / Chaklala Scheme III / Satellite Town', category: 'Commercial & Residential', rateText: 'PKR 1.90 Cr – 6.80 Cr', trend: '+1.5%' },
          { region: 'Murree', area: 'Mall Road / Patriata / Bhurban & Lower Topa', category: 'Cottages, Villas & Land', rateText: 'PKR 1.45 Cr – 9.50 Cr', trend: '+3.6%' }
        ],
        leads: [
          { id: 'LD-101', client: 'Iftekhar Ahmed Abbasi', executive: 'SAL-101 • Bilal Tariq', project: 'Park Enclave Phase 3 Plot 1002', budget: 68500000, stage: 'WON', note: 'Approved construction & turnkey package' },
          { id: 'LD-102', client: 'Dr. Kamran Haider', executive: 'SAL-101 • Bilal Tariq', project: 'Bahria Town Phase 8 — 1 Kanal Villa', budget: 48000000, stage: 'PROPOSAL', note: 'BOQ & 3D elevation proposal under review' },
          { id: 'LD-103', client: 'Sana Mir', executive: 'SAL-101 • Bilal Tariq', project: 'Murree Bhurban Holiday Villa', budget: 34000000, stage: 'NEGOTIATION', note: 'Payment milestone schedule discussion' },
          { id: 'LD-104', client: 'Zainab Farooq', executive: 'SAL-101 • Bilal Tariq', project: 'DHA Phase 2 — 10 Marla Residence', budget: 29500000, stage: 'QUALIFIED', note: 'Site visit completed' }
        ],
        campaigns: [
          { id: 'CMP-01', title: 'Alpha Villas Murree Launch', channel: 'Facebook & Instagram', budget: 450000, leadsGenerated: 64, status: 'Active', by: 'MKT-102 • Hina Zubair' },
          { id: 'CMP-02', title: 'Bahria Phase 8 Turnkey Promo', channel: 'YouTube & TikTok', budget: 320000, leadsGenerated: 41, status: 'Active', by: 'MKT-102 • Hina Zubair' }
        ],
        rates: [
          { code: 'MAT-CEM', name: 'Ordinary Portland Cement (OPC)', category: 'Material', unit: 'Bags', rate: 1380, prevRate: 1350 },
          { code: 'MAT-STL', name: 'Grade-60 Deformed Steel Bars', category: 'Material', unit: 'Tons', rate: 256000, prevRate: 252000 },
          { code: 'MAT-BRK', name: 'First Class Clay Bricks', category: 'Material', unit: 'Nos', rate: 22, prevRate: 21 },
          { code: 'MAT-SND', name: 'Chenab / Ravi Construction Sand', category: 'Material', unit: 'CFT', rate: 85, prevRate: 82 },
          { code: 'MAT-CRSH', name: 'Margalla Bajri / Crush', category: 'Material', unit: 'CFT', rate: 145, prevRate: 140 },
          { code: 'LAB-MSN', name: 'Master Mason', category: 'Labour', unit: 'Man-Days', rate: 3200, prevRate: 3000 },
          { code: 'LAB-HLP', name: 'Construction Helper / Mazdoor', category: 'Labour', unit: 'Man-Days', rate: 1800, prevRate: 1700 },
          { code: 'LAB-CRP', name: 'Shuttering & Wood Carpenter', category: 'Labour', unit: 'Man-Days', rate: 3000, prevRate: 2900 },
          { code: 'EQP-EXV', name: 'Excavator (Hydraulics)', category: 'Equipment', unit: 'Hours', rate: 8500, prevRate: 8200 },
          { code: 'EQP-CRN', name: 'Mobile / Tower Crane', category: 'Equipment', unit: 'Hours', rate: 12000, prevRate: 11500 }
        ],
        vendors: [
          { id: 'VND-01', company: 'Al-Noor Steel & Cement Traders', contact: 'SUP-105 • Raja Usman', category: 'Cement & Steel', rating: '4.9 ★', balance: 1450000 },
          { id: 'VND-02', company: 'Margalla Crush & Earthmovers', contact: 'VND-106 • Adeel Malik', category: 'Crush & Machinery', rating: '4.8 ★', balance: 820000 },
          { id: 'VND-03', company: 'Twin Cities Finishing & Tiles', contact: 'FIN-104 • Kamran Akmal', category: 'Tiles, Bath & Paint', rating: '4.7 ★', balance: 540000 }
        ],
        inventory: [
          {
            code: 'INV-BT8-104',
            title: 'Bahria Town Phase 8 — 10 Marla Designer Villa',
            location: 'Bahria Town Phase 8',
            area: '10 Marla • Double Storey (G+1)',
            price: 34500000,
            rentMonthly: 165000,
            status: 'Under Sale Negotiation',
            rentStatus: 'Not Rented Yet (Open for Lease)',
            visitsCount: 19,
            negotiationNote: '2 serious buyers in final token discussion (Offer: PKR 3.38 Cr)',
            constructionPhase: 'Finishing & Woodwork (85%)',
            startDate: '2026-06-01',
            targetDate: '2027-01-15',
            progressPct: 85
          },
          {
            code: 'INV-PE3-1002',
            title: 'Park Enclave Phase 3 — Plot 1002 (5 Marla G+1)',
            location: 'Islamabad / Park Enclave',
            area: '5 Marla • Double Storey (G+1)',
            price: 68500000,
            rentMonthly: 220000,
            status: 'Sold',
            rentStatus: 'Owner Occupied (Client: Iftekhar Ahmed Abbasi)',
            visitsCount: 12,
            negotiationNote: 'Agreement signed & active construction under way',
            constructionPhase: 'Grey Structure — 1st Floor Slab (62%)',
            startDate: '2026-09-10',
            targetDate: '2027-03-30',
            progressPct: 62
          },
          {
            code: 'INV-MR-V07',
            title: 'Alpha Villas Murree — Pine Ridge Villa #07',
            location: 'Murree',
            area: '10 Marla • Triple Storey (G+2)',
            price: 46000000,
            rentMonthly: 280000,
            status: 'Available',
            rentStatus: 'Not Rented Yet (Holiday Lease Ready)',
            visitsCount: 27,
            negotiationNote: '3 corporate & family inspection visits scheduled this week',
            constructionPhase: 'MEP, Windows & Exterior Stone Cladding (74%)',
            startDate: '2026-05-15',
            targetDate: '2027-02-20',
            progressPct: 74
          },
          {
            code: 'INV-BT8-C12',
            title: 'Hub Commercial Plaza — Shop & Office #12',
            location: 'Bahria Town Phase 8',
            area: '1,850 sq.ft (Basement + Ground + 1st)',
            price: 38000000,
            rentMonthly: 240000,
            status: 'Rented',
            rentStatus: 'Rented (Active 3-Year Corporate Lease)',
            visitsCount: 34,
            negotiationNote: 'Leased at PKR 240,000/month with 10% annual increment',
            constructionPhase: 'Completed & Handed Over (100%)',
            startDate: '2026-01-10',
            targetDate: '2026-08-30',
            progressPct: 100
          }
        ],
        clientTracking: {
          selectedUnitCode: 'INV-PE3-1002',
          phases: [
            { name: 'Phase 1: Excavation, Termite Proofing & RCC Foundation', timeframe: 'Sep 10, 2026 – Oct 15, 2026', pct: 100, status: 'Completed' },
            { name: 'Phase 2: Ground Floor Masonry, Columns & Roof Slab', timeframe: 'Oct 16, 2026 – Nov 28, 2026', pct: 100, status: 'Completed' },
            { name: 'Phase 3: 1st Floor Brickwork, Shuttering & Top Slab', timeframe: 'Nov 29, 2026 – Jan 10, 2027', pct: 55, status: 'In Progress' },
            { name: 'Phase 4: Electrical/Plumbing Conduits, Plaster & Handover', timeframe: 'Jan 11, 2027 – Mar 30, 2027', pct: 10, status: 'Scheduled' }
          ],
          reviews: [
            {
              clientName: 'Iftekhar Ahmed Abbasi',
              unitCode: 'INV-PE3-1002',
              stars: 5,
              comment: 'Complete transparency on BOQ rates, steel/cement quality, and weekly slab updates. Highly satisfied with CEO Saif Liaquat and team.',
              date: '2026-12-05'
            },
            {
              clientName: 'Dr. Kamran Haider',
              unitCode: 'INV-BT8-104',
              stars: 5,
              comment: 'Visited the Bahria Phase 8 site twice—every construction phase and negotiation detail was clearly documented.',
              date: '2026-12-02'
            }
          ]
        },
        estimator: {
          projectTitle: 'Park Enclave Phase 3 — Plot 1002 (5 Marla Double Storey)',
          areaValue: 5,
          areaUnit: 'Marla (225 sq.ft)',
          floors: defaultFloors,
          selectedFloorPreset: 'res-g1',
          buildMode: 'grey',
          finishTier: 'Grey Structure',
          overheadPct: 5,
          profitPct: 10,
          taxPct: 0,
          boqLines: generateCalibratedBoqLines(defaultPlotSqFt, defaultFloors, 'grey')
        },
        docEditor: {
          docType: 'Proposal (Cost + Brief + Signature Form)',
          docNo: 'SF-DOC-00108',
          date: '2026-12-06',
          recipientName: 'Iftekhar Ahmed Abbasi',
          recipientContact: 'Plot 1002, Park Enclave Phase 3, Islamabad',
          subject: 'Comprehensive Grey Structure Construction Proposal',
          briefSummary: 'Prepared by SF Alpha Developments under the direction of CEO Saif Liaquat. Includes structural execution, material & labour costing, quality checklist governance, milestone schedule, and formal execution sign-off.',
          termsAndConditions: '1. All rates are denominated in PKR and subject to agreed milestone schedule.\n2. Material specifications adhere to approved BOQ and site quality inspection.\n3. Handover & possession occur upon milestone completion and clearance.\n4. Governed under SF Alpha Developments corporate terms, Bahria Town / Rawalpindi & Islamabad.',
          checklistItems: [
            { label: 'Plot demarcation, soil test & architectural layout verified', checked: true },
            { label: 'BOQ rates, material specs & milestone payment schedule approved', checked: true },
            { label: 'Site safety barricading, excavation & RCC quality checks logged', checked: true },
            { label: 'Final structural inspection, keys & documents handed over', checked: false }
          ],
          clientSignName: 'Iftekhar Ahmed Abbasi',
          ceoSignName: 'Saif Liaquat'
        },
        studio: {
          designType: '3D Exterior & Interior Concept',
          plotSizeLabel: '5 Marla (1,125 sq.ft) • Double Storey (Ground + 1st Floor)',
          roomWidthFt: 25,
          roomLengthFt: 45,
          wallHeightFt: 11,
          facadeStyle: 'Modern Travertine & Louvered Glass',
          postHeadline: 'SF Alpha Developments — Setting Benchmarks in Bahria Town & Islamabad',
          postBody: 'From precision BOQ & cost estimation to turnkey architectural delivery across Bahria Town Phase 8, Park Enclave, and Murree, SF Alpha Developments builds with transparency and lasting value.',
          channels: ['Facebook', 'Instagram', 'LinkedIn', 'YouTube', 'TikTok', 'WhatsApp']
        },
        pendingSocialPosts: [
          {
            id: 'SP-01',
            topic: 'Daily Market & Project Spotlight',
            caption: 'Bahria Town Phase 8 & Park Enclave Phase 3 construction updates: structural quality, transparent costing, and timely delivery by SF Alpha Developments.',
            channels: ['Facebook', 'Instagram', 'LinkedIn', 'WhatsApp'],
            status: 'Pending CEO Approval'
          }
        ],
        publishedSocialPosts: [
          {
            id: 'SP-00',
            topic: 'Company Milestone',
            caption: 'SF Alpha Developments continues turnkey project execution from our Hub Commercial, Bahria Town Phase 8 office.',
            channels: ['LinkedIn', 'Facebook'],
            approvedBy: 'Saif Liaquat (CEO)'
          }
        ],
        staff: [
          { id: 'CON-103', name: 'Tariq Mehmood', designation: 'Construction Lead', dept: 'Constructions', salary: 185000, photoUrl: 'https://placehold.co/80x80/0369a1/ffffff?text=TM' },
          { id: 'SAL-101', name: 'Bilal Tariq', designation: 'Sales Executive', dept: 'Sales', salary: 150000, photoUrl: 'https://placehold.co/80x80/0d9488/ffffff?text=BT' },
          { id: 'HR-002', name: 'Ayesha Siddiq', designation: 'HR Admin', dept: 'HR', salary: 125000, photoUrl: 'https://placehold.co/80x80/15803d/ffffff?text=AS' }
        ],
        issuedNocs: [
          {
            nocNo: 'SF-NOC-2026-001',
            staffName: 'Usman Ghani',
            designation: 'Junior Draftsman',
            dept: 'Constructions',
            issuedDate: '2026-11-28',
            issuedBy: 'Saif Liaquat'
          }
        ],
        activityLog: [
          { time: '09:15 AM', actor: 'CEO-001 • Saif Liaquat', dept: 'CEO', action: 'System v2.0 Active', details: 'Client Transparency Portal, Calibrated BOQ & WhatsApp Link Sync online.' },
          { time: '10:30 AM', actor: 'SAL-101 • Bilal Tariq', dept: 'Sales', action: 'CRM Pipeline Update', details: 'Plot 1002 deal closed won (PKR 68,500,000).' },
          { time: '11:45 AM', actor: 'CON-103 • Tariq Mehmood', dept: 'Constructions', action: 'BOQ & Slab Progress', details: 'Double Storey (Ground + 1st Floor) BOQ & timeline updated.' }
        ]
      };
    }

    var state = loadState();

    function loadState() {
      try {
        if (window.location.hash && window.location.hash.indexOf('#sync=') === 0) {
          var encoded = window.location.hash.slice(6);
          var decoded = JSON.parse(decodeURIComponent(escape(atob(encoded))));
          if (decoded && decoded.companyInfo) {
            localStorage.setItem(ERP_STORAGE_KEY, JSON.stringify(decoded));
            history.replaceState(null, '', window.location.pathname + window.location.search);
          }
        }
        var raw = localStorage.getItem(ERP_STORAGE_KEY);
        if (!raw) return defaultState();
        var parsed = JSON.parse(raw);
        var base = defaultState();
        var merged = Object.assign({}, base, parsed);
        merged.activeUser = Object.assign({}, base.activeUser, parsed.activeUser || {});
        merged.companyInfo = Object.assign({}, base.companyInfo, parsed.companyInfo || {});
        merged.users = Array.isArray(parsed.users) && parsed.users.length ? parsed.users : base.users;
        merged.estimator = Object.assign({}, base.estimator, parsed.estimator || {});
        merged.estimator.floors = Array.isArray(merged.estimator.floors) ? merged.estimator.floors : base.estimator.floors;
        merged.estimator.boqLines = Array.isArray(merged.estimator.boqLines) ? merged.estimator.boqLines : base.estimator.boqLines;
        merged.clientTracking = Object.assign({}, base.clientTracking, parsed.clientTracking || {});
        merged.docEditor = Object.assign({}, base.docEditor, parsed.docEditor || {});
        merged.studio = Object.assign({}, base.studio, parsed.studio || {});
        return merged;
      } catch (e) {
        return defaultState();
      }
    }

    function persistState() {
      try {
        localStorage.setItem(ERP_STORAGE_KEY, JSON.stringify(state));
      } catch (e) {}
    }

    function openSyncModal() {
      var m = document.getElementById('sync-modal');
      var inp = document.getElementById('hosted-url-input');
      if (inp) {
        var currentHttpUrl = (window.location.protocol === 'http:' || window.location.protocol === 'https:')
          ? (window.location.origin + window.location.pathname)
          : (state.hostedBaseUrl || 'https://sfalphadevelopments.github.io/erp/index2.html');
        inp.value = currentHttpUrl;
        state.hostedBaseUrl = currentHttpUrl;
      }
      if (m) m.classList.remove('hidden');
    }

    function closeSyncModal() {
      var m = document.getElementById('sync-modal');
      if (m) m.classList.add('hidden');
    }

    function buildCleanWebShareUrl() {
      var baseUrl = (window.location.protocol === 'http:' || window.location.protocol === 'https:')
        ? (window.location.origin + window.location.pathname)
        : (state.hostedBaseUrl || 'https://sfalphadevelopments.github.io/erp/index2.html');
      if (baseUrl.indexOf('http') !== 0) {
        baseUrl = 'https://' + baseUrl.replace(/^\/+/, '');
      }
      return baseUrl;
    }

    function shareDirectlyToWhatsApp() {
      var url = buildCleanWebShareUrl();
      var message = 'SF Alpha Developments — Live ERP & Client Transparency Portal:\n' + url + '\n\nClient Login ID: CLT-201 | Pass: client123';
      var waUrl = 'https://wa.me/?text=' + encodeURIComponent(message);
      window.open(waUrl, '_blank');
      showToast('Opening WhatsApp with clickable web link!');
    }

    function copyWorkspaceShareLink() {
      var shareUrl = buildCleanWebShareUrl();
      if (navigator.clipboard && navigator.clipboard.writeText) {
        navigator.clipboard.writeText(shareUrl);
        showToast('Clean HTTPS link copied! Paste directly in WhatsApp.');
      } else {
        showToast('Link: ' + shareUrl);
      }
    }

    function downloadWorkspaceFile() {
      var blob = new Blob([JSON.stringify(state, null, 2)], { type: 'application/json' });
      var url = URL.createObjectURL(blob);
      var a = document.createElement('a');
      a.href = url;
      a.download = 'SF_Alpha_ERP_Workspace_' + new Date().toISOString().slice(0, 10) + '.json';
      a.click();
      URL.revokeObjectURL(url);
      showToast('Workspace backup (.json) downloaded');
    }

    function importWorkspaceFile(inputEl) {
      var file = inputEl && inputEl.files && inputEl.files[0];
      if (!file) return;
      var reader = new FileReader();
      reader.onload = function (ev) {
        try {
          var imported = JSON.parse(ev.target.result);
          if (!imported || !imported.companyInfo) {
            showToast('Invalid workspace file.');
            return;
          }
          localStorage.setItem(ERP_STORAGE_KEY, JSON.stringify(imported));
          state = loadState();
          closeSyncModal();
          showToast('Team workspace loaded successfully!');
          renderApp();
        } catch (err) {
          showToast('Could not read workspace JSON file.');
        }
      };
      reader.readAsText(file);
    }

    function logActivity(action, details) {
      if (!state.activeUser) return;
      var now = new Date();
      var timeStr = now.toLocaleTimeString([], { hour: '2-digit', minute: '2-digit', second: '2-digit' });
      state.activityLog.unshift({
        time: timeStr,
        actor: state.activeUser.userId + ' • ' + state.activeUser.name,
        dept: state.activeUser.dept,
        action: action,
        details: details
      });
      if (state.activityLog.length > 80) state.activityLog.length = 80;
    }

    function isCEO() {
      return state.activeUser && state.activeUser.dept === 'CEO';
    }

    function isHRAdmin() {
      return state.activeUser && (state.activeUser.dept === 'CEO' || state.activeUser.dept === 'HR');
    }

    function canEditInventoryAndProgress() {
      return state.activeUser && ['CEO', 'Sales', 'Constructions'].indexOf(state.activeUser.dept) !== -1;
    }

    function allowedTabs() {
      var dept = (state.activeUser && state.activeUser.dept) || 'CEO';
      return DEPT_TABS[dept] || DEPT_TABS.Sales;
    }

    function ensureValidTab() {
      var allowed = allowedTabs();
      if (allowed.indexOf(state.activeTab) === -1) {
        state.activeTab = allowed[0] || 'dashboard';
      }
    }

    function handleImageUpload(fileInput, onDone) {
      var file = fileInput && fileInput.files && fileInput.files[0];
      if (!file) {
        showToast('Please select an image file first.');
        return;
      }
      var reader = new FileReader();
      reader.onload = function (ev) {
        onDone(ev.target.result);
      };
      reader.readAsDataURL(file);
    }

    function uploadCEOPhoto(inputEl) {
      handleImageUpload(inputEl, function (dataUrl) {
        state.companyInfo.ceoPhotoUrl = dataUrl;
        if (state.activeUser && state.activeUser.dept === 'CEO') {
          state.activeUser.photoUrl = dataUrl;
        }
        for (var i = 0; i < state.users.length; i++) {
          if (state.users[i].dept === 'CEO') state.users[i].photoUrl = dataUrl;
        }
        logActivity('Updated CEO Photo', 'CEO Saif Liaquat profile photo updated');
        persistState();
        showToast('CEO Saif Liaquat photo updated.');
        renderApp();
      });
    }

    function uploadStaffPhoto(inputEl, staffIdx) {
      handleImageUpload(inputEl, function (dataUrl) {
        var person = state.staff[staffIdx];
        if (!person) return;
        person.photoUrl = dataUrl;
        logActivity('Uploaded Staff Photo', 'Photo updated for ' + person.id + ' • ' + person.name);
        persistState();
        showToast('Photo updated for ' + person.name);
        renderApp();
      });
    }

    function fillAuthModal(uid, pass) {
      var idEl = document.getElementById('modal-login-id');
      var pwEl = document.getElementById('modal-login-pass');
      if (idEl) idEl.value = uid;
      if (pwEl) pwEl.value = pass;
    }

    function openAuthModal(prefillId) {
      var modal = document.getElementById('auth-modal');
      var errBox = document.getElementById('auth-error-box');
      var idInput = document.getElementById('modal-login-id');
      var passInput = document.getElementById('modal-login-pass');
      var quickContainer = document.getElementById('modal-quick-accounts');

      if (errBox) errBox.classList.add('hidden');
      if (idInput) idInput.value = prefillId || '';
      if (passInput) passInput.value = '';

      if (quickContainer) {
        quickContainer.innerHTML = state.users.map(function (u) {
          return '<button type="button" onclick="fillAuthModal(\'' + escapeHtml(u.userId) + '\', \'' + escapeHtml(u.password) + '\')" class="p-2.5 rounded-xl bg-slate-50 hover:bg-emerald-50 border border-slate-200 text-left flex items-center gap-2.5 cursor-pointer">' +
            '<img src="' + (u.photoUrl || 'https://placehold.co/64x64/0f172a/ffffff?text=SF') + '" class="w-9 h-9 rounded-lg object-cover border border-slate-200 shrink-0" />' +
            '<div class="min-w-0">' +
            '<div class="font-black text-slate-900 truncate"><span class="text-sky-700 font-mono">' + escapeHtml(u.userId) + '</span> • ' + escapeHtml(u.name) + '</div>' +
            '<div class="text-[10px] text-slate-500 truncate">' + escapeHtml(u.roleLabel) + ' (' + escapeHtml(u.dept) + ') • Pass: <span class="font-mono font-bold text-slate-700">' + escapeHtml(u.password) + '</span></div>' +
            '</div>' +
            '</button>';
        }).join('');
      }

      if (modal) modal.classList.remove('hidden');
    }

    function closeAuthModal() {
      var modal = document.getElementById('auth-modal');
      if (modal) modal.classList.add('hidden');
    }

    function handleAuthModalSubmit(event) {
      event.preventDefault();
      var idVal = (document.getElementById('modal-login-id').value || '').trim().toLowerCase();
      var passVal = document.getElementById('modal-login-pass').value || '';
      var errBox = document.getElementById('auth-error-box');

      var matched = null;
      for (var i = 0; i < state.users.length; i++) {
        var u = state.users[i];
        if ((u.userId.toLowerCase() === idVal || u.email.toLowerCase() === idVal) && u.password === passVal) {
          matched = u;
          break;
        }
      }

      if (!matched) {
        if (errBox) {
          errBox.textContent = 'Invalid ID / Email or Password.';
          errBox.classList.remove('hidden');
        }
        return;
      }

      state.activeUser = {
        userId: matched.userId,
        name: matched.name,
        email: matched.email,
        role: matched.role,
        roleLabel: matched.roleLabel || matched.role,
        dept: matched.dept,
        photoUrl: matched.photoUrl || 'https://placehold.co/80x80/0f172a/ffffff?text=SF'
      };
      ensureValidTab();
      logActivity('Signed In', 'Authenticated with ID ' + matched.userId + ' (' + matched.dept + ')');
      persistState();
      closeAuthModal();
      showToast('Signed in as ' + matched.userId + ' • ' + matched.name);
      renderApp();
    }

    function computeEstimation() {
      var est = state.estimator;
      var plotSqFt = areaToSqFt(est.areaValue, est.areaUnit);
      var floorCount = Math.max(1, (est.floors || ['Ground Floor']).length);
      var coveredSqFt = Math.round(plotSqFt * 0.72 * floorCount);

      var scaledDirectCost = 0;
      var lines = est.boqLines || [];
      for (var i = 0; i < lines.length; i++) {
        scaledDirectCost += (Number(lines[i].qty || 0) * Number(lines[i].rate || 0));
      }
      var overheadCost = scaledDirectCost * (Number(est.overheadPct || 0) / 100);
      var profitCost = (scaledDirectCost + overheadCost) * (Number(est.profitPct || 0) / 100);
      var subtotal = scaledDirectCost + overheadCost + profitCost;
      var taxCost = subtotal * (Number(est.taxPct || 0) / 100);
      var grandTotal = subtotal + taxCost;
      var ratePerSqFt = coveredSqFt > 0 ? Math.round(grandTotal / coveredSqFt) : 0;

      return { plotSqFt: plotSqFt, coveredSqFt: coveredSqFt, floorCount: floorCount, scaledDirectCost: scaledDirectCost, overheadCost: overheadCost, profitCost: profitCost, taxCost: taxCost, grandTotal: grandTotal, ratePerSqFt: ratePerSqFt };
    }

    function openPrintPreview(htmlContent) {
      var body = document.getElementById('print-modal-body');
      var modal = document.getElementById('print-modal');
      if (body) body.innerHTML = htmlContent;
      if (modal) modal.classList.remove('hidden');
    }

    function closePrintModal() {
      var modal = document.getElementById('print-modal');
      if (modal) modal.classList.add('hidden');
    }

    function buildNocSheetHtml(noc) {
      return '<div class="doc-sheet p-6 sm:p-8 space-y-6 text-slate-900">' +
        '<div class="flex items-start justify-between gap-4 border-b-2 border-emerald-700 pb-4">' +
        '<div>' +
        '<div class="text-[10px] font-black uppercase tracking-widest text-emerald-700">Official Staff Clearance</div>' +
        '<h2 class="text-2xl font-black text-slate-900 mt-0.5">NO OBJECTION CERTIFICATE (NOC)</h2>' +
        '<div class="text-xs text-slate-600 mt-1">Ref No: <strong>' + escapeHtml(noc.nocNo) + '</strong> • Date: <strong>' + escapeHtml(noc.issuedDate) + '</strong></div>' +
        '</div>' +
        '<div class="shrink-0">' + alphaEmblemSvg(46) + '</div>' +
        '</div>' +
        '<div class="space-y-3 text-sm leading-relaxed text-slate-700">' +
        '<p>This is to certify that <strong>' + escapeHtml(noc.staffName) + '</strong>, who served with <strong>' + escapeHtml(state.companyInfo.name) + '</strong> as <strong>' + escapeHtml(noc.designation) + '</strong> (' + escapeHtml(noc.dept) + ' Department), has been relieved/separated from active duties as of <strong>' + escapeHtml(noc.issuedDate) + '</strong>.</p>' +
        '<p>' + escapeHtml(state.companyInfo.name) + ' confirms that all departmental records, assets, and responsibilities have been accounted for and has <strong>no objection</strong> regarding their future professional endeavors.</p>' +
        '<p class="text-xs text-slate-500">Issued from: ' + escapeHtml(state.companyInfo.address) + '</p>' +
        '</div>' +
        '<div class="pt-8 border-t border-slate-200 flex flex-col sm:flex-row sm:items-end justify-between gap-6">' +
        '<div class="text-xs text-slate-500">System Generated & Verified • ' + escapeHtml(state.companyInfo.name) + '</div>' +
        '<div class="sm:text-right min-w-[230px]">' +
        '<div class="font-serif italic text-xl font-bold text-slate-900 border-b-2 border-slate-800 pb-1 px-2">' + escapeHtml(noc.issuedBy || state.companyInfo.ceoName) + '</div>' +
        '<div class="text-xs font-black text-slate-900 mt-1">' + escapeHtml(noc.issuedBy || state.companyInfo.ceoName) + '</div>' +
        '<div class="text-[11px] font-bold text-emerald-700">Chief Executive Officer — ' + escapeHtml(state.companyInfo.name) + '</div>' +
        '</div>' +
        '</div>' +
        '</div>';
    }

    function buildMasterDocumentHtml() {
      var d = state.docEditor;
      var estMath = computeEstimation();

      var checklistHtml = (d.checklistItems || []).map(function (item) {
        return '<div class="flex items-center gap-2 text-xs py-1 border-b border-slate-100">' +
          '<span class="font-black ' + (item.checked ? 'text-emerald-700' : 'text-slate-400') + '">' + (item.checked ? '☑' : '☐') + '</span>' +
          '<span class="' + (item.checked ? 'text-slate-800 font-medium' : 'text-slate-600') + '">' + escapeHtml(item.label) + '</span>' +
          '</div>';
      }).join('');

      var termsLines = (d.termsAndConditions || '').split('\n').filter(Boolean).map(function (line) {
        return '<div class="text-xs text-slate-700 py-0.5">' + escapeHtml(line) + '</div>';
      }).join('');

      return '<div class="doc-sheet p-6 sm:p-8 space-y-6 text-slate-900">' +
        '<div class="flex items-start justify-between gap-4 border-b-2 border-sky-700 pb-4">' +
        '<div>' +
        '<span class="px-2.5 py-0.5 rounded-full bg-sky-100 text-sky-900 text-[10px] font-black uppercase">' + escapeHtml(d.docType) + '</span>' +
        '<h2 class="text-xl sm:text-2xl font-black text-slate-900 mt-1">' + escapeHtml(d.subject) + '</h2>' +
        '<div class="text-xs text-slate-500 mt-0.5">Doc No: <strong>' + escapeHtml(d.docNo) + '</strong> • Date: <strong>' + escapeHtml(d.date) + '</strong></div>' +
        '<div class="text-xs text-slate-600 mt-1">To: <strong>' + escapeHtml(d.recipientName) + '</strong> — ' + escapeHtml(d.recipientContact) + '</div>' +
        '</div>' +
        '<div class="shrink-0">' + alphaEmblemSvg(46) + '</div>' +
        '</div>' +
        '<div class="space-y-1.5">' +
        '<div class="text-xs font-black uppercase tracking-wider text-slate-500">Executive Brief & Scope</div>' +
        '<p class="text-xs sm:text-sm text-slate-700 leading-relaxed whitespace-pre-line">' + escapeHtml(d.briefSummary) + '</p>' +
        '</div>' +
        '<div class="bg-slate-50 rounded-2xl p-4 border border-slate-200 grid grid-cols-2 sm:grid-cols-4 gap-3 text-xs">' +
        '<div><div class="text-slate-500">Direct BOQ & Works</div><div class="font-black text-slate-900 mt-0.5">' + formatPKR(estMath.scaledDirectCost) + '</div></div>' +
        '<div><div class="text-slate-500">Overheads & Profit</div><div class="font-black text-sky-800 mt-0.5">' + formatPKR(estMath.overheadCost + estMath.profitCost) + '</div></div>' +
        '<div><div class="text-slate-500">Taxes (' + state.estimator.taxPct + '%)</div><div class="font-black text-slate-800 mt-0.5">' + formatPKR(estMath.taxCost) + '</div></div>' +
        '<div><div class="text-slate-500">Total Estimated Value</div><div class="font-black text-emerald-800 text-sm mt-0.5">' + formatPKR(estMath.grandTotal) + '</div></div>' +
        '</div>' +
        '<div class="space-y-1.5">' +
        '<div class="text-xs font-black uppercase tracking-wider text-slate-500">Verification & Handover Checklist</div>' +
        '<div class="bg-slate-50/60 rounded-xl p-3 border border-slate-200">' + checklistHtml + '</div>' +
        '</div>' +
        '<div class="space-y-1">' +
        '<div class="text-xs font-black uppercase tracking-wider text-slate-500">Terms & Conditions</div>' +
        '<div class="bg-slate-50 rounded-xl p-3 border border-slate-200 space-y-1">' + termsLines + '</div>' +
        '</div>' +
        '<div class="pt-6 border-t border-slate-200 grid grid-cols-1 sm:grid-cols-2 gap-6">' +
        '<div class="p-4 rounded-xl border border-dashed border-slate-300 bg-slate-50/50">' +
        '<div class="text-[10px] font-black uppercase text-slate-400">Client / Counterparty Acceptance</div>' +
        '<div class="h-10 border-b border-slate-400 mt-2"></div>' +
        '<div class="text-xs font-black text-slate-900 mt-2">' + escapeHtml(d.recipientName) + '</div>' +
        '<div class="text-[11px] text-slate-500">Signatory • Date: ____________</div>' +
        '</div>' +
        '<div class="p-4 rounded-xl border border-dashed border-emerald-300 bg-emerald-50/30 sm:text-right">' +
        '<div class="text-[10px] font-black uppercase text-emerald-700">Authorized Approval</div>' +
        '<div class="font-serif italic text-xl font-bold text-slate-900 border-b border-slate-800 pb-1 mt-2">' + escapeHtml(d.ceoSignName || state.companyInfo.ceoName) + '</div>' +
        '<div class="text-xs font-black text-slate-900 mt-1.5">' + escapeHtml(d.ceoSignName || state.companyInfo.ceoName) + '</div>' +
        '<div class="text-[11px] font-bold text-emerald-800">CEO — ' + escapeHtml(state.companyInfo.name) + '</div>' +
        '</div>' +
        '</div>' +
        '</div>';
    }

    function buildBoqPrintSheetHtml() {
      var est = state.estimator;
      var m = computeEstimation();
      var modeLabel = (est.buildMode || 'grey') === 'turnkey' ? 'Luxury Turnkey' : 'Grey Structure';
      var today = new Date().toISOString().slice(0, 10);

      var rowsHtml = (est.boqLines || []).map(function (line, idx) {
        var lineTotal = Number(line.qty || 0) * Number(line.rate || 0);
        return '<tr class="border-b border-slate-200">' +
          '<td class="py-2 px-2.5 font-mono text-slate-500">' + (idx + 1) + '</td>' +
          '<td class="py-2 px-2.5 font-bold text-slate-900">' + escapeHtml(line.trade) + '</td>' +
          '<td class="py-2 px-2.5 text-right font-semibold text-slate-800">' + Number(line.qty || 0).toLocaleString() + '</td>' +
          '<td class="py-2 px-2.5 text-center font-bold text-slate-600">' + escapeHtml(line.unit) + '</td>' +
          '<td class="py-2 px-2.5 text-right font-semibold text-slate-800">' + formatPKR(line.rate) + '</td>' +
          '<td class="py-2 px-2.5 text-right font-black text-slate-900">' + formatPKR(lineTotal) + '</td>' +
          '</tr>';
      }).join('');

      return '<div class="doc-sheet p-6 sm:p-8 space-y-5 text-slate-900">' +
        '<div class="flex items-start justify-between gap-4 border-b-2 border-emerald-700 pb-4">' +
        '<div>' +
        '<span class="px-2.5 py-0.5 rounded-full bg-emerald-100 text-emerald-900 text-[10px] font-black uppercase">Official Itemized Bill of Quantities (BOQ)</span>' +
        '<h2 class="text-xl sm:text-2xl font-black text-slate-900 mt-1">' + escapeHtml(est.projectTitle) + '</h2>' +
        '<div class="text-xs text-slate-600 mt-1">Date: <strong>' + today + '</strong> • Package: <strong>' + modeLabel + '</strong> • Plot Size: <strong>' + est.areaValue + ' ' + escapeHtml(est.areaUnit) + '</strong> (' + Math.round(m.plotSqFt).toLocaleString() + ' sq.ft)</div>' +
        '<div class="text-xs text-slate-600 mt-0.5">Structure: <strong>' + escapeHtml(formatFloorSummary(est.floors)) + '</strong> • Est. Covered Area: <strong>' + m.coveredSqFt.toLocaleString() + ' sq.ft</strong></div>' +
        '</div>' +
        '<div class="shrink-0">' + alphaEmblemSvg(46) + '</div>' +
        '</div>' +
        '<div class="border border-slate-300 rounded-xl overflow-hidden">' +
        '<table class="w-full text-xs text-left border-collapse">' +
        '<thead class="bg-slate-900 text-white font-black">' +
        '<tr>' +
        '<th class="py-2.5 px-2.5 w-10">#</th>' +
        '<th class="py-2.5 px-2.5">Description / Trade Item</th>' +
        '<th class="py-2.5 px-2.5 text-right">Qty</th>' +
        '<th class="py-2.5 px-2.5 text-center">Unit</th>' +
        '<th class="py-2.5 px-2.5 text-right">Unit Rate</th>' +
        '<th class="py-2.5 px-2.5 text-right">Total Amount</th>' +
        '</tr>' +
        '</thead>' +
        '<tbody>' + rowsHtml + '</tbody>' +
        '</table>' +
        '</div>' +
        '<div class="flex flex-col sm:flex-row justify-between gap-6 pt-2">' +
        '<div class="text-[11px] text-slate-500 space-y-1 max-w-md">' +
        '<div class="font-black text-slate-700 uppercase">BOQ Notes:</div>' +
        '<div>• Foundation & earthwork calculated once on plot footprint; superstructure scaled per floor.</div>' +
        '<div>• Rates reflect live PKR market rates in Rawalpindi, Islamabad & Murree.</div>' +
        '<div>• Issued from: ' + escapeHtml(state.companyInfo.address) + '</div>' +
        '</div>' +
        '<div class="w-full sm:w-80 bg-slate-50 rounded-2xl p-4 border border-slate-200 space-y-1.5 text-xs">' +
        '<div class="flex justify-between"><span class="text-slate-600">Direct Works Subtotal:</span><span class="font-black text-slate-900">' + formatPKR(m.scaledDirectCost) + '</span></div>' +
        '<div class="flex justify-between"><span class="text-slate-600">Overhead (' + est.overheadPct + '%):</span><span class="font-bold text-slate-800">' + formatPKR(m.overheadCost) + '</span></div>' +
        '<div class="flex justify-between"><span class="text-slate-600">Contractor Profit (' + est.profitPct + '%):</span><span class="font-bold text-slate-800">' + formatPKR(m.profitCost) + '</span></div>' +
        '<div class="flex justify-between"><span class="text-slate-600">Applicable Tax (' + est.taxPct + '%):</span><span class="font-bold text-slate-800">' + formatPKR(m.taxCost) + '</span></div>' +
        '<div class="flex justify-between border-t border-slate-300 pt-1.5 text-sm"><span class="font-black text-emerald-900">Grand Total (PKR):</span><span class="font-black text-emerald-800">' + formatPKR(m.grandTotal) + '</span></div>' +
        '<div class="flex justify-between text-[11px] text-slate-500 pt-0.5"><span>Effective Rate / Covered Sq.Ft:</span><span class="font-bold text-slate-700">' + formatPKR(m.ratePerSqFt) + ' / sq.ft</span></div>' +
        '</div>' +
        '</div>' +
        '<div class="pt-6 border-t border-slate-200 flex flex-col sm:flex-row sm:items-end justify-between gap-6">' +
        '<div class="text-xs text-slate-500">Prepared by: <strong>' + escapeHtml(state.activeUser.name) + '</strong> (' + escapeHtml(state.activeUser.userId) + ')</div>' +
        '<div class="sm:text-right min-w-[220px]">' +
        '<div class="font-serif italic text-lg font-bold text-slate-900 border-b border-slate-800 pb-1 px-2">' + escapeHtml(state.companyInfo.ceoName) + '</div>' +
        '<div class="text-xs font-black text-slate-900 mt-1">' + escapeHtml(state.companyInfo.ceoName) + '</div>' +
        '<div class="text-[11px] font-bold text-emerald-700">CEO — ' + escapeHtml(state.companyInfo.name) + '</div>' +
        '</div>' +
        '</div>' +
        '</div>';
    }

    function renderTopRevenueAndPostings() {
      var totalRev = state.projectsRevenue.reduce(function (a, b) { return a + Number(b.revenue || 0); }, 0);
      var totalProfit = state.projectsRevenue.reduce(function (a, b) { return a + Number(b.profit || 0); }, 0);
      var totalCollected = state.projectsRevenue.reduce(function (a, b) { return a + Number(b.collected || 0); }, 0);

      var pills = state.projectsRevenue.map(function (p) {
        return '<div class="px-3 py-1 rounded-lg bg-slate-800/90 border border-slate-700 flex items-center gap-2 shrink-0">' +
          '<span class="font-bold text-slate-100">' + escapeHtml(p.name) + '</span>' +
          '<span class="px-1.5 py-0.5 rounded bg-emerald-500/20 text-emerald-300 font-black">' + formatShortPKR(p.revenue) + '</span>' +
          '</div>';
      }).join('');

      return '<div class="no-print bg-slate-900 text-white border-b border-slate-800 px-3 sm:px-6 py-2.5">' +
        '<div class="max-w-7xl mx-auto space-y-2">' +
        '<div class="flex flex-wrap items-center justify-between gap-2 text-xs">' +
        '<div class="flex items-center gap-2 min-w-0">' +
        '<span class="px-2 py-0.5 rounded bg-emerald-500/20 text-emerald-300 border border-emerald-500/40 text-[10px] font-black uppercase shrink-0">Company Posting</span>' +
        '<span class="text-slate-200 truncate">' + escapeHtml(state.topPostings[0] || '') + '</span>' +
        '</div>' +
        '<div class="flex items-center gap-3 text-[11px] font-bold shrink-0">' +
        '<span class="text-sky-300">Total Revenue: ' + formatShortPKR(totalRev) + '</span>' +
        '<span class="text-emerald-300">Profit: ' + formatShortPKR(totalProfit) + '</span>' +
        '<span class="text-amber-300">Collected: ' + formatShortPKR(totalCollected) + '</span>' +
        '</div>' +
        '</div>' +
        '<div class="flex items-center gap-2 overflow-x-auto pb-1 custom-scroll text-[11px]">' + pills + '</div>' +
        '</div>' +
        '</div>';
    }

    function renderMainHeader() {
      var u = state.activeUser;
      var ceoPhoto = state.companyInfo.ceoPhotoUrl || u.photoUrl;
      var badgeClass = u.dept === 'CEO'
        ? 'bg-emerald-100 text-emerald-900 border-emerald-300'
        : u.dept === 'Client'
        ? 'bg-indigo-100 text-indigo-900 border-indigo-300'
        : u.dept === 'HR'
        ? 'bg-amber-100 text-amber-900 border-amber-300'
        : 'bg-sky-100 text-sky-900 border-sky-300';

      var allowed = allowedTabs();
      var navBtns = ALL_TABS.filter(function (t) { return allowed.indexOf(t.id) !== -1; }).map(function (t) {
        var active = state.activeTab === t.id;
        return '<button type="button" onclick="state.activeTab=\'' + t.id + '\'; persistState(); renderApp();" class="px-3.5 py-1.5 rounded-xl text-xs font-extrabold whitespace-nowrap transition cursor-pointer ' +
          (active ? 'bg-slate-900 text-white shadow-xs' : 'bg-slate-100 hover:bg-slate-200 text-slate-700') + '">' +
          escapeHtml(t.label) + '</button>';
      }).join('');

      return '<header class="no-print bg-white border-b border-slate-200 sticky top-0 z-30">' +
        '<div class="max-w-7xl mx-auto px-3 sm:px-6 py-3 flex flex-wrap items-center justify-between gap-3">' +
        '<div class="flex items-center gap-3">' +
        alphaEmblemSvg(42) +
        '<div class="hidden md:block border-l border-slate-200 pl-3">' +
        '<div class="text-xs font-black text-slate-900">ERP v2.0 Enterprise</div>' +
        '<div class="text-[11px] text-slate-500 truncate max-w-md">' + escapeHtml(state.companyInfo.address) + '</div>' +
        '</div>' +
        '</div>' +
        '<div class="flex flex-wrap items-center gap-2">' +
        '<div class="flex items-center gap-2 bg-slate-50 border border-slate-200 rounded-2xl px-2.5 py-1.5">' +
        '<img src="' + (u.photoUrl || ceoPhoto) + '" alt="' + escapeHtml(u.name) + '" class="w-8 h-8 rounded-xl object-cover border border-slate-200" />' +
        '<div class="leading-tight pr-1">' +
        '<div class="text-xs font-black text-slate-900"><span class="font-mono text-sky-700">' + escapeHtml(u.userId) + '</span> • ' + escapeHtml(u.name) + '</div>' +
        '<span class="inline-block px-1.5 py-0.2 rounded border text-[10px] font-bold ' + badgeClass + '">' + escapeHtml(u.roleLabel || u.role) + ' • Dept: ' + escapeHtml(u.dept) + '</span>' +
        '</div>' +
        '</div>' +
        '<button type="button" onclick="openAuthModal()" class="px-3.5 py-2 rounded-xl alpha-grad text-white font-black text-xs shadow cursor-pointer">🔄 Switch ID</button>' +
        '<button type="button" onclick="openSyncModal()" class="px-3 py-2 rounded-xl bg-emerald-50 hover:bg-emerald-100 text-emerald-900 border border-emerald-200 font-black text-xs cursor-pointer">📲 WhatsApp Share</button>' +
        '<button type="button" onclick="localStorage.removeItem(ERP_STORAGE_KEY); state = defaultState(); showToast(\'Demo data reset.\'); renderApp();" class="px-3 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold text-xs cursor-pointer">Reset Demo</button>' +
        '</div>' +
        '</div>' +
        '<nav class="max-w-7xl mx-auto px-3 sm:px-6 pb-2.5 flex items-center gap-1.5 overflow-x-auto custom-scroll">' + navBtns + '</nav>' +
        '</header>';
    }

    function renderDashboardTab() {
      var ceo = isCEO();
      var ceoPhoto = state.companyInfo.ceoPhotoUrl || 'https://placehold.co/112x112/0f172a/ffffff?text=SL';
      var totalRev = state.projectsRevenue.reduce(function (a, b) { return a + Number(b.revenue || 0); }, 0);
      var totalProfit = state.projectsRevenue.reduce(function (a, b) { return a + Number(b.profit || 0); }, 0);
      var totalCollected = state.projectsRevenue.reduce(function (a, b) { return a + Number(b.collected || 0); }, 0);
      var estMath = computeEstimation();
      var totalVisits = state.inventory.reduce(function (s, u) { return s + Number(u.visitsCount || 0); }, 0);
      var avgStars = state.clientTracking.reviews.length
        ? (state.clientTracking.reviews.reduce(function (s, r) { return s + Number(r.stars || 5); }, 0) / state.clientTracking.reviews.length).toFixed(1)
        : '5.0';

      var sectorCards = [
        { name: 'Client Transparency Portal', kpi: totalVisits + ' Site Visits • ' + avgStars + ' ★ Client Rating', pct: 95, tab: 'client_portal' },
        { name: 'Sales & CRM', kpi: state.leads.length + ' Leads • ' + formatShortPKR(state.leads.reduce(function (s, x) { return s + Number(x.budget || 0); }, 0)), pct: Math.min(100, state.leads.length * 25), tab: 'crm_sales' },
        { name: 'Marketing', kpi: state.campaigns.reduce(function (s, c) { return s + Number(c.leadsGenerated || 0); }, 0) + ' Leads • ' + state.campaigns.length + ' Campaigns', pct: Math.min(100, state.campaigns.length * 40), tab: 'marketing' },
        { name: 'Constructions & BOQ', kpi: 'Est ' + formatShortPKR(estMath.grandTotal) + ' • ' + state.estimator.boqLines.length + ' BOQ Items', pct: 78, tab: 'estimation_boq' },
        { name: 'Finance, Rates & Vendors', kpi: state.vendors.length + ' Vendors • Payable ' + formatShortPKR(state.vendors.reduce(function (s, v) { return s + Number(v.balance || 0); }, 0)), pct: 82, tab: 'rates_vendors' },
        { name: 'Suppliers & Inventory', kpi: state.inventory.length + ' Properties • Sale/Rent/Negotiation Live', pct: 85, tab: 'inventory_property' },
        { name: 'Legal & Master Docs', kpi: state.docEditor.docType.split(' ')[0] + ' • ' + state.docEditor.recipientName, pct: 88, tab: 'doc_editor' },
        { name: 'HR & Staff IDs', kpi: state.users.length + ' Active IDs • ' + state.issuedNocs.length + ' NOCs Issued', pct: 100, tab: 'hr_noc' }
      ];

      return '<div class="space-y-6">' +
        '<div class="alpha-card p-5 flex flex-col lg:flex-row lg:items-center justify-between gap-4">' +
        '<div class="flex items-center gap-4">' +
        '<img src="' + ceoPhoto + '" alt="CEO Saif Liaquat" class="w-20 h-20 rounded-2xl object-cover border-2 border-emerald-500/40 shrink-0" />' +
        '<div>' +
        '<div class="flex flex-wrap items-center gap-2">' +
        '<span class="px-2.5 py-0.5 rounded-full bg-emerald-100 text-emerald-900 text-[10px] font-black uppercase">CEO Super Admin • CEO-001</span>' +
        '<span class="text-xs text-slate-500">' + escapeHtml(state.companyInfo.address) + '</span>' +
        '</div>' +
        '<h1 class="text-xl sm:text-2xl font-black text-slate-900 mt-1">CEO ' + escapeHtml(state.companyInfo.ceoName) + ' — ' + escapeHtml(state.companyInfo.name) + '</h1>' +
        '<p class="text-xs text-slate-600 mt-0.5">Watching all sectors, Client Transparency Portal, calibrated BOQ, and live activities.</p>' +
        (ceo ? '<div class="mt-2.5 flex flex-wrap items-center gap-2">' +
          '<label class="px-3 py-1.5 rounded-xl bg-slate-900 hover:bg-slate-800 text-white text-xs font-bold cursor-pointer">📷 Upload CEO Photo<input type="file" accept="image/*" class="hidden" onchange="uploadCEOPhoto(this)" /></label>' +
          '<button type="button" onclick="state.activeTab=\'client_portal\'; persistState(); renderApp();" class="px-3 py-1.5 rounded-xl bg-indigo-50 hover:bg-indigo-100 text-indigo-950 border border-indigo-200 text-xs font-bold cursor-pointer">👁️ Open Client Transparency Dept</button>' +
          '<button type="button" onclick="state.activeTab=\'estimation_boq\'; persistState(); renderApp();" class="px-3 py-1.5 rounded-xl bg-sky-50 hover:bg-sky-100 text-sky-900 border border-sky-200 text-xs font-bold cursor-pointer">📐 Open Auto-BOQ & Print</button>' +
          '</div>' : '') +
        '</div>' +
        '</div>' +
        '<div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5 shrink-0">' +
        '<div class="p-3 rounded-xl bg-slate-50 border border-slate-200"><div class="text-[10px] font-bold text-slate-500">Portfolio Revenue</div><div class="text-sm font-black text-slate-900 mt-0.5">' + formatShortPKR(totalRev) + '</div></div>' +
        '<div class="p-3 rounded-xl bg-emerald-50 border border-emerald-200"><div class="text-[10px] font-bold text-emerald-700">Estimated Profit</div><div class="text-sm font-black text-emerald-900 mt-0.5">' + formatShortPKR(totalProfit) + '</div></div>' +
        '<div class="p-3 rounded-xl bg-sky-50 border border-sky-200"><div class="text-[10px] font-bold text-sky-700">Client Collected</div><div class="text-sm font-black text-sky-900 mt-0.5">' + formatShortPKR(totalCollected) + '</div></div>' +
        '<div class="p-3 rounded-xl bg-amber-50 border border-amber-200"><div class="text-[10px] font-bold text-amber-800">Active Estimate</div><div class="text-sm font-black text-amber-950 mt-0.5">' + formatShortPKR(estMath.grandTotal) + '</div></div>' +
        '</div>' +
        '</div>' +
        '<div class="alpha-card p-5 space-y-3 text-xs">' +
        '<div><h2 class="text-base font-black text-slate-900">All Departments & Sectors KPI Progress Watch</h2><p class="text-slate-500">Click any sector card to inspect or manage that module</p></div>' +
        '<div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3">' +
        sectorCards.map(function (s) {
          return '<div onclick="state.activeTab=\'' + s.tab + '\'; persistState(); renderApp();" class="p-3.5 rounded-2xl bg-slate-50 hover:bg-emerald-50/40 border border-slate-200 cursor-pointer space-y-2">' +
            '<div class="flex items-center justify-between gap-2"><span class="font-black text-slate-900">' + escapeHtml(s.name) + '</span><span class="text-[11px] font-black text-emerald-700">' + s.pct + '%</span></div>' +
            '<div class="text-slate-600 font-semibold">' + escapeHtml(s.kpi) + '</div>' +
            '<div class="w-full h-2 bg-slate-200 rounded-full overflow-hidden"><div class="h-full alpha-grad rounded-full" style="width:' + s.pct + '%;"></div></div>' +
            '</div>';
        }).join('') +
        '</div>' +
        '</div>' +
        '<div class="alpha-card p-5 space-y-3 text-xs">' +
        '<div class="flex flex-wrap items-center justify-between gap-2">' +
        '<div><h2 class="text-base font-black text-slate-900">Live Cross-Department Activity Watch</h2><p class="text-slate-500">Real-time activity feed across Client Portal, HR Admin, and Staff IDs</p></div>' +
        '<button type="button" onclick="state.activityLog = []; persistState(); showToast(\'Activity log cleared\'); renderApp();" class="px-3 py-1.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold cursor-pointer">Clear Log</button>' +
        '</div>' +
        '<div class="overflow-x-auto border border-slate-200 rounded-2xl">' +
        '<table class="w-full text-left border-collapse">' +
        '<thead class="bg-slate-100 text-slate-700 font-black"><tr><th class="p-3">Time</th><th class="p-3">ID & Name</th><th class="p-3">Department</th><th class="p-3">Action</th><th class="p-3">Details</th></tr></thead>' +
        '<tbody class="divide-y divide-slate-100">' +
        state.activityLog.map(function (a) {
          return '<tr><td class="p-3 font-mono text-slate-500 whitespace-nowrap">' + escapeHtml(a.time) + '</td><td class="p-3 font-black text-slate-900">' + escapeHtml(a.actor) + '</td><td class="p-3"><span class="px-2 py-0.5 rounded bg-sky-100 text-sky-900 font-bold">' + escapeHtml(a.dept) + '</span></td><td class="p-3 font-bold text-slate-800">' + escapeHtml(a.action) + '</td><td class="p-3 text-slate-600">' + escapeHtml(a.details) + '</td></tr>';
        }).join('') +
        '</tbody></table></div></div></div>';
    }

    // =========================================================================
    // NEW: CLIENT DEPARTMENT & 100% TRANSPARENCY PORTAL
    // =========================================================================
    function setClientReviewStars(starCount) {
      window.__selectedReviewStars = Number(starCount || 5);
      renderApp();
    }

    function submitClientReview() {
      var nameEl = document.getElementById('client-rev-name');
      var unitEl = document.getElementById('client-rev-unit');
      var textEl = document.getElementById('client-rev-comment');
      var stars = window.__selectedReviewStars || 5;
      var clientName = (nameEl && nameEl.value.trim()) || state.activeUser.name || 'Verified Client';
      var unitCode = (unitEl && unitEl.value) || 'INV-PE3-1002';
      var comment = (textEl && textEl.value.trim()) || '';
      if (!comment) {
        showToast('Please write a short review before submitting.');
        return;
      }
      state.clientTracking.reviews.unshift({
        clientName: clientName,
        unitCode: unitCode,
        stars: stars,
        comment: comment,
        date: new Date().toISOString().slice(0, 10)
      });
      logActivity('Client Review & Rating', clientName + ' rated ' + stars + ' ★ on ' + unitCode);
      persistState();
      showToast('Thank you! Your ' + stars + '-star review is live.');
      renderApp();
    }

    function updateClientUnitField(idx, field, value) {
      if (!state.inventory[idx]) return;
      state.inventory[idx][field] = (field === 'visitsCount' || field === 'progressPct' || field === 'price' || field === 'rentMonthly')
        ? Number(value || 0)
        : value;
      logActivity('Updated Client Transparency Data', state.inventory[idx].code + ' • ' + field + ' -> ' + value);
      persistState();
      showToast('Updated ' + state.inventory[idx].code);
      renderApp();
    }

    function renderClientPortalTab() {
      var editable = canEditInventoryAndProgress();
      var selectedCode = state.clientTracking.selectedUnitCode || (state.inventory[0] && state.inventory[0].code);
      var activeUnit = state.inventory[0];
      for (var i = 0; i < state.inventory.length; i++) {
        if (state.inventory[i].code === selectedCode) { activeUnit = state.inventory[i]; break; }
      }

      var totalVisits = state.inventory.reduce(function (s, u) { return s + Number(u.visitsCount || 0); }, 0);
      var rentedCount = state.inventory.filter(function (u) { return u.status === 'Rented'; }).length;
      var notRentedCount = state.inventory.filter(function (u) { return u.status !== 'Rented'; }).length;
      var negotiationCount = state.inventory.filter(function (u) { return u.status === 'Under Sale Negotiation' || u.status === 'Reserved'; }).length;
      var avgStars = state.clientTracking.reviews.length
        ? (state.clientTracking.reviews.reduce(function (s, r) { return s + Number(r.stars || 5); }, 0) / state.clientTracking.reviews.length).toFixed(1)
        : '5.0';

      var activeStarChoice = window.__selectedReviewStars || 5;
      var starPickerHtml = [1, 2, 3, 4, 5].map(function (st) {
        var active = st <= activeStarChoice;
        return '<button type="button" onclick="setClientReviewStars(' + st + ')" class="px-2.5 py-1 rounded-lg border text-sm font-black cursor-pointer ' +
          (active ? 'bg-amber-400 text-slate-950 border-amber-500' : 'bg-slate-100 text-slate-400 border-slate-200') + '">' + st + ' ★</button>';
      }).join('');

      var unitOptions = state.inventory.map(function (u) {
        return '<option value="' + escapeHtml(u.code) + '"' + (u.code === activeUnit.code ? ' selected' : '') + '>' + escapeHtml(u.code) + ' — ' + escapeHtml(u.title) + '</option>';
      }).join('');

      var inventoryCardsHtml = state.inventory.map(function (unit, idx) {
        var badge = unit.status === 'Available' ? 'bg-emerald-100 text-emerald-900'
          : unit.status === 'Rented' ? 'bg-indigo-100 text-indigo-900'
          : unit.status === 'Under Sale Negotiation' ? 'bg-amber-100 text-amber-950'
          : 'bg-sky-100 text-sky-900';

        return '<div class="p-4 rounded-2xl bg-slate-50 border border-slate-200 space-y-3">' +
          '<div class="flex flex-wrap items-start justify-between gap-2">' +
          '<div>' +
          '<span class="font-mono text-[11px] font-black text-sky-700">' + escapeHtml(unit.code) + '</span>' +
          '<h4 class="font-black text-slate-900 text-sm mt-0.5">' + escapeHtml(unit.title) + '</h4>' +
          '<div class="text-slate-500">' + escapeHtml(unit.location) + ' • ' + escapeHtml(unit.area) + '</div>' +
          '</div>' +
          '<span class="px-2.5 py-1 rounded-full text-[10px] font-black ' + badge + '">' + escapeHtml(unit.status) + '</span>' +
          '</div>' +

          '<div class="grid grid-cols-2 sm:grid-cols-4 gap-2 bg-white p-3 rounded-xl border border-slate-200">' +
          '<div><div class="text-[10px] text-slate-400 font-bold">Sale Price</div><div class="font-black text-slate-900">' + formatShortPKR(unit.price) + '</div></div>' +
          '<div><div class="text-[10px] text-slate-400 font-bold">Monthly Rent</div><div class="font-black text-indigo-800">' + formatPKR(unit.rentMonthly) + '/mo</div></div>' +
          '<div><div class="text-[10px] text-slate-400 font-bold">People Visited</div><div class="font-black text-emerald-700">' + Number(unit.visitsCount || 0) + ' Visits</div></div>' +
          '<div><div class="text-[10px] text-slate-400 font-bold">Build Progress</div><div class="font-black text-sky-800">' + Number(unit.progressPct || 0) + '% Complete</div></div>' +
          '</div>' +

          '<div class="space-y-1 text-[11px]">' +
          '<div><strong class="text-slate-700">Rental Status:</strong> <span class="text-slate-600">' + escapeHtml(unit.rentStatus) + '</span></div>' +
          '<div><strong class="text-slate-700">Sale / Negotiation Update:</strong> <span class="text-slate-600">' + escapeHtml(unit.negotiationNote) + '</span></div>' +
          '<div><strong class="text-slate-700">Construction Phase:</strong> <span class="text-emerald-800 font-bold">' + escapeHtml(unit.constructionPhase) + '</span></div>' +
          '<div><strong class="text-slate-700">Timeframe:</strong> <span class="font-mono text-slate-600">' + escapeHtml(unit.startDate) + ' → ' + escapeHtml(unit.targetDate) + '</span></div>' +
          '</div>' +

          '<div class="w-full h-2.5 bg-slate-200 rounded-full overflow-hidden"><div class="h-full alpha-grad rounded-full" style="width:' + Math.min(100, Number(unit.progressPct || 0)) + '%;"></div></div>' +

          (editable ? '<div class="pt-2 border-t border-slate-200 grid grid-cols-2 sm:grid-cols-4 gap-2">' +
            '<div><label class="text-[10px] font-bold text-slate-500 block">Sale / Rent Status</label>' +
            '<select onchange="updateClientUnitField(' + idx + ', \'status\', this.value)" class="w-full px-2 py-1 rounded-lg border border-slate-300 bg-white font-bold text-[11px]">' +
            '<option value="Available"' + (unit.status === 'Available' ? ' selected' : '') + '>Available</option>' +
            '<option value="Under Sale Negotiation"' + (unit.status === 'Under Sale Negotiation' ? ' selected' : '') + '>Under Sale Negotiation</option>' +
            '<option value="Rented"' + (unit.status === 'Rented' ? ' selected' : '') + '>Rented</option>' +
            '<option value="Not Rented Yet"' + (unit.status === 'Not Rented Yet' ? ' selected' : '') + '>Not Rented Yet</option>' +
            '<option value="Sold"' + (unit.status === 'Sold' ? ' selected' : '') + '>Sold</option>' +
            '</select></div>' +
            '<div><label class="text-[10px] font-bold text-slate-500 block">Site Visits Count</label><input type="number" value="' + Number(unit.visitsCount || 0) + '" onchange="updateClientUnitField(' + idx + ', \'visitsCount\', this.value)" class="w-full px-2 py-1 rounded-lg border border-slate-300 bg-white font-bold text-[11px]" /></div>' +
            '<div><label class="text-[10px] font-bold text-slate-500 block">Progress %</label><input type="number" min="0" max="100" value="' + Number(unit.progressPct || 0) + '" onchange="updateClientUnitField(' + idx + ', \'progressPct\', this.value)" class="w-full px-2 py-1 rounded-lg border border-slate-300 bg-white font-bold text-[11px]" /></div>' +
            '<div><label class="text-[10px] font-bold text-slate-500 block">Target Completion</label><input type="date" value="' + escapeHtml(unit.targetDate) + '" onchange="updateClientUnitField(' + idx + ', \'targetDate\', this.value)" class="w-full px-2 py-1 rounded-lg border border-slate-300 bg-white font-bold text-[11px]" /></div>' +
            '<div class="col-span-2 sm:col-span-4"><label class="text-[10px] font-bold text-slate-500 block">Live Negotiation & Construction Phase Note</label><input value="' + escapeHtml(unit.negotiationNote) + '" onchange="updateClientUnitField(' + idx + ', \'negotiationNote\', this.value)" class="w-full px-2 py-1 rounded-lg border border-slate-300 bg-white text-[11px]" /></div>' +
            '</div>' : '') +
          '</div>';
      }).join('');

      var phasesHtml = (state.clientTracking.phases || []).map(function (ph, pIdx) {
        var stBadge = ph.status === 'Completed' ? 'bg-emerald-100 text-emerald-900'
          : ph.status === 'In Progress' ? 'bg-amber-100 text-amber-950'
          : 'bg-slate-200 text-slate-700';

        return '<div class="p-3.5 rounded-xl bg-slate-50 border border-slate-200 space-y-2">' +
          '<div class="flex flex-wrap items-center justify-between gap-2">' +
          '<div class="font-black text-slate-900">' + escapeHtml(ph.name) + '</div>' +
          '<span class="px-2 py-0.5 rounded-full text-[10px] font-black ' + stBadge + '">' + escapeHtml(ph.status) + ' • ' + ph.pct + '%</span>' +
          '</div>' +
          '<div class="flex flex-wrap items-center justify-between gap-2 text-[11px] text-slate-500">' +
          '<span>Timeframe: <strong class="font-mono text-slate-700">' + escapeHtml(ph.timeframe) + '</strong></span>' +
          (editable ? '<div class="flex items-center gap-1.5">' +
            '<input type="number" min="0" max="100" value="' + ph.pct + '" onchange="state.clientTracking.phases[' + pIdx + '].pct=Number(this.value||0); state.clientTracking.phases[' + pIdx + '].status=Number(this.value||0)>=100?\'Completed\':Number(this.value||0)>0?\'In Progress\':\'Scheduled\'; logActivity(\'Updated Phase Progress\', state.clientTracking.phases[' + pIdx + '].name + \' -> \' + this.value + \'%\'); persistState(); renderApp();" class="w-16 px-2 py-0.5 rounded border border-slate-300 bg-white font-bold" />%' +
            '</div>' : '') +
          '</div>' +
          '<div class="w-full h-2 bg-slate-200 rounded-full overflow-hidden"><div class="h-full alpha-grad rounded-full" style="width:' + Math.min(100, Number(ph.pct || 0)) + '%;"></div></div>' +
          '</div>';
      }).join('');

      var reviewsHtml = (state.clientTracking.reviews || []).map(function (rev) {
        var starsStr = '';
        for (var s = 1; s <= 5; s++) {
          starsStr += s <= Number(rev.stars || 5) ? '★' : '☆';
        }
        return '<div class="p-3.5 rounded-2xl bg-slate-50 border border-slate-200 space-y-1">' +
          '<div class="flex items-center justify-between gap-2">' +
          '<div class="font-black text-slate-900">' + escapeHtml(rev.clientName) + ' <span class="font-mono text-[10px] text-sky-700">(' + escapeHtml(rev.unitCode) + ')</span></div>' +
          '<div class="text-amber-500 font-black text-sm tracking-wider">' + starsStr + '</div>' +
          '</div>' +
          '<p class="text-slate-700 leading-relaxed">' + escapeHtml(rev.comment) + '</p>' +
          '<div class="text-[10px] text-slate-400 font-mono">Verified Client Feedback • ' + escapeHtml(rev.date) + '</div>' +
          '</div>';
      }).join('');

      return '<div class="space-y-6 text-xs">' +
        '<div class="alpha-card p-5 flex flex-col lg:flex-row lg:items-center justify-between gap-4">' +
        '<div>' +
        '<span class="px-2.5 py-0.5 rounded-full bg-indigo-100 text-indigo-900 text-[10px] font-black uppercase">100% Open & Transparent Client Department</span>' +
        '<h2 class="text-xl font-black text-slate-900 mt-1">Client Transparency Portal — Live Inventory, Sale, Rent & Construction</h2>' +
        '<p class="text-slate-500 mt-0.5">Real-time visibility into property sales, rentals, site visits, active negotiations, construction phases, timeframes, and client star ratings.</p>' +
        '</div>' +
        '<div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5 shrink-0">' +
        '<div class="p-3 rounded-xl bg-emerald-50 border border-emerald-200"><div class="text-[10px] font-bold text-emerald-800">Total Site Visits</div><div class="text-sm font-black text-emerald-950 mt-0.5">' + totalVisits + ' Visitors</div></div>' +
        '<div class="p-3 rounded-xl bg-indigo-50 border border-indigo-200"><div class="text-[10px] font-bold text-indigo-800">Rented / Open Rent</div><div class="text-sm font-black text-indigo-950 mt-0.5">' + rentedCount + ' Rented / ' + notRentedCount + ' Open</div></div>' +
        '<div class="p-3 rounded-xl bg-amber-50 border border-amber-200"><div class="text-[10px] font-bold text-amber-800">Sale Negotiations</div><div class="text-sm font-black text-amber-950 mt-0.5">' + negotiationCount + ' Active Deals</div></div>' +
        '<div class="p-3 rounded-xl bg-sky-50 border border-sky-200"><div class="text-[10px] font-bold text-sky-800">Client Satisfaction</div><div class="text-sm font-black text-sky-950 mt-0.5">' + avgStars + ' ★ (' + state.clientTracking.reviews.length + ')</div></div>' +
        '</div>' +
        '</div>' +

        '<div class="alpha-card p-5 space-y-4">' +
        '<div class="flex flex-wrap items-center justify-between gap-2">' +
        '<div><h3 class="text-base font-black text-slate-900">Live Inventory: Sale, Rent, Visitors & Negotiation Board</h3><p class="text-slate-500">Every unit shows live visits, rental occupancy, sale negotiation status, and construction timeframe</p></div>' +
        '<button type="button" onclick="shareDirectlyToWhatsApp()" class="px-3.5 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-black cursor-pointer">📲 Share Live Portal Link on WhatsApp</button>' +
        '</div>' +
        '<div class="grid grid-cols-1 lg:grid-cols-2 gap-4">' + inventoryCardsHtml + '</div>' +
        '</div>' +

        '<div class="grid grid-cols-1 lg:grid-cols-12 gap-6">' +
        '<div class="lg:col-span-7 alpha-card p-5 space-y-3.5">' +
        '<div class="flex flex-wrap items-center justify-between gap-2">' +
        '<div><h3 class="text-base font-black text-slate-900">Constructional Phases & Updated Timeframe</h3><p class="text-slate-500">Milestone schedule and live completion percentage</p></div>' +
        '<select onchange="state.clientTracking.selectedUnitCode=this.value; persistState(); renderApp();" class="px-3 py-1.5 rounded-xl border border-slate-300 bg-slate-50 font-bold">' + unitOptions + '</select>' +
        '</div>' +
        '<div class="p-3 rounded-xl bg-sky-50 border border-sky-200 flex flex-wrap items-center justify-between gap-2">' +
        '<div><span class="font-black text-sky-950">' + escapeHtml(activeUnit.title) + '</span> • <span class="text-sky-800 font-bold">' + escapeHtml(activeUnit.constructionPhase) + '</span></div>' +
        '<div class="font-mono font-black text-sky-900">Timeline: ' + escapeHtml(activeUnit.startDate) + ' to ' + escapeHtml(activeUnit.targetDate) + '</div>' +
        '</div>' +
        '<div class="space-y-2.5">' + phasesHtml + '</div>' +
        '</div>' +

        '<div class="lg:col-span-5 alpha-card p-5 space-y-4">' +
        '<div><h3 class="text-base font-black text-slate-900">Client Reviews & 5-Star Ratings</h3><p class="text-slate-500">Rate our transparency, construction quality, and site updates</p></div>' +
        '<div class="p-3.5 rounded-2xl bg-slate-50 border border-slate-200 space-y-2.5">' +
        '<div class="grid grid-cols-1 sm:grid-cols-2 gap-2">' +
        '<input id="client-rev-name" value="' + escapeHtml(state.activeUser.dept === 'Client' ? state.activeUser.name : '') + '" placeholder="Your Name" class="px-3 py-2 rounded-xl border border-slate-300 bg-white font-bold" />' +
        '<select id="client-rev-unit" class="px-3 py-2 rounded-xl border border-slate-300 bg-white font-bold">' + unitOptions + '</select>' +
        '</div>' +
        '<div><div class="text-[11px] font-bold text-slate-700 mb-1">Select Star Rating:</div><div class="flex flex-wrap gap-1.5">' + starPickerHtml + '</div></div>' +
        '<textarea id="client-rev-comment" rows="2" placeholder="Write your feedback on construction progress, BOQ transparency, or site visit..." class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white"></textarea>' +
        '<button type="button" onclick="submitClientReview()" class="w-full py-2 px-4 rounded-xl alpha-grad text-white font-black cursor-pointer">⭐ Submit Review & Star Rating</button>' +
        '</div>' +
        '<div class="space-y-2.5 max-h-72 overflow-y-auto custom-scroll pr-1">' + reviewsHtml + '</div>' +
        '</div>' +
        '</div>' +
        '</div>';
    }

    function addNewLeadFromForm() {
      var cl = (document.getElementById('new-lead-client').value || '').trim();
      var pr = (document.getElementById('new-lead-proj').value || '').trim() || 'Bahria Town Phase 8 Inquiry';
      var bg = Number(document.getElementById('new-lead-budget').value || 25000000);
      if (!cl) { showToast('Enter client name'); return; }
      state.leads.unshift({ id: 'LD-' + (105 + state.leads.length), client: cl, executive: state.activeUser.userId + ' • ' + state.activeUser.name, project: pr, budget: bg, stage: 'QUALIFIED', note: 'Added in CRM' });
      logActivity('Added CRM Lead', cl + ' — ' + formatPKR(bg));
      persistState();
      showToast('Lead added');
      renderApp();
    }

    function updateLeadStage(leadId, newStage) {
      for (var i = 0; i < state.leads.length; i++) {
        if (state.leads[i].id === leadId) {
          state.leads[i].stage = newStage;
          logActivity('Updated CRM Stage', state.leads[i].client + ' -> ' + newStage);
          persistState();
          showToast('Moved ' + state.leads[i].client + ' to ' + newStage);
          renderApp();
          break;
        }
      }
    }

    function renderCrmSalesTab() {
      var stages = ['QUALIFIED', 'PROPOSAL', 'NEGOTIATION', 'WON'];
      return '<div class="space-y-5 text-xs">' +
        '<div class="alpha-card p-5 flex flex-wrap items-center justify-between gap-3">' +
        '<div><h2 class="text-lg font-black text-slate-900">CRM Control & Sales Pipeline</h2><p class="text-slate-500">' + (isCEO() ? 'CEO Super Admin full CRM oversight across all leads & deals.' : 'Sales Department CRM pipeline for client leads and stages.') + '</p></div>' +
        '<div class="flex flex-wrap gap-2">' +
        '<input id="new-lead-client" placeholder="Client Name" class="px-3 py-2 rounded-xl border border-slate-300" />' +
        '<input id="new-lead-proj" placeholder="Project / Plot / Villa" class="px-3 py-2 rounded-xl border border-slate-300" />' +
        '<input id="new-lead-budget" type="number" placeholder="Budget PKR" class="w-32 px-3 py-2 rounded-xl border border-slate-300" />' +
        '<button type="button" onclick="addNewLeadFromForm()" class="px-4 py-2 rounded-xl alpha-grad text-white font-black cursor-pointer">+ New Lead</button>' +
        '</div></div>' +
        '<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4">' +
        stages.map(function (st) {
          var items = state.leads.filter(function (l) { return l.stage === st; });
          return '<div class="alpha-card p-4 space-y-3 bg-slate-50/70">' +
            '<div class="flex items-center justify-between"><span class="font-black text-slate-900">' + st + '</span><span class="px-2 py-0.5 rounded-full bg-white border border-slate-200 font-black">' + items.length + '</span></div>' +
            '<div class="space-y-2.5">' +
            (items.map(function (l) {
              var opts = stages.map(function (s) { return '<option value="' + s + '"' + (s === l.stage ? ' selected' : '') + '>Stage: ' + s + '</option>'; }).join('');
              return '<div class="p-3 rounded-xl bg-white border border-slate-200 space-y-1.5">' +
                '<div class="font-black text-slate-900">' + escapeHtml(l.client) + '</div>' +
                '<div class="text-slate-600">' + escapeHtml(l.project) + '</div>' +
                '<div class="font-black text-emerald-700">' + formatPKR(l.budget) + '</div>' +
                '<div class="text-[11px] text-slate-400">' + escapeHtml(l.executive) + ' • ' + escapeHtml(l.note) + '</div>' +
                '<select onchange="updateLeadStage(\'' + escapeHtml(l.id) + '\', this.value)" class="w-full mt-1 px-2 py-1 rounded-lg border border-slate-300 bg-slate-50 font-bold text-[11px]">' + opts + '</select>' +
                '</div>';
            }).join('') || '<div class="text-slate-400 italic py-4 text-center">No leads in stage</div>') +
            '</div></div>';
        }).join('') +
        '</div></div>';
    }

    function addNewCampaignFromForm() {
      var t = (document.getElementById('new-cmp-title').value || '').trim();
      var b = Number(document.getElementById('new-cmp-budget').value || 150000);
      var ld = Number(document.getElementById('new-cmp-leads').value || 15);
      if (!t) { showToast('Enter campaign title'); return; }
      state.campaigns.unshift({ id: 'CMP-' + (state.campaigns.length + 10), title: t, channel: 'Digital & Outdoor', budget: b, leadsGenerated: ld, status: 'Active', by: state.activeUser.userId + ' • ' + state.activeUser.name });
      logActivity('Added Campaign', t + ' (' + ld + ' leads)');
      persistState();
      showToast('Campaign added');
      renderApp();
    }

    function renderMarketingTab() {
      return '<div class="space-y-5 text-xs">' +
        '<div class="alpha-card p-5 space-y-4">' +
        '<div class="flex flex-wrap items-center justify-between gap-3">' +
        '<div><h2 class="text-lg font-black text-slate-900">Marketing Department — Campaigns & Lead Generation</h2><p class="text-slate-500">Track marketing budgets, channels, and lead capture</p></div>' +
        '<div class="flex flex-wrap gap-2">' +
        '<input id="new-cmp-title" placeholder="Campaign Name" class="px-3 py-2 rounded-xl border border-slate-300" />' +
        '<input id="new-cmp-budget" type="number" placeholder="Budget PKR" class="w-28 px-3 py-2 rounded-xl border border-slate-300" />' +
        '<input id="new-cmp-leads" type="number" placeholder="Leads" class="w-20 px-3 py-2 rounded-xl border border-slate-300" />' +
        '<button type="button" onclick="addNewCampaignFromForm()" class="px-4 py-2 rounded-xl alpha-grad text-white font-black cursor-pointer">+ Add Campaign</button>' +
        '</div></div>' +
        '<div class="grid grid-cols-1 md:grid-cols-2 gap-3.5">' +
        state.campaigns.map(function (c) {
          return '<div class="p-4 rounded-2xl bg-slate-50 border border-slate-200 space-y-1.5">' +
            '<div class="flex items-center justify-between"><span class="font-black text-slate-900 text-sm">' + escapeHtml(c.title) + '</span><span class="px-2 py-0.5 rounded bg-emerald-100 text-emerald-900 text-[10px] font-black">' + escapeHtml(c.status) + '</span></div>' +
            '<div class="text-slate-600">Channel: <strong>' + escapeHtml(c.channel) + '</strong> • Budget: <strong>' + formatPKR(c.budget) + '</strong></div>' +
            '<div class="font-black text-sky-800">Leads Generated: ' + c.leadsGenerated + ' • By: ' + escapeHtml(c.by) + '</div>' +
            '</div>';
        }).join('') +
        '</div></div></div>';
    }

    function renderEstimationBoqTab() {
      var est = state.estimator;
      var m = computeEstimation();

      var marlaOptions = PLOT_SIZE_PRESETS.filter(function (p) { return p.id.indexOf('m-') === 0; }).map(function (p) {
        var sel = est.areaUnit.indexOf('Marla') !== -1 && Number(est.areaValue) === p.value ? ' selected' : '';
        return '<option value="' + p.id + '"' + sel + '>' + escapeHtml(p.label) + '</option>';
      }).join('');

      var kanalOptions = PLOT_SIZE_PRESETS.filter(function (p) { return p.id.indexOf('k-') === 0; }).map(function (p) {
        var sel = est.areaUnit === 'Kanal' && Number(est.areaValue) === p.value ? ' selected' : '';
        return '<option value="' + p.id + '"' + sel + '>' + escapeHtml(p.label) + '</option>';
      }).join('');

      var unitOptions = AREA_UNITS.map(function (u) {
        return '<option value="' + escapeHtml(u) + '"' + (u === est.areaUnit ? ' selected' : '') + '>' + escapeHtml(u) + '</option>';
      }).join('');

      var resOptions = AUTO_BOQ_PRESETS.residential.map(function (p) {
        return '<option value="' + p.id + '"' + (est.selectedFloorPreset === p.id ? ' selected' : '') + '>' + escapeHtml(p.label) + '</option>';
      }).join('');

      var comOptions = AUTO_BOQ_PRESETS.commercial.map(function (p) {
        return '<option value="' + p.id + '"' + (est.selectedFloorPreset === p.id ? ' selected' : '') + '>' + escapeHtml(p.label) + '</option>';
      }).join('');

      var floorButtons = FLOOR_OPTIONS.map(function (fl) {
        var active = est.floors.indexOf(fl) !== -1;
        return '<button type="button" onclick="toggleFloorOption(\'' + fl + '\')" class="px-2.5 py-1 rounded-lg font-extrabold text-[11px] cursor-pointer ' +
          (active ? 'bg-emerald-700 text-white' : 'bg-slate-100 hover:bg-slate-200 text-slate-700') + '">' + fl + '</button>';
      }).join('');

      var boqRows = est.boqLines.map(function (line, idx) {
        var uOpts = MEASURE_UNITS.map(function (u) {
          return '<option value="' + u + '"' + (u === line.unit ? ' selected' : '') + '>' + u + '</option>';
        }).join('');
        return '<tr>' +
          '<td class="p-2"><input value="' + escapeHtml(line.trade) + '" onchange="state.estimator.boqLines[' + idx + '].trade=this.value; persistState(); renderApp();" class="w-full px-2.5 py-1.5 rounded-lg border border-slate-200 font-bold" /></td>' +
          '<td class="p-2"><input type="number" step="0.01" value="' + line.qty + '" onchange="state.estimator.boqLines[' + idx + '].qty=Number(this.value||0); persistState(); renderApp();" class="w-24 px-2.5 py-1.5 rounded-lg border border-slate-200 font-bold" /></td>' +
          '<td class="p-2"><select onchange="state.estimator.boqLines[' + idx + '].unit=this.value; persistState(); renderApp();" class="px-2 py-1.5 rounded-lg border border-slate-200 bg-white font-bold">' + uOpts + '</select></td>' +
          '<td class="p-2"><input type="number" value="' + line.rate + '" onchange="state.estimator.boqLines[' + idx + '].rate=Number(this.value||0); persistState(); renderApp();" class="w-28 px-2.5 py-1.5 rounded-lg border border-slate-200 font-bold" /></td>' +
          '<td class="p-3 text-right font-black text-slate-900">' + formatPKR(Number(line.qty || 0) * Number(line.rate || 0)) + '</td>' +
          '<td class="p-2 text-center"><button type="button" onclick="state.estimator.boqLines.splice(' + idx + ', 1); persistState(); renderApp();" class="px-2 py-1 rounded-lg bg-rose-50 hover:bg-rose-100 text-rose-700 font-bold cursor-pointer">✕</button></td>' +
          '</tr>';
      }).join('');

      return '<div class="space-y-6 text-xs">' +
        '<div class="alpha-card p-5 space-y-4">' +
        '<div class="flex flex-wrap items-center justify-between gap-3 border-b border-slate-100 pb-3">' +
        '<div>' +
        '<span class="px-2.5 py-0.5 rounded-full bg-sky-100 text-sky-900 text-[10px] font-black uppercase">Constructions & BOQ</span>' +
        '<h2 class="text-lg font-black text-slate-900 mt-1">Auto-BOQ & Live PKR Estimation Engine</h2>' +
        '<p class="text-slate-500">Calibrated Footprint Foundation + Per-Floor Superstructure • Plot Sizes: 2 Marla to 10 Kanal</p>' +
        '</div>' +
        '<div class="flex flex-wrap items-center gap-2">' +
        '<select onchange="handleBuildModeChange(this.value)" class="px-3 py-2 rounded-xl border border-slate-300 bg-slate-50 font-black text-slate-900">' +
        '<option value="grey"' + ((est.buildMode || 'grey') === 'grey' ? ' selected' : '') + '>Mode: Grey Structure</option>' +
        '<option value="turnkey"' + (est.buildMode === 'turnkey' ? ' selected' : '') + '>Mode: Luxury Turnkey</option>' +
        '</select>' +
        '<button type="button" onclick="logActivity(\'Opened BOQ Print Preview\', state.estimator.projectTitle); persistState(); openPrintPreview(buildBoqPrintSheetHtml());" class="px-4 py-2 rounded-xl bg-slate-900 hover:bg-slate-800 text-white font-black shadow cursor-pointer">🖨️ Print / PDF BOQ</button>' +
        '<button type="button" onclick="handleSendCostToDocEditor()" class="px-4 py-2 rounded-xl alpha-grad text-white font-black shadow cursor-pointer">📄 Send Cost to Doc Editor</button>' +
        '</div>' +
        '</div>' +
        '<div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-3">' +
        '<div><label class="font-bold text-slate-700 block mb-1">Project / Plot Title</label><input value="' + escapeHtml(est.projectTitle) + '" onchange="state.estimator.projectTitle=this.value; logActivity(\'Updated BOQ Project\', this.value); persistState(); renderApp();" class="w-full px-3 py-2 rounded-xl border border-slate-300 font-bold" /></div>' +
        '<div><label class="font-bold text-slate-700 block mb-1">Quick Plot Size (2M – 10K)</label><select onchange="applyPlotSizePreset(this.value)" class="w-full px-3 py-2 rounded-xl border border-slate-300 font-bold bg-white"><option value="">-- Select Plot Size --</option><optgroup label="Marla Plots (2 to 19 Marla)">' + marlaOptions + '</optgroup><optgroup label="Kanal Plots (1 to 10 Kanal)">' + kanalOptions + '</optgroup></select></div>' +
        '<div><label class="font-bold text-slate-700 block mb-1">Custom Size Value</label><input type="number" step="0.25" value="' + est.areaValue + '" onchange="state.estimator.areaValue=Number(this.value||0); syncBoqFromCurrentInputs(\'BOQ updated for custom size\');" class="w-full px-3 py-2 rounded-xl border border-slate-300 font-bold" /></div>' +
        '<div><label class="font-bold text-slate-700 block mb-1">Area Standard Unit</label><select onchange="state.estimator.areaUnit=this.value; syncBoqFromCurrentInputs(\'BOQ updated\');" class="w-full px-3 py-2 rounded-xl border border-slate-300 font-bold bg-white">' + unitOptions + '</select></div>' +
        '<div><label class="font-bold text-slate-700 block mb-1">Building Storeys Preset</label><div class="flex gap-1.5"><select onchange="applyAutoBoqPreset(this.value)" class="w-full px-3 py-2 rounded-xl border border-slate-300 font-bold bg-white"><option value="">-- Select Storeys --</option><optgroup label="Residential (LG-3 to G+3)">' + resOptions + '</optgroup><optgroup label="Commercial (LG-4 to G+20)">' + comOptions + '</optgroup></select><button type="button" title="Recalculate BOQ" onclick="syncBoqFromCurrentInputs(\'Quantities & Finance rates synced\')" class="px-3 py-2 rounded-xl bg-emerald-700 hover:bg-emerald-800 text-white font-black shrink-0 cursor-pointer">↻</button></div></div>' +
        '</div>' +
        '<div><div class="font-bold text-slate-700 mb-1.5">Active Structure: <span class="text-emerald-800 font-black">' + escapeHtml(formatFloorSummary(est.floors)) + '</span> — Click to toggle floors</div><div class="flex flex-wrap gap-1.5">' + floorButtons + '</div></div>' +
        '<div class="overflow-x-auto border border-slate-200 rounded-2xl">' +
        '<table class="w-full text-left border-collapse">' +
        '<thead class="bg-slate-100 text-slate-700 font-black"><tr><th class="p-3">BOQ Trade / Item</th><th class="p-3">Qty</th><th class="p-3">Unit</th><th class="p-3">Rate (PKR)</th><th class="p-3 text-right">Line Total (PKR)</th><th class="p-3 text-center">Remove</th></tr></thead>' +
        '<tbody class="divide-y divide-slate-100">' + boqRows + '</tbody>' +
        '</table></div>' +
        '<div class="flex flex-wrap items-center justify-between gap-4">' +
        '<button type="button" onclick="state.estimator.boqLines.push({ trade: \'Finishing & MEP Work\', qty: 100, unit: \'Sq.Ft\', rate: 1200 }); logActivity(\'Added BOQ Line\', \'Finishing & MEP Work added\'); persistState(); renderApp();" class="px-3.5 py-2 rounded-xl bg-slate-900 text-white font-black cursor-pointer">+ Add BOQ Line</button>' +
        '<div class="flex flex-wrap items-center gap-3">' +
        '<label class="font-bold text-slate-600">Overhead %: <input type="number" value="' + est.overheadPct + '" onchange="state.estimator.overheadPct=Number(this.value||0); persistState(); renderApp();" class="w-16 px-2 py-1 rounded-lg border border-slate-300 font-bold" /></label>' +
        '<label class="font-bold text-slate-600">Profit %: <input type="number" value="' + est.profitPct + '" onchange="state.estimator.profitPct=Number(this.value||0); persistState(); renderApp();" class="w-16 px-2 py-1 rounded-lg border border-slate-300 font-bold" /></label>' +
        '<label class="font-bold text-slate-600">Tax %: <input type="number" value="' + est.taxPct + '" onchange="state.estimator.taxPct=Number(this.value||0); persistState(); renderApp();" class="w-16 px-2 py-1 rounded-lg border border-slate-300 font-bold" /></label>' +
        '</div></div>' +
        '<div class="grid grid-cols-2 sm:grid-cols-6 gap-3 pt-2">' +
        '<div class="p-3.5 rounded-xl bg-slate-50 border border-slate-200"><div class="text-slate-500">Plot Area</div><div class="font-black text-slate-900 mt-0.5">' + Math.round(m.plotSqFt).toLocaleString() + ' sq.ft</div></div>' +
        '<div class="p-3.5 rounded-xl bg-slate-50 border border-slate-200"><div class="text-slate-500">Covered Area (' + m.floorCount + ' Flr)</div><div class="font-black text-slate-900 mt-0.5">' + m.coveredSqFt.toLocaleString() + ' sq.ft</div></div>' +
        '<div class="p-3.5 rounded-xl bg-sky-50 border border-sky-200"><div class="text-sky-700">Direct Works Cost</div><div class="font-black text-sky-950 mt-0.5">' + formatPKR(m.scaledDirectCost) + '</div></div>' +
        '<div class="p-3.5 rounded-xl bg-amber-50 border border-amber-200"><div class="text-amber-800">Overhead + Profit + Tax</div><div class="font-black text-amber-950 mt-0.5">' + formatPKR(m.overheadCost + m.profitCost + m.taxCost) + '</div></div>' +
        '<div class="p-3.5 rounded-xl bg-slate-50 border border-slate-200"><div class="text-slate-500">Avg Rate / Sq.Ft</div><div class="font-black text-slate-900 mt-0.5">' + formatPKR(m.ratePerSqFt) + '</div></div>' +
        '<div class="p-3.5 rounded-xl bg-emerald-50 border border-emerald-300"><div class="text-emerald-800 font-bold">Grand Total (PKR)</div><div class="font-black text-emerald-950 text-sm mt-0.5">' + formatPKR(m.grandTotal) + '</div></div>' +
        '</div></div></div>';
    }

    function updateMasterRate(idx, val) {
      state.rates[idx].prevRate = state.rates[idx].rate;
      state.rates[idx].rate = Number(val || 0);
      logActivity('Updated Rate', state.rates[idx].name + ' -> PKR ' + Number(val || 0).toLocaleString());
      syncBoqFromCurrentInputs('Updated rate & synced Auto-BOQ for ' + state.rates[idx].name);
    }

    function renderRatesVendorsTab() {
      return '<div class="grid grid-cols-1 lg:grid-cols-12 gap-6 text-xs">' +
        '<div class="lg:col-span-7 alpha-card p-5 space-y-3">' +
        '<h2 class="text-base font-black text-slate-900">Finance & Master Rate Ledger (PKR)</h2>' +
        '<p class="text-slate-500">Editable live PKR rates across Bags, Tons, CFT, Nos, Man-Days, and Hours (auto-syncs with Auto-BOQ)</p>' +
        '<div class="overflow-x-auto border border-slate-200 rounded-2xl">' +
        '<table class="w-full text-left border-collapse">' +
        '<thead class="bg-slate-100 text-slate-700 font-black"><tr><th class="p-3">Item</th><th class="p-3">Category</th><th class="p-3">Unit</th><th class="p-3">Rate (PKR)</th></tr></thead>' +
        '<tbody class="divide-y divide-slate-100">' +
        state.rates.map(function (r, idx) {
          return '<tr>' +
            '<td class="p-2.5 font-bold text-slate-900">' + escapeHtml(r.name) + ' <span class="text-[10px] font-mono text-slate-400">(' + escapeHtml(r.code) + ')</span></td>' +
            '<td class="p-2.5"><span class="px-2 py-0.5 rounded bg-slate-100 font-bold">' + escapeHtml(r.category) + '</span></td>' +
            '<td class="p-2.5 font-bold text-slate-600">' + escapeHtml(r.unit) + '</td>' +
            '<td class="p-2"><input type="number" value="' + r.rate + '" onchange="updateMasterRate(' + idx + ', this.value)" class="w-28 px-2.5 py-1 rounded-lg border border-slate-300 font-black text-slate-900" /></td>' +
            '</tr>';
        }).join('') +
        '</tbody></table></div></div>' +
        '<div class="lg:col-span-5 alpha-card p-5 space-y-3">' +
        '<h2 class="text-base font-black text-slate-900">Suppliers, Vendors & Payables</h2>' +
        '<p class="text-slate-500">Suppliers & vendors for Bahria Town, Islamabad, Rawalpindi & Murree</p>' +
        '<div class="space-y-3">' +
        state.vendors.map(function (v) {
          return '<div class="p-3.5 rounded-xl bg-slate-50 border border-slate-200 space-y-1">' +
            '<div class="flex items-center justify-between gap-2"><span class="font-black text-slate-900">' + escapeHtml(v.company) + '</span><span class="text-amber-700 font-black">' + escapeHtml(v.rating) + '</span></div>' +
            '<div class="text-slate-600">Lead: ' + escapeHtml(v.contact) + ' • Category: <strong>' + escapeHtml(v.category) + '</strong></div>' +
            '<div class="font-black text-sky-900 pt-0.5">Balance Payable: ' + formatPKR(v.balance) + '</div>' +
            '</div>';
        }).join('') +
        '</div></div></div>';
    }

    function updateInventoryStatus(idx, val) {
      state.inventory[idx].status = val;
      logActivity('Updated Inventory Status', state.inventory[idx].title + ' -> ' + val);
      persistState();
      showToast(state.inventory[idx].title + ' -> ' + val);
      renderApp();
    }

    function renderInventoryPropertyTab() {
      return '<div class="alpha-card p-5 space-y-4 text-xs">' +
        '<div><h2 class="text-lg font-black text-slate-900">Real Estate Inventory & Property Register</h2><p class="text-slate-500">Synced directly with the Client Transparency Department</p></div>' +
        '<div class="grid grid-cols-1 md:grid-cols-2 gap-3.5">' +
        state.inventory.map(function (unit, idx) {
          var badge = unit.status === 'Available' ? 'bg-emerald-100 text-emerald-900'
            : unit.status === 'Rented' ? 'bg-indigo-100 text-indigo-900'
            : unit.status === 'Under Sale Negotiation' ? 'bg-amber-100 text-amber-950'
            : 'bg-sky-100 text-sky-900';
          return '<div class="p-4 rounded-2xl bg-slate-50 border border-slate-200 flex flex-col justify-between gap-3">' +
            '<div>' +
            '<div class="flex items-center justify-between gap-2"><span class="font-mono text-[11px] font-bold text-slate-500">' + escapeHtml(unit.code) + '</span><span class="px-2.5 py-0.5 rounded-full text-[10px] font-black ' + badge + '">' + escapeHtml(unit.status) + '</span></div>' +
            '<div class="font-black text-slate-900 text-sm mt-1">' + escapeHtml(unit.title) + '</div>' +
            '<div class="text-slate-600 mt-0.5">' + escapeHtml(unit.location) + ' • ' + escapeHtml(unit.area) + '</div>' +
            '<div class="text-[11px] text-slate-500 mt-1">Visitors: <strong>' + Number(unit.visitsCount || 0) + '</strong> • Progress: <strong>' + Number(unit.progressPct || 0) + '%</strong></div>' +
            '</div>' +
            '<div class="flex items-center justify-between pt-2 border-t border-slate-200/80">' +
            '<div class="font-black text-slate-900 text-sm">' + formatPKR(unit.price) + '</div>' +
            '<select onchange="updateInventoryStatus(' + idx + ', this.value)" class="px-2.5 py-1 rounded-lg border border-slate-300 bg-white font-bold">' +
            '<option value="Available"' + (unit.status === 'Available' ? ' selected' : '') + '>Available</option>' +
            '<option value="Under Sale Negotiation"' + (unit.status === 'Under Sale Negotiation' ? ' selected' : '') + '>Under Sale Negotiation</option>' +
            '<option value="Rented"' + (unit.status === 'Rented' ? ' selected' : '') + '>Rented</option>' +
            '<option value="Not Rented Yet"' + (unit.status === 'Not Rented Yet' ? ' selected' : '') + '>Not Rented Yet</option>' +
            '<option value="Sold"' + (unit.status === 'Sold' ? ' selected' : '') + '>Sold</option>' +
            '</select>' +
            '</div></div>';
        }).join('') +
        '</div></div>';
    }

    function renderDocEditorTab() {
      var d = state.docEditor;
      var docTypes = [
        'Proposal (Cost + Brief + Signature Form)',
        'Executive & Project Report',
        'Quality & Handover Checklist',
        'Handover Letter',
        'Possession Letter',
        'Official Letter / Email Draft',
        'Formal Application',
        'Bilateral Agreement & Terms & Conditions'
      ];

      var typeOpts = docTypes.map(function (t) {
        return '<option value="' + escapeHtml(t) + '"' + (t === d.docType ? ' selected' : '') + '>' + escapeHtml(t) + '</option>';
      }).join('');

      var chkRows = (d.checklistItems || []).map(function (item, i) {
        return '<label class="flex items-center gap-2 p-2 rounded-xl bg-slate-50 border border-slate-200 cursor-pointer">' +
          '<input type="checkbox"' + (item.checked ? ' checked' : '') + ' onchange="state.docEditor.checklistItems[' + i + '].checked=this.checked; persistState(); renderApp();" />' +
          '<span class="text-slate-800">' + escapeHtml(item.label) + '</span>' +
          '</label>';
      }).join('');

      return '<div class="grid grid-cols-1 xl:grid-cols-12 gap-6 text-xs">' +
        '<div class="xl:col-span-5 alpha-card p-5 space-y-3.5">' +
        '<div><span class="px-2.5 py-0.5 rounded-full bg-emerald-100 text-emerald-900 text-[10px] font-black uppercase">1-Click Generator & Legal Editor</span><h2 class="text-lg font-black text-slate-900 mt-1">Master Document & Proposal Editor</h2><p class="text-slate-500">Every document automatically places the SF Alpha Developments logo on the top right.</p></div>' +
        '<div><label class="font-bold text-slate-700 block mb-1">1-Click Document Format</label><select onchange="state.docEditor.docType=this.value; logActivity(\'Changed Document Format\', this.value); persistState(); renderApp();" class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white font-bold">' + typeOpts + '</select></div>' +
        '<div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">' +
        '<div><label class="font-bold text-slate-700 block mb-1">Recipient / Client Name</label><input value="' + escapeHtml(d.recipientName) + '" onchange="state.docEditor.recipientName=this.value; persistState(); renderApp();" class="w-full px-3 py-2 rounded-xl border border-slate-300 font-bold" /></div>' +
        '<div><label class="font-bold text-slate-700 block mb-1">Address / Email / Contact</label><input value="' + escapeHtml(d.recipientContact) + '" onchange="state.docEditor.recipientContact=this.value; persistState(); renderApp();" class="w-full px-3 py-2 rounded-xl border border-slate-300" /></div>' +
        '</div>' +
        '<div><label class="font-bold text-slate-700 block mb-1">Subject / Title</label><input value="' + escapeHtml(d.subject) + '" onchange="state.docEditor.subject=this.value; persistState(); renderApp();" class="w-full px-3 py-2 rounded-xl border border-slate-300 font-bold" /></div>' +
        '<div><label class="font-bold text-slate-700 block mb-1">Brief & Detailed Content</label><textarea rows="3" onchange="state.docEditor.briefSummary=this.value; persistState(); renderApp();" class="w-full px-3 py-2 rounded-xl border border-slate-300">' + escapeHtml(d.briefSummary) + '</textarea></div>' +
        '<div><label class="font-bold text-slate-700 block mb-1">Terms & Conditions</label><textarea rows="3" onchange="state.docEditor.termsAndConditions=this.value; persistState(); renderApp();" class="w-full px-3 py-2 rounded-xl border border-slate-300">' + escapeHtml(d.termsAndConditions) + '</textarea></div>' +
        '<div class="space-y-1.5"><div class="font-bold text-slate-700">Checklist Items</div>' + chkRows + '</div>' +
        '<div class="flex flex-wrap gap-2 pt-2"><button type="button" onclick="openPrintPreview(buildMasterDocumentHtml())" class="px-4 py-2 rounded-xl alpha-grad text-white font-black shadow cursor-pointer">🖨️ Print / PDF View</button></div>' +
        '</div>' +
        '<div class="xl:col-span-7">' + buildMasterDocumentHtml() + '</div>' +
        '</div>';
    }

    function generateSocialDraft() {
      var draft = {
        id: 'SP-' + Math.floor(100 + Math.random() * 899),
        topic: 'Daily Auto Brief (' + new Date().toISOString().slice(0, 10) + ')',
        caption: state.studio.postHeadline + ' — ' + state.studio.postBody,
        channels: state.studio.channels.slice(),
        status: 'Pending CEO Approval'
      };
      state.pendingSocialPosts.unshift(draft);
      logActivity('Generated Social Draft', draft.topic);
      persistState();
      showToast('Generated new daily draft for CEO approval');
      renderApp();
    }

    function approveSocialPost(idx) {
      var item = state.pendingSocialPosts.splice(idx, 1)[0];
      if (item) {
        state.publishedSocialPosts.unshift(Object.assign({}, item, { approvedBy: state.companyInfo.ceoName + ' (CEO)' }));
        logActivity('Approved Social Post', item.topic);
        persistState();
        showToast('Approved & published');
        renderApp();
      }
    }

    function renderSocialStudioTab() {
      var ceo = isCEO();
      var s = state.studio;
      var roomAreaSqFt = Number(s.roomWidthFt || 0) * Number(s.roomLengthFt || 0);
      var wallAreaSqFt = 2 * (Number(s.roomWidthFt || 0) + Number(s.roomLengthFt || 0)) * Number(s.wallHeightFt || 0);

      var pendingHtml = state.pendingSocialPosts.map(function (p, idx) {
        return '<div class="p-3.5 rounded-2xl bg-amber-50/70 border border-amber-200 space-y-2">' +
          '<div class="flex items-center justify-between gap-2"><span class="font-black text-slate-900">' + escapeHtml(p.topic) + '</span><span class="px-2 py-0.5 rounded bg-amber-200 text-amber-950 text-[10px] font-black">' + escapeHtml(p.status) + '</span></div>' +
          '<p class="text-slate-700 leading-relaxed">' + escapeHtml(p.caption) + '</p>' +
          '<div class="flex flex-wrap gap-2 pt-1">' +
          (ceo ? '<button type="button" onclick="approveSocialPost(' + idx + ')" class="px-3 py-1.5 rounded-xl bg-emerald-700 hover:bg-emerald-800 text-white font-black cursor-pointer">✓ Approve & Post (CEO)</button>' : '<span class="text-[11px] font-bold text-amber-900">🔒 Waiting for CEO Saif Liaquat approval</span>') +
          '</div></div>';
      }).join('') || '<div class="p-4 rounded-xl bg-slate-50 border border-slate-200 text-slate-400 italic">No pending posts waiting for approval.</div>';

      var pubHtml = state.publishedSocialPosts.map(function (p) {
        return '<div class="p-3.5 rounded-2xl bg-emerald-50/60 border border-emerald-200 space-y-1.5">' +
          '<div class="flex items-center justify-between gap-2"><span class="font-black text-slate-900">' + escapeHtml(p.topic) + '</span><span class="text-[10px] font-black text-emerald-800">Approved by ' + escapeHtml(p.approvedBy) + '</span></div>' +
          '<p class="text-slate-700">' + escapeHtml(p.caption) + '</p>' +
          '</div>';
      }).join('');

      return '<div class="space-y-6 text-xs">' +
        '<div class="alpha-card p-5 space-y-4">' +
        '<div class="flex flex-wrap items-center justify-between gap-3 border-b border-slate-100 pb-3">' +
        '<div><span class="px-2.5 py-0.5 rounded-full bg-amber-100 text-amber-950 text-[10px] font-black uppercase">CEO Approval Required Before Posting</span><h2 class="text-lg font-black text-slate-900 mt-1">Daily Auto Social Media & Video Post Generator</h2></div>' +
        '<button type="button" onclick="generateSocialDraft()" class="px-4 py-2 rounded-xl alpha-grad text-white font-black shadow cursor-pointer">⚡ Generate Daily Post Draft</button>' +
        '</div>' +
        '<div class="grid grid-cols-1 lg:grid-cols-2 gap-4">' +
        '<div class="space-y-2.5"><div class="font-black text-slate-900">Pending CEO Approval Queue (' + state.pendingSocialPosts.length + ')</div>' + pendingHtml + '</div>' +
        '<div class="space-y-2.5"><div class="font-black text-slate-900">Approved & Published Posts (' + state.publishedSocialPosts.length + ')</div>' + pubHtml + '</div>' +
        '</div></div>' +
        '<div class="grid grid-cols-1 lg:grid-cols-12 gap-6">' +
        '<div class="lg:col-span-6 alpha-card p-5 space-y-3">' +
        '<h3 class="text-base font-black text-slate-900">Content, Graphic & 2D/3D Measurement Studio</h3>' +
        '<div class="grid grid-cols-3 gap-2.5">' +
        '<div><label class="font-bold text-slate-700 block mb-1">Width (ft)</label><input type="number" value="' + s.roomWidthFt + '" onchange="state.studio.roomWidthFt=Number(this.value||0); persistState(); renderApp();" class="w-full px-3 py-2 rounded-xl border border-slate-300 font-bold" /></div>' +
        '<div><label class="font-bold text-slate-700 block mb-1">Length (ft)</label><input type="number" value="' + s.roomLengthFt + '" onchange="state.studio.roomLengthFt=Number(this.value||0); persistState(); renderApp();" class="w-full px-3 py-2 rounded-xl border border-slate-300 font-bold" /></div>' +
        '<div><label class="font-bold text-slate-700 block mb-1">Height (ft)</label><input type="number" value="' + s.wallHeightFt + '" onchange="state.studio.wallHeightFt=Number(this.value||0); persistState(); renderApp();" class="w-full px-3 py-2 rounded-xl border border-slate-300 font-bold" /></div>' +
        '</div>' +
        '<div><label class="font-bold text-slate-700 block mb-1">Interior / Exterior 2D-3D Concept</label><input value="' + escapeHtml(s.facadeStyle) + '" onchange="state.studio.facadeStyle=this.value; persistState(); renderApp();" class="w-full px-3 py-2 rounded-xl border border-slate-300 font-bold" /></div>' +
        '</div>' +
        '<div class="lg:col-span-6 alpha-card p-5 flex flex-col justify-between gap-4 bg-slate-900 text-white">' +
        '<div class="flex items-start justify-between gap-3 border-b border-slate-700 pb-3">' +
        '<div><span class="px-2 py-0.5 rounded bg-emerald-500/20 text-emerald-300 text-[10px] font-black uppercase">2D / 3D Architectural Card</span><h4 class="text-base font-black text-white mt-1">' + escapeHtml(s.postHeadline) + '</h4><div class="text-xs text-slate-300 mt-0.5">' + escapeHtml(s.facadeStyle) + ' • ' + escapeHtml(s.plotSizeLabel) + '</div></div>' +
        '<div class="bg-white rounded-xl px-2.5 py-1.5 shrink-0">' + alphaEmblemSvg(34) + '</div>' +
        '</div>' +
        '<div class="bg-slate-800/90 rounded-2xl p-4 border border-slate-700 flex flex-col sm:flex-row items-center gap-4">' +
        '<svg viewBox="0 0 220 130" class="w-full sm:w-52 h-32 shrink-0">' +
        '<polygon points="110,16 196,58 110,100 24,58" fill="#0f766e" fill-opacity="0.35" stroke="#2dd4bf" stroke-width="2" />' +
        '<polygon points="24,58 110,100 110,118 24,76" fill="#0284c7" fill-opacity="0.45" stroke="#38bdf8" stroke-width="1.5" />' +
        '<polygon points="110,100 196,58 196,76 110,118" fill="#15803d" fill-opacity="0.45" stroke="#4ade80" stroke-width="1.5" />' +
        '<text x="110" y="62" text-anchor="middle" fill="#ffffff" font-size="11" font-weight="bold">' + s.roomWidthFt + 'ft × ' + s.roomLengthFt + 'ft</text>' +
        '<text x="110" y="76" text-anchor="middle" fill="#a7f3d0" font-size="9">H: ' + s.wallHeightFt + 'ft</text>' +
        '</svg>' +
        '<div class="space-y-1.5 text-xs"><div class="text-slate-300">' + escapeHtml(s.postBody) + '</div><div class="pt-1 text-emerald-300 font-black">Floor / Plan Area: ' + roomAreaSqFt.toLocaleString() + ' sq.ft</div><div class="text-sky-300 font-black">Wall / Elevation Surface: ' + wallAreaSqFt.toLocaleString() + ' sq.ft</div></div>' +
        '</div></div></div></div>';
    }

    function issueNewStaffId() {
      var code = (document.getElementById('new-uid-code').value || '').trim().toUpperCase();
      var nm = (document.getElementById('new-uid-name').value || '').trim();
      var pw = (document.getElementById('new-uid-pass').value || '').trim() || 'Staff@123';
      var dp = document.getElementById('new-uid-dept').value || 'Sales';
      if (!code || !nm) { showToast('Enter ID and Name'); return; }
      for (var i = 0; i < state.users.length; i++) {
        if (state.users[i].userId.toLowerCase() === code.toLowerCase()) { showToast('ID already exists'); return; }
      }
      var photoUrl = 'https://placehold.co/80x80/0284c7/ffffff?text=' + encodeURIComponent(nm.slice(0, 2).toUpperCase());
      state.users.push({
        userId: code,
        name: nm,
        email: code.toLowerCase() + '@sfalpha.pk',
        password: pw,
        role: dp === 'HR' ? 'HR_ADMIN' : dp === 'Client' ? 'CLIENT_PORTAL' : 'STAFF',
        roleLabel: dp === 'HR' ? 'HR Admin' : dp === 'Client' ? 'Verified Client' : dp + ' User',
        dept: dp,
        photoUrl: photoUrl
      });
      if (dp !== 'Client') {
        state.staff.push({ id: code, name: nm, designation: dp + ' Member', dept: dp, salary: 120000, photoUrl: photoUrl });
      }
      logActivity('Issued Login ID', code + ' • ' + nm + ' -> ' + dp);
      persistState();
      showToast('Created ID ' + code);
      renderApp();
    }

    function removeStaffAndIssueNoc(idx) {
      var removed = state.staff.splice(idx, 1)[0];
      if (removed) {
        var noc = {
          nocNo: 'SF-NOC-' + new Date().getFullYear() + '-' + String(state.issuedNocs.length + 1).padStart(3, '0'),
          staffName: removed.name,
          designation: removed.designation,
          dept: removed.dept,
          issuedDate: new Date().toISOString().slice(0, 10),
          issuedBy: state.companyInfo.ceoName
        };
        state.issuedNocs.unshift(noc);
        logActivity('Issued Auto-NOC', noc.nocNo + ' for ' + removed.name);
        persistState();
        showToast('Removed ' + removed.name + ' & issued Auto-NOC');
        renderApp();
        openPrintPreview(buildNocSheetHtml(noc));
      }
    }

    function renderHrNocTab() {
      var hrAllowed = isHRAdmin();
      var ceo = isCEO();

      var hrSection = hrAllowed ? '<div class="alpha-card p-5 space-y-4">' +
        '<div><span class="px-2.5 py-0.5 rounded-full bg-amber-100 text-amber-950 text-[10px] font-black uppercase">HR Admin & Staff / Client ID Control</span><h2 class="text-lg font-black text-slate-900 mt-1">Issue Staff or Client ID & Assign Department</h2><p class="text-slate-500">Issue Staff IDs for departments or Client IDs (e.g. CLT-202) for live client portal access.</p></div>' +
        '<div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-2.5 bg-slate-50 p-3.5 rounded-2xl border border-slate-200">' +
        '<input id="new-uid-code" placeholder="ID (e.g. CLT-202)" class="px-3 py-2 rounded-xl border border-slate-300 bg-white font-mono font-bold" />' +
        '<input id="new-uid-name" placeholder="Full Name" class="px-3 py-2 rounded-xl border border-slate-300 bg-white font-bold" />' +
        '<input id="new-uid-pass" placeholder="Password" class="px-3 py-2 rounded-xl border border-slate-300 bg-white font-bold" />' +
        '<select id="new-uid-dept" class="px-3 py-2 rounded-xl border border-slate-300 bg-white font-bold"><option value="Client">Client (Transparency Portal)</option><option value="Sales">Sales</option><option value="Marketing">Marketing</option><option value="Constructions">Constructions</option><option value="Finance">Finance</option><option value="Suppliers">Suppliers</option><option value="Vendor">Vendor</option><option value="Legal">Legal</option><option value="HR">HR</option></select>' +
        '<button type="button" onclick="issueNewStaffId()" class="px-4 py-2 rounded-xl alpha-grad text-white font-black cursor-pointer">+ Issue ID</button>' +
        '</div>' +
        '<div class="overflow-x-auto border border-slate-200 rounded-2xl"><table class="w-full text-left border-collapse">' +
        '<thead class="bg-slate-100 text-slate-700 font-black"><tr><th class="p-3">ID</th><th class="p-3">Name</th><th class="p-3">Role</th><th class="p-3">Department</th><th class="p-3">Password</th></tr></thead>' +
        '<tbody class="divide-y divide-slate-100">' +
        state.users.map(function (u) {
          return '<tr><td class="p-3 font-mono font-black text-sky-800">' + escapeHtml(u.userId) + '</td><td class="p-3 font-bold text-slate-900">' + escapeHtml(u.name) + '</td><td class="p-3"><span class="px-2 py-0.5 rounded bg-slate-100 font-bold">' + escapeHtml(u.roleLabel || u.role) + '</span></td><td class="p-3 font-black text-emerald-800">' + escapeHtml(u.dept) + '</td><td class="p-3 font-mono text-slate-600">' + escapeHtml(u.password) + '</td></tr>';
        }).join('') +
        '</tbody></table></div></div>' : '';

      var staffCards = state.staff.map(function (person, idx) {
        return '<div class="p-4 rounded-2xl bg-slate-50 border border-slate-200 flex flex-col justify-between gap-3">' +
          '<div class="flex items-center gap-3">' +
          '<img src="' + person.photoUrl + '" alt="' + escapeHtml(person.name) + '" class="w-14 h-14 rounded-2xl object-cover border border-slate-200 shrink-0" />' +
          '<div class="min-w-0"><div class="font-black text-slate-900 text-sm truncate">' + escapeHtml(person.name) + '</div><div class="text-slate-600 truncate">' + escapeHtml(person.designation) + '</div><span class="inline-block mt-1 px-2 py-0.5 rounded bg-sky-100 text-sky-900 text-[10px] font-black">' + escapeHtml(person.id) + ' • ' + escapeHtml(person.dept) + '</span></div>' +
          '</div>' +
          '<div class="flex flex-wrap items-center justify-between gap-2 pt-2 border-t border-slate-200">' +
          '<label class="px-2.5 py-1.5 rounded-xl bg-white hover:bg-slate-100 border border-slate-300 text-slate-800 font-bold cursor-pointer">📷 Upload Photo<input type="file" accept="image/*" class="hidden" onchange="uploadStaffPhoto(this, ' + idx + ')" /></label>' +
          (ceo ? '<button type="button" onclick="removeStaffAndIssueNoc(' + idx + ')" class="px-2.5 py-1.5 rounded-xl bg-rose-50 hover:bg-rose-600 text-rose-700 hover:text-white border border-rose-200 font-black cursor-pointer">Remove & Auto-NOC</button>' : '') +
          '</div></div>';
      }).join('');

      var nocCards = state.issuedNocs.map(function (noc, i) {
        return '<div class="p-3.5 rounded-xl bg-slate-50 border border-slate-200 flex items-center justify-between gap-3">' +
          '<div><div class="font-black text-slate-900">' + escapeHtml(noc.staffName) + ' <span class="font-mono text-emerald-700">(' + escapeHtml(noc.nocNo) + ')</span></div><div class="text-slate-500">' + escapeHtml(noc.designation) + ' • ' + escapeHtml(noc.dept) + ' • Date: ' + escapeHtml(noc.issuedDate) + ' • CEO: ' + escapeHtml(noc.issuedBy) + '</div></div>' +
          '<button type="button" onclick="openPrintPreview(buildNocSheetHtml(state.issuedNocs[' + i + ']))" class="px-3 py-1.5 rounded-xl bg-slate-900 text-white font-bold shrink-0 cursor-pointer">View NOC</button>' +
          '</div>';
      }).join('');

      return '<div class="space-y-6 text-xs">' +
        hrSection +
        '<div class="alpha-card p-5 space-y-4"><div><h3 class="text-base font-black text-slate-900">Staff Directory, Photo Uploads & Auto-NOC Generator</h3><p class="text-slate-500">Removing a staff member automatically issues a CEO-signed NOC with the SF Alpha logo.</p></div><div class="grid grid-cols-1 md:grid-cols-3 gap-4">' + staffCards + '</div></div>' +
        '<div class="alpha-card p-5 space-y-3"><h3 class="text-base font-black text-slate-900">Issued No Objection Certificates (NOCs)</h3><div class="grid grid-cols-1 md:grid-cols-2 gap-3">' + nocCards + '</div></div>' +
        '</div>';
    }

    function renderActiveTabContent() {
      switch (state.activeTab) {
        case 'client_portal': return renderClientPortalTab();
        case 'crm_sales': return renderCrmSalesTab();
        case 'marketing': return renderMarketingTab();
        case 'estimation_boq': return renderEstimationBoqTab();
        case 'rates_vendors': return renderRatesVendorsTab();
        case 'inventory_property': return renderInventoryPropertyTab();
        case 'doc_editor': return renderDocEditorTab();
        case 'social_studio': return renderSocialStudioTab();
        case 'hr_noc': return renderHrNocTab();
        case 'dashboard':
        default: return renderDashboardTab();
      }
    }

    function renderApp() {
      ensureValidTab();
      var root = document.getElementById('app');
      if (!root) return;

      root.innerHTML = renderTopRevenueAndPostings() +
        renderMainHeader() +
        '<main class="flex-1 max-w-7xl w-full mx-auto px-3 sm:px-6 py-6">' +
        renderActiveTabContent() +
        '</main>' +
        '<footer class="no-print bg-white border-t border-slate-200 py-3.5 px-4 text-center text-xs text-slate-500">' +
        '<strong>' + escapeHtml(state.companyInfo.name) + ' ERP v2.0 Enterprise</strong> • CEO & Sole Super Admin: <strong>' + escapeHtml(state.companyInfo.ceoName) + '</strong> • ' + escapeHtml(state.companyInfo.address) +
        '</footer>';
    }

    if (document.readyState === 'loading') {
      document.addEventListener('DOMContentLoaded', renderApp);
    } else {
      renderApp();
    }
  </script>
</body>
</html>
