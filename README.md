```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HTML Table Code Runner & Editor</title>
    <!-- Load Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Load Inter & Fira Code Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Fira+Code:wght@400;500&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
        }
        .font-mono-code {
            font-family: 'Fira Code', monospace;
        }
        /* Custom scrollbar for editor */
        textarea::-webkit-scrollbar {
            width: 10px;
            height: 10px;
        }
        textarea::-webkit-scrollbar-track {
            background: #1e293b;
        }
        textarea::-webkit-scrollbar-thumb {
            background: #475569;
            border-radius: 5px;
        }
        textarea::-webkit-scrollbar-thumb:hover {
            background: #64748b;
        }
    </style>
</head>
<body class="bg-slate-900 text-slate-100 h-screen flex flex-col overflow-hidden">

    <!-- Header / Toolbar -->
    <header class="bg-slate-800 border-b border-slate-700 px-4 py-3 flex flex-wrap items-center justify-between gap-3 shrink-0 shadow-md z-10">
        <!-- App Title -->
        <div class="flex items-center gap-2.5">
            <div class="bg-indigo-600 p-2 rounded-lg text-white shadow-sm">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M3 10h18M3 14h18m-9-4v8m-7 0h14a2 2 0 002-2V8a2 2 0 00-2-2H5a2 2 0 00-2 2v8a2 2 0 002 2z" />
                </svg>
            </div>
            <div>
                <h1 class="font-bold text-base sm:text-lg leading-tight text-white">HTML Table Runner</h1>
                <p class="text-xs text-slate-400 hidden sm:block">Edit, run, and preview HTML tables live</p>
            </div>
        </div>

        <!-- Template Quick-Insert Buttons -->
        <div class="flex items-center gap-1.5 bg-slate-900/60 p-1 rounded-xl border border-slate-700 overflow-x-auto max-w-full">
            <span class="text-xs font-medium text-slate-400 px-2 hidden md:inline">Templates:</span>
            <button id="tplBasic" class="px-2.5 py-1.5 text-xs font-medium rounded-lg bg-slate-700 hover:bg-slate-600 text-slate-200 transition whitespace-nowrap">
                Basic Table
            </button>
            <button id="tplStyled" class="px-2.5 py-1.5 text-xs font-medium rounded-lg bg-indigo-600/80 hover:bg-indigo-500 text-white transition whitespace-nowrap">
                Styled Table
            </button>
            <button id="tplSchedule" class="px-2.5 py-1.5 text-xs font-medium rounded-lg bg-slate-700 hover:bg-slate-600 text-slate-200 transition whitespace-nowrap">
                Schedule Table
            </button>
        </div>

        <!-- Action Buttons -->
        <div class="flex items-center gap-2">
            <button id="copyBtn" class="px-3 py-2 text-xs sm:text-sm font-medium rounded-lg bg-slate-700 hover:bg-slate-600 text-slate-100 border border-slate-600 transition flex items-center gap-1.5" title="Copy Code to Clipboard">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z" />
                </svg>
                <span class="hidden sm:inline">Copy</span>
            </button>

            <button id="resetBtn" class="px-3 py-2 text-xs sm:text-sm font-medium rounded-lg bg-slate-700 hover:bg-rose-600/90 text-slate-100 border border-slate-600 hover:border-rose-500 transition flex items-center gap-1.5" title="Reset to Default Example">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15" />
                </svg>
                <span class="hidden sm:inline">Reset</span>
            </button>

            <button id="runBtn" class="px-4 py-2 text-xs sm:text-sm font-semibold rounded-lg bg-emerald-600 hover:bg-emerald-500 active:scale-95 text-white shadow-sm transition flex items-center gap-1.5">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" viewBox="0 0 20 20" fill="currentColor">
                    <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zM9.555 7.168A1 1 0 008 8v4a1 1 0 001.555.832l3-2a1 1 0 000-1.664l-3-2z" clip-rule="evenodd" />
                </svg>
                Run Code
            </button>
        </div>
    </header>

    <!-- Main Split-Screen Workspace -->
    <main class="flex-1 flex flex-col lg:flex-row overflow-hidden">
        
        <!-- Left Pane: Code Editor -->
        <section class="w-full lg:w-1/2 h-1/2 lg:h-full flex flex-col border-b lg:border-b-0 lg:border-r border-slate-700 bg-slate-900">
            <div class="bg-slate-800/80 px-4 py-2 border-b border-slate-700 flex items-center justify-between text-xs text-slate-400">
                <span class="font-semibold uppercase tracking-wider text-slate-300 flex items-center gap-2">
                    <span class="w-2 h-2 rounded-full bg-amber-400"></span>
                    HTML / CSS Editor
                </span>
                <span class="text-slate-400">Shortcut: Ctrl+Enter / Cmd+Enter to Run</span>
            </div>
            <div class="relative flex-1 overflow-hidden">
                <textarea 
                    id="codeEditor" 
                    spellcheck="false"
                    class="w-full h-full p-4 bg-slate-900 text-emerald-300 font-mono-code text-sm leading-relaxed resize-none focus:outline-none focus:ring-2 focus:ring-inset focus:ring-indigo-500/50"
                    placeholder="Write your HTML & CSS table code here..."
                ></textarea>
            </div>
        </section>

        <!-- Right Pane: Live Preview -->
        <section class="w-full lg:w-1/2 h-1/2 lg:h-full flex flex-col bg-white">
            <div class="bg-slate-100 px-4 py-2 border-b border-slate-200 flex items-center justify-between text-xs text-slate-600">
                <span class="font-semibold uppercase tracking-wider text-slate-700 flex items-center gap-2">
                    <span class="w-2 h-2 rounded-full bg-emerald-500"></span>
                    Live Preview
                </span>
                <span id="statusIndicator" class="text-emerald-600 font-medium">Ready</span>
            </div>
            <div class="flex-1 relative bg-white overflow-hidden">
                <iframe 
                    id="previewFrame" 
                    title="Live Table Preview"
                    class="w-full h-full border-0 bg-white"
                    sandbox="allow-scripts"
                ></iframe>
            </div>
        </section>

    </main>

    <!-- Custom Toast Notification (replaces alert) -->
    <div id="toast" class="fixed bottom-5 right-5 bg-slate-800 text-white px-4 py-2.5 rounded-xl shadow-lg border border-slate-600 flex items-center gap-2 text-sm font-medium transform translate-y-20 opacity-0 transition-all duration-300 pointer-events-none z-50">
        <svg id="toastIcon" xmlns="http://www.w3.org/2000/svg" class="h-4 w-4 text-emerald-400" viewBox="0 0 20 20" fill="currentColor">
            <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd" />
        </svg>
        <span id="toastMessage">Action completed!</span>
    </div>

    <script>
        // ==========================================
        // HTML Table Templates
        // ==========================================

        // 1. Default / Styled Table Template
        const STYLED_TABLE = `<!DOCTYPE html>
<html lang="en">
<head>
<style>
  body {
    font-family: 'Inter', system-ui, sans-serif;
    padding: 24px;
    background-color: #f8fafc;
    color: #1e293b;
  }
  h2 {
    margin-top: 0;
    color: #0f172a;
    font-size: 1.25rem;
  }
  .table-container {
    overflow-x: auto;
    border-radius: 10px;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
    background: #ffffff;
  }
  table {
    width: 100%;
    border-collapse: collapse;
    text-align: left;
  }
  thead {
    background-color: #4f46e5;
    color: #ffffff;
  }
  th, td {
    padding: 12px 16px;
    border-bottom: 1px solid #e2e8f0;
  }
  /* Alternating row colors */
  tbody tr:nth-child(even) {
    background-color: #f1f5f9;
  }
  /* Hover effect */
  tbody tr:hover {
    background-color: #e0e7ff;
    transition: background-color 0.2s ease;
  }
  tfoot {
    background-color: #f8fafc;
    font-weight: 700;
    color: #0f172a;
    border-top: 2px solid #cbd5e1;
  }
  .text-right {
    text-align: right;
  }
  .badge {
    display: inline-block;
    padding: 3px 8px;
    border-radius: 9999px;
    font-size: 0.75rem;
    font-weight: 600;
  }
  .badge-paid { background: #dcfce7; color: #166534; }
  .badge-pending { background: #fef3c7; color: #92400e; }
</style>
</head>
<body>

  <h2>Quarterly Sales Report</h2>
  
  <div class="table-container">
    <table>
      <thead>
        <tr>
          <th>Order ID</th>
          <th>Customer</th>
          <th>Product</th>
          <th>Status</th>
          <th class="text-right">Amount</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>#1001</td>
          <td>Maria Santos</td>
          <td>Web Hosting Plan</td>
          <td><span class="badge badge-paid">Paid</span></td>
          <td class="text-right">$120.00</td>
        </tr>
        <tr>
          <td>#1002</td>
          <td>Juan Dela Cruz</td>
          <td>UI Design Kit</td>
          <td><span class="badge badge-paid">Paid</span></td>
          <td class="text-right">$49.00</td>
        </tr>
        <tr>
          <td>#1003</td>
          <td>Elena Reyes</td>
          <td>Custom Domain</td>
          <td><span class="badge badge-pending">Pending</span></td>
          <td class="text-right">$15.00</td>
        </tr>
        <tr>
          <td>#1004</td>
          <td>Mark Villanueva</td>
          <td>SEO Consultation</td>
          <td><span class="badge badge-paid">Paid</span></td>
          <td class="text-right">$250.00</td>
        </tr>
      </tbody>
      <tfoot>
        <tr>
          <td colspan="4">Total Revenue</td>
          <td class="text-right">$434.00</td>
        </tr>
      </tfoot>
    </table>
  </div>

</body>
</html>`;

        // 2. Basic Table Template
        const BASIC_TABLE = `<!DOCTYPE html>
<html lang="en">
<head>
<style>
  body {
    font-family: sans-serif;
    padding: 24px;
  }
  table, th, td {
    border: 1px solid #334155;
    border-collapse: collapse;
    padding: 8px 12px;
  }
  th {
    background-color: #e2e8f0;
    text-align: left;
  }
</style>
</head>
<body>

  <h2>Basic HTML Table</h2>
  <table>
    <thead>
      <tr>
        <th>Name</th>
        <th>Role</th>
        <th>City</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Alice</td>
        <td>Developer</td>
        <td>Manila</td>
      </tr>
      <tr>
        <td>Bob</td>
        <td>Designer</td>
        <td>Cebu</td>
      </tr>
      <tr>
        <td>Charlie</td>
        <td>Manager</td>
        <td>Davao</td>
      </tr>
    </tbody>
  </table>

</body>
</html>`;

        // 3. Weekly Schedule Table Template
        const SCHEDULE_TABLE = `<!DOCTYPE html>
<html lang="en">
<head>
<style>
  body {
    font-family: 'Inter', system-ui, sans-serif;
    padding: 24px;
    background: #f8fafc;
  }
  table {
    width: 100%;
    border-collapse: collapse;
    background: white;
    border-radius: 8px;
    overflow: hidden;
    box-shadow: 0 2px 8px rgba(0,0,0,0.06);
  }
  th, td {
    border: 1px solid #e2e8f0;
    padding: 12px;
    text-align: center;
  }
  thead th {
    background: #0f172a;
    color: white;
  }
  .time-col {
    background: #f1f5f9;
    font-weight: bold;
    color: #334155;
  }
  .highlight {
    background: #dbeafe;
    color: #1e40af;
    font-weight: 600;
  }
  .break {
    background: #fef9c3;
    color: #854d0e;
    font-style: italic;
  }
</style>
</head>
<body>

  <h2>Weekly Class / Work Schedule</h2>
  <table>
    <thead>
      <tr>
        <th>Time</th>
        <th>Monday</th>
        <th>Tuesday</th>
        <th>Wednesday</th>
        <th>Thursday</th>
        <th>Friday</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td class="time-col">09:00 AM</td>
        <td class="highlight">Team Standup</td>
        <td>Coding</td>
        <td class="highlight">Team Standup</td>
        <td>Design Review</td>
        <td class="highlight">Team Standup</td>
      </tr>
      <tr>
        <td class="time-col">10:30 AM</td>
        <td>HTML & CSS</td>
        <td>JavaScript</td>
        <td>Database</td>
        <td>API Work</td>
        <td>Testing</td>
      </tr>
      <tr>
        <td class="time-col">12:00 PM</td>
        <td colspan="5" class="break">Lunch Break</td>
      </tr>
      <tr>
        <td class="time-col">01:30 PM</td>
        <td>Project Work</td>
        <td>Code Review</td>
        <td>Project Work</td>
        <td>Mentoring</td>
        <td>Demo Day</td>
      </tr>
    </tbody>
  </table>

</body>
</html>`;

        // ==========================================
        // DOM Elements & App Logic
        // ==========================================
        const codeEditor = document.getElementById('codeEditor');
        const previewFrame = document.getElementById('previewFrame');
        const runBtn = document.getElementById('runBtn');
        const resetBtn = document.getElementById('resetBtn');
        const copyBtn = document.getElementById('copyBtn');
        const statusIndicator = document.getElementById('statusIndicator');

        const tplBasic = document.getElementById('tplBasic');
        const tplStyled = document.getElementById('tplStyled');
        const tplSchedule = document.getElementById('tplSchedule');

        const toast = document.getElementById('toast');
        const toastMessage = document.getElementById('toastMessage');
        let toastTimeout;

        // Show non-blocking toast notification
        function showToast(message) {
            toastMessage.textContent = message;
            toast.classList.remove('translate-y-20', 'opacity-0');
            clearTimeout(toastTimeout);
            toastTimeout = setTimeout(() => {
                toast.classList.add('translate-y-20', 'opacity-0');
            }, 2200);
        }

        // Render HTML/CSS code into the live preview iframe
        function runCode() {
            try {
                const code = codeEditor.value;
                previewFrame.srcdoc = code;
                const now = new Date();
                const timeStr = now.toLocaleTimeString([], { hour: '2-digit', minute: '2-digit', second: '2-digit' });
                statusIndicator.textContent = `Last run: ${timeStr}`;
            } catch (err) {
                console.error('Failed to render code:', err);
                statusIndicator.textContent = 'Error rendering preview';
            }
        }

        // Load a template into the editor and run it
        function loadTemplate(templateCode, label) {
            codeEditor.value = templateCode;
            runCode();
            showToast(`Loaded "${label}" template`);
        }

        // Copy editor content to clipboard using execCommand fallback
        function copyCode() {
            try {
                codeEditor.select();
                codeEditor.setSelectionRange(0, 99999);
                const success = document.execCommand('copy');
                if (success) {
                    showToast('Code copied to clipboard!');
                } else {
                    showToast('Press Ctrl+C to copy');
                }
                // Clear selection highlight
                window.getSelection().removeAllRanges();
            } catch (err) {
                console.error('Copy failed:', err);
                showToast('Unable to copy automatically');
            }
        }

        // Event Listeners
        runBtn.addEventListener('click', () => {
            runCode();
            showToast('Code executed!');
        });

        resetBtn.addEventListener('click', () => {
            loadTemplate(STYLED_TABLE, 'Styled Table');
        });

        copyBtn.addEventListener('click', copyCode);

        tplBasic.addEventListener('click', () => loadTemplate(BASIC_TABLE, 'Basic Table'));
        tplStyled.addEventListener('click', () => loadTemplate(STYLED_TABLE, 'Styled Table'));
        tplSchedule.addEventListener('click', () => loadTemplate(SCHEDULE_TABLE, 'Schedule Table'));

        // Keyboard shortcut: Ctrl+Enter / Cmd+Enter to run code
        codeEditor.addEventListener('keydown', (e) => {
            if ((e.ctrlKey || e.metaKey) && e.key === 'Enter') {
                e.preventDefault();
                runCode();
                showToast('Code executed!');
            }
            // Allow Tab key to insert 2 spaces inside textarea
            if (e.key === 'Tab') {
                e.preventDefault();
                const start = codeEditor.selectionStart;
                const end = codeEditor.selectionEnd;
                codeEditor.value = codeEditor.value.substring(0, start) + '  ' + codeEditor.value.substring(end);
                codeEditor.selectionStart = codeEditor.selectionEnd = start + 2;
            }
        });

        // Initialize on page load
        window.addEventListener('DOMContentLoaded', () => {
            codeEditor.value = STYLED_TABLE;
            runCode();
        });
    </script>
</body>
</html>
```
